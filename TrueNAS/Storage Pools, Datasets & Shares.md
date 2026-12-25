# Storage Pools, Datasets & Shares

> 🔄 **Last Synced:** 2026-12-25 03:15:42 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - TrueNAS**)

## 🖥️ System Overview (`truenas`)

| 🏷️ Hostname | 💓 Status | 📦 TrueNAS Version | ⏱️ Uptime | 🗄️ ZFS Pools | 📂 Shares (SMB / NFS) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `truenas` | 🟢 **Online** | `25.10.9` | 4d 4h | **2** | **1** SMB / **1** NFS |

---

## 🗄️ ZFS Storage Pools

| 🏷️ Pool Name | 🚦 Status | 💾 Used / Total | 📊 Capacity | 🧹 Last Scrub |
| :--- | :---: | :---: | :---: | :---: |
| **nvme** | 🟢 ONLINE | `33.9 GB` / `197.0 GB` | **17.2%** | 2026-11-29 |
| **HGST_Pool** | 🟢 ONLINE | `6.39 TB` / `21.81 TB` | **29.3%** | 2026-11-22 |
### 🏗️ Proxmox Host Storage Backing (`pve-node-03` → VM `119`)

| TrueNAS Target / Pool | Proxmox Hardware (`pve-node-03`) | Physical Backing & Purpose |
| :--- | :--- | :--- |
| **TrueNAS Boot OS** | `scsi0` (`local-lvm:vm-119-disk-3`, 32 GB) | Virtual disk on `pve-node-03` local M.2 NVMe (`ssd=1`) for TrueNAS OS. |
| **`nvme` Pool** | `scsi6` (`local-lvm:vm-119-disk-2`, 200 GB) | Virtual disk on `pve-node-03` local M.2 NVMe (`ssd=1`, `discard=on`) for container configs and download directories. |
| **`HGST_Pool`** | `hostpci1` (`0000:04:00.0`, PCIe Passthrough) | **PCIe HBA Controller** passed directly to VM `119` with 4× 6 TB HGST 3.5" drives in **ZFS RAIDZ1** (~15.7 TiB usable). |

---

## 📁 ZFS Datasets

| 📂 Dataset | 💾 Used | 🆓 Free | 🗜️ Comp. | 📝 Comments |
| :--- | :---: | :---: | :---: | :--- |
| <code>HGST_Pool</code> | 4.65&nbsp;TB | 11.08&nbsp;TB | `LZ4` | 4x3.5 drives (mixed capacity) ZRaid1 in Darkrock (Biggest Tower) Server in Basement |
| <code>HGST_Pool/Fam</code> | 2&nbsp;MB | 11.08&nbsp;TB | `LZ4` | Root SMB Share for Windows Machines - Requires manual mapping |
| <code>HGST_Pool/Fam/BK</code> | 0&nbsp;MB | 11.08&nbsp;TB | `LZ4` | Only BK Can Access |
| <code>HGST_Pool/Fam/CK</code> | 0&nbsp;MB | 11.08&nbsp;TB | `LZ4` | Only CK Can Access |
| <code>HGST_Pool/Fam/Fam</code> | 1&nbsp;MB | 11.08&nbsp;TB | `LZ4` | All Fam Can Access via group 'fam' |
| <code>HGST_Pool/Fam/MK</code> | 0&nbsp;MB | 11.08&nbsp;TB | `LZ4` | Only MK Can Access |
| <code>HGST_Pool/Fam/MSK</code> | 0&nbsp;MB | 11.08&nbsp;TB | `LZ4` | Only MSK Can Access |
| <code>HGST_Pool/PlexMedia</code> | 4.42&nbsp;TB | 11.08&nbsp;TB | `LZ4` | Top Level Dir for all Plex Media (Movies, Shows, Music, Books) |
| <code>HGST_Pool/pve</code> | 222.8&nbsp;GB | 11.08&nbsp;TB | `LZ4` | NFS Shared to Proxmox Cluster Named nas-storage |
| <code>nvme</code> | 33.9&nbsp;GB | 157.0&nbsp;GB | `LZ4` | M.2 NVME drive in Darkrock Tower 200GB for Docker Container Configs and Downloads |
| <code>nvme/downloads</code> | 16.6&nbsp;GB | 157.0&nbsp;GB | `LZ4` | downloads directories for Movies, Shows, Books, Music |
| <code>nvme/hosting</code> | 14.9&nbsp;GB | 157.0&nbsp;GB | `LZ4` | Where config directories are stored for all docker containers |
---

## 🔗 SMB Shares

| 🏷️ Share Name | 📂 Host Path | 🚦 Enabled | 👁️ Browsable | 📝 Purpose / Comment |
| :--- | :--- | :---: | :---: | :--- |
| **Fam** | `/mnt/HGST_Pool/Fam` | 🟢 Yes | Yes | SMB Share for Network storage - Manually Map as O: Drive |
---

## 🌐 NFS Exports

| 📂 Export Path | 🚦 Enabled | 🖥️ Allowed Networks / Hosts | 📝 Comment |
| :--- | :---: | :--- | :--- |
| `/mnt/HGST_Pool/pve` | 🟢 Yes | `10.0.0.x`, `10.0.0.x`, `10.0.0.x`, `10.0.0.x` | PVE Shared Pool via NFS |