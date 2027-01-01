# Master Backup, Retention & Maintenance Schedule

## Overview
All backups in Homelab follow a coordinated 3-2-1 pipeline. Primary backups land on **`pbs-primary`** (`Seagate`), undergo centralized pruning, garbage collection, and verification overnight, and are pulled downstream to secondary onsite **`pbs-secondary`** (`Acer`) each morning before offsite replication to **`pbs-offsite`**.

## 1. Nightly Ingestion Schedule (`pbs-primary` → `Seagate`)

| Time (CST) | Source | Workload / Backup ID | Method | Orchestrator |
| :--- | :--- | :--- | :--- | :--- |
| **11:30 PM** | Proxmox VE (`proxmox-cluster`) | VMs `117`, `108`, `100` | Native PVE Backup (`vzdump`) | Proxmox VE |
| **2:00 AM** | `<service>.example.com` | `host/docker-host` (Nextcloud + MariaDB) | `proxmox-backup-client` | Ansible Semaphore |
| **2:15 AM** | `<service>.example.com` | `host/opnsense` (`config.xml`) | `proxmox-backup-client` | Ansible Semaphore |

## 2. Primary PBS Maintenance (`pbs-primary` → `Seagate`)

| Job Type | Schedule (CST) | Policy / Parameters | Purpose |
| :--- | :--- | :--- | :--- |
| **Prune Job** | `2:30 AM` Daily | `Last: 1, Daily: 7, Weekly: 4, Monthly: 3` | Enforces GFS retention across all VM and `host/*` snapshots after nightly backups finish. |
| **Garbage Collection** | `3:00 AM` Daily | Datastore-wide (`Seagate`) | Reclaims disk space from unreferenced 4 MiB chunks removed during pruning. |
| **Verify Job** | `4:00 AM` Daily | `Skip Verified: Yes`, `Re-Verify After: 30 Days` | Validates chunk integrity on newly written snapshots prior to downstream replication. |

## 3. Secondary Onsite Replication & Maintenance (`pbs-secondary` → `Acer`)

| Job Type | Schedule (CST) | Policy / Parameters | Purpose |
| :--- | :--- | :--- | :--- |
| **Sync Job (Pull)** | `7:00 AM` Daily | Remote `Main` (`Seagate`) → `Acer` (`Remove Vanished: Yes`) | Pulls verified overnight snapshots from `pbs-primary` and mirrors primary retention automatically. |
| **Prune Job** | *Disabled* | Handled via `Remove Vanished` | Avoids duplicate pruning; `Acer` mirrors `Seagate`'s GFS retention 1:1. |
| **Garbage Collection** | `8:00 AM` Daily | Datastore-wide (`Acer`) | Reclaims physical disk space from unreferenced chunks removed by `Remove Vanished`. |
| **Verify Job** | *Disabled* | — | Chunks are already verified at `4:00 AM` on primary `pbs-primary` prior to pull sync. |

## 4. Offsite Replication & Maintenance (`pbs-offsite` over WireGuard)

<p class="callout warning"><strong>Node Status — Currently Offline:</strong> Offsite PBS server (<code>pbs-offsite</code>) is currently offline. Update the schedule parameters below once the node and WireGuard tunnel are brought back online.</p>

| Job Type | Schedule (CST) | Policy / Parameters | Purpose |
| :--- | :--- | :--- | :--- |
| **Sync Job (Pull)** | *TBD (Offline)* | Remote `Main` (`Seagate`) over WireGuard | Pulls verified snapshots offsite for 3-2-1 geographic redundancy. |
| **Prune Job** | *TBD (Offline)* | *TBD* | Manages offsite retention window. |
| **Garbage Collection** | *TBD (Offline)* | Datastore-wide | Reclaims disk space from pruned/removed offsite chunks. |
| **Verify Job** | *TBD (Offline)* | *TBD* | Periodic integrity checks on offsite storage media. |