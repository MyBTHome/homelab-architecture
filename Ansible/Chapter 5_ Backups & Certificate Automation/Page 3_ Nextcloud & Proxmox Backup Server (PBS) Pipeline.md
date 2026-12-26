# Page 3: Nextcloud & Proxmox Backup Server (PBS) Pipeline

## Overview
Off-host incremental backups of Nextcloud user storage (`/mnt/nxtcld/`) and a point-in-time dump of `clouddb` are pushed directly to [`pbs-primary Backup Server`](https://pbs-primary.example.com) using `proxmox-backup-client`.

## Repository & Runtime Details
* [`Playbook`](https://github.com/Homelab/homelab-ansible/blob/main/playbooks/backup_nextcloud_pbs.yml) Github Ansible Playbooks
* [`Payload Script`](https://github.com/Homelab/homelab-ansible/blob/main/files/pbs_nextcloud_backup.sh) Github Ansible Files
* [`Semaphore PBS Credentials`](https://ansible.example.com): (`pbs_repository`, `pbs_password`), `SMTP Credentials`
* **Local Log Mirror:** `/var/log/pbs-nextcloud.log`

## Execution Workflow
1. **Credential & Fingerprint Handling:** Semaphore injects `PBS_REPOSITORY` and `PBS_PASSWORD` into the runtime environment without storing credentials in GitHub. The script dynamically extracts the current SHA-256 TLS certificate fingerprint from `pbs-primary.example.com:8007` via `openssl s_client`.
2. **Database Staging:** Dumps `clouddb` from `db-maria` using `--single-transaction` into `/mnt/nxtcld/database_backups/clouddb_YYYYMMDD.sql.gz` and purges local staging dumps older than **3 days** *(note: `clouddb` is excluded from the general `dbbackups.sh` job to prevent duplicate dumps)*.
3. **Metadata-Mode PBS Backup:** Executes `/usr/bin/proxmox-backup-client backup cloud_data.pxar:/mnt/nxtcld/ --change-detection-mode metadata` for high-speed chunk deduplication.
4. **PBS Snapshot Retention:** On a clean backup (`exit 0`), executes `proxmox-backup-client prune host/apptainer` with the following retention policy:
   * **Keep Last:** `1`
   * **Keep Daily:** `7`
   * **Keep Weekly:** `2`
5. **HTML Summary Reporting:** Captures the trailing 35 lines of PBS transfer and prune statistics and emails an HTML report via `community.general.mail`.