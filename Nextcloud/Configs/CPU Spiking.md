# CPU Spiking

### Summary
The `cloud` (`linuxserver/nextcloud`) container was pegged at **100%+ CPU** on a single core. Troubleshooting traced the spike to a runaway `cron.php` background process stuck in an infinite PHP `mbstring` loop while running Nextcloud's daily `CheckCodeIntegrityJob` against a manually modified app (`unsplash`).

---

### 1. Identify the Runaway Process
Check container resource usage and inspect the exact host PIDs running inside the container:
```bash
docker stats --no-stream cloud
docker top cloud -eo pid,pcpu,pmem,time,args --sort=-pcpu | head -n 10
```
* **Finding:** `/usr/bin/php /app/www/public/cron.php` (PID `2679983`) was consuming **99.9% CPU** with a cumulative runtime over 22 hours.

---

### 2. Inspect the Live Process on the Host
Because Docker containers share the host kernel, inspect the stuck PID directly from the host:

* **Check syscalls (`strace`):**
  ```bash
  sudo strace -p 2679983 -s 200 2>&1 | head -n 40
  ```
  * *Finding:* Zero syscalls were emitted, indicating a pure CPU user-space loop rather than disk/network I/O.
* **Check open file descriptors (`/proc`):**
  ```bash
  sudo ls -la /proc/2679983/fd
  ```
  * *Finding:* Open handle on `/data/appdata_<instanceid>/theming/global`.
* **Profile CPU instructions (`perf`):**
  ```bash
  sudo perf top -p 2679983
  ```
  * *Finding:* `php85` and `mbstring.so` were spinning continuously in user space.

---

### 3. Pinpoint the Locked Nextcloud Background Job
Query the `oc_jobs` table in Nextcloud's database (`clouddb`) to see which job `cron.php` had locked (`reserved_at > 0`):
```sql
SELECT 
    id, 
    class, 
    argument, 
    FROM_UNIXTIME(last_run) AS last_run_time, 
    FROM_UNIXTIME(reserved_at) AS locked_since,
    execution_duration
FROM oc_jobs 
WHERE reserved_at > 0;
```
* **Finding:** `OC\Core\BackgroundJobs\CheckCodeIntegrityJob` (ID `141366689940910080`) was locked and never completed.
* **Root Cause:** The `unsplash` app (`/srv/nxtcld/config/www/nextcloud/apps/unsplash`) had been manually patched for Nextcloud 35, causing a hash mismatch against `appinfo/signature.json` that triggered an infinite loop in PHP 8.5's `mbstring` during integrity verification.

---

### 4. Resolution & Verification
1. **Kill the stuck process on the host:**
   ```bash
   sudo kill -9 2679983
   ```
2. **Clear the database lock (if still reserved):**
   ```sql
   UPDATE oc_jobs SET reserved_at = 0 WHERE id = 141366689940910080;
   ```
3. **Remove `signature.json` from the custom-patched app** so Nextcloud treats it as an unsigned local app and skips signature diffing:
   ```bash
   mv /srv/nxtcld/config/www/nextcloud/apps/unsplash/appinfo/signature.json \
      /srv/nxtcld/config/www/nextcloud/apps/unsplash/appinfo/signature.json.bak
   ```
   *(Note: Re-apply if the app is updated via the Nextcloud App Store.)*
4. **Force-run the job manually and verify CPU returns to idle:**
   ```bash
   docker exec -it cloud occ background-job:execute --force-execute 141366689940910080
   docker stats --no-stream cloud
   ```
   * **Result:** `CheckCodeIntegrityJob` finished in ~15 seconds and container CPU dropped from **100.47%** to **0.01%**.