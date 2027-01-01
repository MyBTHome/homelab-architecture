# Page 6: TrueNAS Hosting PBS Backup (SSHFS Pull)

## Overview
Off-host incremental backups of TrueNAS container configurations and SQLite databases (`/dir/fast-pool/appdata/`) are pulled over SSH via `sshfs` by `homelab-vm` (`VLAN 0`) and pushed directly to [`pbs-primary Backup Server`](https://example.com) using `proxmox-backup-client`, keeping `truenas-vm` isolated on `VLAN 6` with zero inter-VLAN backup ports opened.

## Repository & Runtime Details
* [`Playbook`](https://github.com) Github Ansible Playbooks
* [`Payload Script`](https://github.com) Github Ansible Files
* [`Semaphore PBS Credentials`](https://<service>.example.com/project/1/environment) (`pbs_repository`)
* [`OpenBao Secrets`](https://<service>.example.com/ui/vault/secrets/<org>/<repo>) (`pbs_password`, `smtp_*`)
* **Local Log Mirror:** `/var/log/pbs-truenas-hosting.log` *(on `homelab-vm`)*

## Execution Workflow
1. **Credential & Fingerprint Handling:** Semaphore injects `PBS_REPOSITORY` (from `PBS Credentials`) and `PBS_PASSWORD` (from OpenBao `<org>/<repo>`) into the runtime environment without storing credentials in GitHub. The script dynamically extracts the current SHA-256 TLS certificate fingerprint from `<service>.example.com:8007` via `openssl s_client`.
2. **Atomic ZFS Snapshot Creation:** Connects to `<service>.example.com` as `truenas_admin` (using `~/.ssh/<DEPLOY_KEY>`) and creates a temporary read-only ZFS snapshot (`nvme/hosting@pbs-pull-YYYYMMDD-HHMMSS`) so active container databases are captured crash-consistently without stopping services.
3. **Zero-Disk Read-Only SSHFS Mount:** Mounts `/dir/fast-pool/appdata/.zfs/snapshot/<timestamp>` read-only to `/dir/storage-mount` on `homelab-vm` using elevated SFTP (`sftp_server=sudo /usr/lib/openssh/sftp-server`) so `root`-owned container directories are read cleanly without altering ACLs or consuming local disk space.
4. **Metadata-Mode PBS Backup:** Executes `/usr/bin/proxmox-backup-client backup truenas_hosting.pxar:/dir/storage-mount --backup-id truenas-hosting --change-detection-mode metadata --exclude "_archived/**"` for high-speed chunk deduplication while excluding legacy archived directories.
5. **Cleanup & HTML Summary Reporting:** A shell `trap` automatically unmounts `/dir/storage-mount` and destroys the temporary ZFS snapshot on `truenas-vm` upon exit, and Ansible emails a formatted HTML transfer and deduplication report via `community.general.mail`.