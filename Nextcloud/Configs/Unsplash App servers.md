# Unsplash App servers

# Fix: Nextcloud Unsplash App Code Integrity Warning

## Overview
When modifying or patching files inside a Nextcloud app (such as `unsplash`), Nextcloud's built-in code integrity check will flag the modified files and display an administrative security warning. Renaming `signature.json` bypasses this check for the specific app without disabling integrity checks globally.

## Steps to Resolve

1. **Navigate to the app's `appinfo` directory** on the host machine (`docker-host`):
   ```bash
   cd /dir/cloud-storage/config/www/nextcloud/apps/unsplash/appinfo/
   ```

2. **Rename the `signature.json` file** to a `.bak` extension so Nextcloud ignores it during integrity scans while preserving a backup:
   ```bash
   sudo mv signature.json signature.json.bak
   ```

3. **Verify the directory contents** to ensure only `info.xml`, `routes.php`, and the backup file remain:
   ```bash
   ls -la /dir/cloud-storage/config/www/nextcloud/apps/unsplash/appinfo/
   ```

4. **Rescan code integrity** in Nextcloud (via the web UI under **Administration settings > Overview** -> *Rescan*, or via `occ`):
   ```bash
   # Example if using docker/occ directly:
   occ integrity:check-app unsplash
   ```

## Notes & Caveats
* **App Updates:** Updating the Unsplash app through the Nextcloud App Store will recreate `signature.json` and overwrite any custom modifications. You will need to repeat this process after an update.
* **Database Locks vs. Code Integrity:** Note that code integrity warnings are separate from transactional file/database locks (which usually occur in Redis or the `oc_file_locks` database table during failed uploads or cron jobs).