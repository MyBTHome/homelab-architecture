# Media Indexing & Troubleshooting

## Summary
Nextcloud Memories builds EXIF and timeline indexes via a periodic background cron job (`IndexJob`). Large directories or non-media files sharing camera RAW extensions (such as PlayStation `.raf` files) can cause skipped files or timeout status banners in **[`Administration settings > Memories`](https://<service>.example.com/settings/admin/memories)**.

---

## Folder Exclusions
To prevent Memories from scanning non-photo directories (such as game backups or emulator folders):

1. Navigate to **Administration settings > Memories > Media Indexing**.
2. Add folder names to **Excluded file or folder names (comma-separated)**:
   ```text
   @Recycle, @eaDir, .trashed-%, Playstation, Playstation Formatted
   ```
3. **Alternative (Per-Folder Exclusion):** Drop an empty `.nomemories` or `.nomedia` file inside any folder you want Memories to ignore completely.

> **Why `Playstation` is excluded:** PlayStation emulator resource files (`coldboot.raf`) share the `.raf` extension with Fujifilm RAW camera photos, causing Memories to fail indexing with `No MIMEType in EXIF data`.

---

## Common `occ` Maintenance Commands
> All commands below are run from `docker-host` (via **[Termix](https://<service>.example.com)**) against the `cloud` container in `docker-host vm` using the built-in `occ` wrapper (which points to `/app/www/public/occ`).
> {.callout .info}

### 1. Manually Re-index & Retry Failed Files
Bypasses web/cron PHP execution timeouts to finish indexing backlogs and retry skipped items:
```bash
docker exec cloud occ memories:index --retry
```

### 2. Clear Stale Index Entries
Removes database entries for deleted or newly excluded folders:
```bash
docker exec cloud occ memories:index --clear
```

### 3. Clear Stuck `Indexing exception: Timeout` Banner
Memories' background cron job uses an internal time-slice limit and may leave a red `Automatic Indexing status: Indexing exception: Timeout` warning in the UI after yielding mid-scan. To clear the stored error state immediately:
```bash
docker exec cloud occ config:app:delete memories last_index_job_status
docker exec cloud occ config:app:delete memories last_index_job_status_type
```

### 4. Inspect Stored Memories App Config
View all current state flags and paths saved by the Memories app:
```bash
docker exec cloud occ config:list memories
```

### 5. Initialize or Repair Reverse Geocoding
Imports the offline planet geometry database (`704,928+` geometries) and clears `Reverse geocoding has not been configured (-1)` warnings in **Administration settings > Memories**:
```bash
docker exec -it cloud occ memories:places-setup
```
*(Follow with `docker exec -it cloud occ memories:index` if existing photos need their GPS coordinates matched to locations.)*

---

## Related Documentation
* **Hardware Video Transcoding:** [GPU Hardware Transcoding (NVIDIA RTX 3060)](/books/nextcloud/page/gpu-hardware-transcoding-nvidia-rtx-3060)