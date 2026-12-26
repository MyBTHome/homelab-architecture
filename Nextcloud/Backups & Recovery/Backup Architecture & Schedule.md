# Backup Architecture & Schedule

## Overview
Nextcloud user data and database state are backed up daily using a two-layer strategy:
1. **Application-Level Agent Backup (Primary):** Orchestrated via [Ansible Semaphore](https://ansible.example.com) at **2:00 AM CST daily**, dumping `clouddb` from `db-maria` and pushing `/mnt/nxtcld/` directly to [Proxmox Backup Server (pbs-primary)](https://pbs-primary.example.com) as `cloud_data.pxar`.
2. **Hypervisor VM Backup:** Full VM snapshot of `apptainer` (VM 117 on `pve-node-02`), excluding the large `/mnt/nxtcld/` virtual disk to keep VM snapshots fast and avoid duplicate storage.

---

## Target & Storage Details

| Component | Value |
| :--- | :--- |
| **Source Host** | `apptainer.example.com` (VM 117 on `pve-node-02`) |
| **PBS Web UI** | [pbs-primary](https://pbs-primary.example.com) |
| **PBS Datastore** | `Seagate` |
| **PBS Backup ID** | `host/apptainer` (`cloud_data.pxar`) |
| **Schedule** | `2:00 AM CST` Daily |
| **Source Path** | `/mnt/nxtcld/` (user data + `database_backups/clouddb_YYYYMMDD.sql.gz` + `RESTORE_README.txt`) |
| **Automation Runbook** | [Ansible Book → Chapt. 5-Pg.3](https://bookstack.example.com/books/ansible/page/page-3-nextcloud-proxmox-backup-server-pbs-pipeline) Nextcloud & Proxmox Backup Server (PBS) Pipeline |

---

## Backup Execution Workflow
1. **Database Staging:** Semaphore triggers a compressed `mariadb-dump` (`--single-transaction`) of `clouddb` from `db-maria` into `/mnt/nxtcld/database_backups/clouddb_YYYYMMDD.sql.gz`. Local staging dumps older than **3 days** are purged automatically. *(Note: `clouddb` is excluded from `dbbackups.sh` to prevent duplicate dumps.)*
2. **Metadata-Mode PBS Push:** `proxmox-backup-client` pushes `/mnt/nxtcld/` (including the `.sql.gz` dump and `RESTORE_README.txt`) as `cloud_data.pxar` onto the `Seagate` datastore using `--change-detection-mode metadata`.
3. **Retention & Offsite Sync:** Snapshots under `host/apptainer` are pruned (`Keep Last: 1`, `Keep Daily: 7`, `Keep Weekly: 2`) and replicated offsite via PBS Sync Jobs (`115-pbs-secondary` and `pbs-offsite`).
4. **Notification:** An HTML transfer and prune report is emailed via `user@example.com`.