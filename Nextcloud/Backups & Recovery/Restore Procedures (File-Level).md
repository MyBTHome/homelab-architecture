# Restore Procedures (File-Level)

Use this procedure when a user accidentally deletes or overwrites specific files or folders and you **do not** want to roll back the entire Nextcloud database or affect other users' recent changes.

> **Important:** Nextcloud tracks all files in MariaDB (`oc_filecache`). Uploading files directly into `/mnt/nxtcld/data/` will **not** make them appear in the Nextcloud UI until you fix permissions and run `occ files:scan`.

---

## Quick Links
* [pbs-primary Backup Server](https://pbs-primary.example.com) — Browse & download backup files
* [Termix Web UI](https://termix.example.com) — SFTP file upload & terminal access to `apptainer`
* [Ansible Book → Chapt. 5-Pg.3](https://bookstack.example.com/books/ansible/page/page-3-nextcloud-proxmox-backup-server-pbs-pipeline) — Backup job & `cloud_data.pxar` details

---

## Step 1: Download Files from PBS Web UI
1. Open **pbs-primary Backup Server** and log in.
2. In the left sidebar, go to **Datastore → `Seagate` → Content**.
3. Expand **`host/apptainer`** and select the snapshot date you want to restore from.
4. Click the **Browse** icon (folder with magnifying glass) next to **`cloud_data.pxar`**.
5. Navigate to `data/<username>/files/<folder>`, select the missing file(s) or folder, and click **Download** *(folders download as a `.zip` file—extract it on your computer before uploading)*.
[> *[Image placeholder: image-1798235676252.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1798235676252.png)

## Step 2: Upload Files via Termix SFTP
1. Open **Termix Web UI**  and connect to **`apptainer`** (`apptainer.example.com`).
2. Open the **SFTP** file browser panel.
3. Navigate to the user's Nextcloud data directory:
   `/mnt/nxtcld/data/<username>/files/<destination-folder>/`
[> *[Image placeholder: image-1798235362926.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1798235362926.png)
5. Drag and drop the recovered file(s) or extracted folder from your computer into that directory.

> **Note:** SFTP write access to `/mnt/nxtcld/data` is enabled for `ldapadmins` via POSIX ACLs—see [VM & Host Configurations → Filesystem ACLs for LDAP Groups](YOUR_VM_HOST_ACL_PAGE_URL) if rebuilding `apptainer` or for any other box enforcing ACLs via `ldapadmins`.

## Step 3: Fix Permissions & Re-Index in Nextcloud (`occ files:scan`)
Files uploaded via SFTP are owned by your SSH user rather than Nextcloud (`abc`), and Nextcloud won't display them in the web UI until it scans the folder.

In your **Termix Web UI** terminal on `apptainer`, run these two commands (replace `<username>` and `<restored-folder>`):

```bash
# 1. Fix file ownership so Nextcloud can read/edit the restored files
chown -R 1000:1000 /mnt/nxtcld/data/<username>/files/

# 2. Tell Nextcloud to index the restored files into MariaDB
docker exec -u abc cloud php /app/www/public/occ files:scan --path="/<username>/files/<restored-folder>"
```
*(Verify the files now appear in the Nextcloud web UI for that user.)*