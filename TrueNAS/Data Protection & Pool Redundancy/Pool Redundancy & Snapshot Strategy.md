# Pool Redundancy & Snapshot Strategy

## Overview
Data protection on `truenas-vm` combines local ZFS snapshots with an off-host pull backup to Proxmox Backup Server (`pbs-primary`)—protecting all active container databases and configurations (`nvme/hosting`) without opening inbound/outbound backup ports from VLAN 6.

---

## 1. ZFS Pool Redundancy & Fault Tolerance

| ZFS Pool / Dataset | Topology | Fault Tolerance | Protection & Recovery Strategy |
| :--- | :--- | :--- | :--- |
| **`bulk-storage-pool`** (`/dir/storage/media`) | **RAIDZ1** (`4×` 3.5" HGST HDDs) | Survives **1** simultaneous drive failure | Bulk media libraries protected against single-disk hardware failure via RAIDZ1 parity and recurring ZFS scrubs. |
| **`nvme/hosting`** (`/dir/fast-pool/appdata`) | **Single Vdev** (`200 GiB` virtual SSD on `pve-node-03`) | **0** drive parity | Protected by **daily local ZFS snapshots** (`14`-day retention) plus **nightly off-host PBS pull backups** (`truenas-hosting`). |
| **`nvme/downloads`** (`/dir/fast-pool/downloads`) | **Single Vdev** (shared `nvme` pool) | **0** drive parity | Ephemeral download staging—intentionally excluded from ZFS snapshots and PBS backups to avoid churn. |
| **`boot-pool`** | **Single Vdev** (`32 GiB` virtual SSD) | **0** drive parity | TrueNAS SCALE OS & middleware database. |

---

## 2. Two-Layer Backup Pipeline for `nvme/hosting`

### Layer 1: Local Periodic ZFS Snapshots (Instant Rollback)
* **Configured In:** TrueNAS **Data Protection → Periodic Snapshot Tasks**
* **Target Dataset:** `nvme/hosting` (Recursive: `Yes`)
* **Schedule & Retention:** Daily at `03:00 AM` (`14`-day lifetime, `auto-%Y-%m-%d_%H-%M`)
* **Purpose:** Near-zero-overhead copy-on-write snapshots enabling instant 1-click rollback in TrueNAS if a container update or database migration causes issues.

### Layer 2: Off-Host Pull Backup to Proxmox Backup Server (`pbs-primary`)
* **Orchestration:** Scheduled Ansible Semaphore job (`Backup TrueNAS Hosting (PBS)` → `playbooks/backup_truenas_hosting_pbs.yml`) running on `homelab-vm` (VLAN 0).
* **How It Works (Zero Inter-VLAN Backup Ports):**
  1. `homelab-vm` SSHes into `<service>.example.com` (`truenas_admin`) and creates a temporary read-only ZFS snapshot (`nvme/hosting@pbs-pull-<timestamp>`).
  2. Mounts the snapshot read-only over SSH via `sshfs` (`sftp_server=sudo /usr/lib/openssh/sftp-server`) using **0 GB** of local staging disk on `homelab-vm`.
  3. Streams `truenas_hosting.pxar` (`--backup-id truenas-hosting --change-detection-mode metadata --exclude "_archived/**"`) directly to `<service>.example.com:8007`.
  4. Automatically unmounts `sshfs` and destroys the temporary ZFS snapshot on exit, then sends an HTML summary report email.