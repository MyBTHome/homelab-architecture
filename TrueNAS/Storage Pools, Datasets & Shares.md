# Storage Pools, Datasets & Shares

> 🔄 **Last Synced:** homelab-vm 03:15:39 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - TrueNAS**)

## 🖥️ System Overview (`truenas`)

| 🏷️ Hostname | 💓 Status | 📦 TrueNAS Version | ⏱️ Uptime | 🗄️ ZFS Pools | 📂 Shares (SMB / NFS) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `truenas` | 🟢 **Online** | `25.10.10` | 5d 4h | **2** | **1** SMB / **1** NFS |

---

## 🗄️ ZFS Storage Pools

| 🏷️ Pool Name | 🚦 Status | 💾 Used / Total | 📊 Capacity | 🧹 Last Scrub |
| :--- | :---: | :---: | :---: | :---: |
| **nvme** | 🟢 ONLINE | `27.1 GB` / `197.0 GB` | **13.7%** | homelab-vm |
| **bulk-storage-pool** | 🟢 ONLINE | `6.46 TB` / `21.81 TB` | **29.6%** | homelab-vm |
### 🏗️ Proxmox Host Storage Backing (`pve-node-03` → VM `119`)

| TrueNAS Target / Pool | Proxmox Hardware (`pve-node-03`) | Physical Backing & Purpose |
| :--- | :--- | :--- |
| **TrueNAS Boot OS** | `scsi0` (`local-lvm:vm-homelab-vm`, 32 GB) | Virtual disk on `pve-node-03` local M.2 NVMe (`ssd=1`) for TrueNAS OS. |
| **`nvme` Pool** | `scsi6` (`local-lvm:vm-homelab-vm`, 200 GB) | Virtual disk on `pve-node-03` local M.2 NVMe (`ssd=1`, `discard=on`) for container configs and download directories. |
| **`bulk-storage-pool`** | `hostpci1` (`0000:04:00.0`, PCIe Passthrough) | **PCIe HBA Controller** passed directly to VM `119` with 4× 6 TB HGST 3.5" drives in **ZFS RAIDZ1** (~15.7 TiB usable). |

---

## 📁 ZFS Datasets

| 📂 Dataset | 💾 Used | 🆓 Free | 🗜️ Comp. | 📝 Comments |
| :--- | :---: | :---: | :---: | :--- |
| <code>bulk-storage-pool</code> | 4.7&nbsp;TB | 11.03&nbsp;TB | `LZ4` | 4x3.5 drives (mixed capacity) ZRaid1 in Darkrock (Biggest Tower) Server in Basement |
| <code>bulk-storage-pool/Fam</code> | 2&nbsp;MB | 11.03&nbsp;TB | `LZ4` | Root SMB Share for Windows Machines - Requires manual mapping |
| <code>bulk-storage-pool/Fam/BK</code> | 0&nbsp;MB | 11.03&nbsp;TB | `LZ4` | Only BK Can Access |
| <code>bulk-storage-pool/Fam/CK</code> | 0&nbsp;MB | 11.03&nbsp;TB | `LZ4` | Only CK Can Access |
| <code>bulk-storage-pool/Fam/Fam</code> | 1&nbsp;MB | 11.03&nbsp;TB | `LZ4` | All Fam Can Access via group 'fam' |
| <code>bulk-storage-pool/Fam/MK</code> | 0&nbsp;MB | 11.03&nbsp;TB | `LZ4` | Only MK Can Access |
| <code>bulk-storage-pool/Fam/MSK</code> | 0&nbsp;MB | 11.03&nbsp;TB | `LZ4` | Only MSK Can Access |
| <code>bulk-storage-pool/PlexMedia</code> | 4.69&nbsp;TB | 11.03&nbsp;TB | `LZ4` | Top Level Dir for all Plex Media (Movies, Shows, Music, Books) |
| <code>bulk-storage-pool/pve</code> | 0&nbsp;MB | 11.03&nbsp;TB | `LZ4` | NFS Shared to Proxmox Cluster Named nas-storage |
| <code>nvme</code> | 27.1&nbsp;GB | 163.8&nbsp;GB | `LZ4` | M.2 NVME drive in Darkrock Tower 200GB for Docker Container Configs and Downloads |
| <code>nvme/downloads</code> | 1.1&nbsp;GB | 163.8&nbsp;GB | `LZ4` | downloads directories for Movies, Shows, Books, Music |
| <code>nvme/hosting</code> | 23.5&nbsp;GB | 163.8&nbsp;GB | `LZ4` | Where config directories are stored for all docker containers |
---

## 🔗 SMB Shares

| 🏷️ Share Name | 📂 Host Path | 🚦 Enabled | 👁️ Browsable | 📝 Purpose / Comment |
| :--- | :--- | :---: | :---: | :--- |
| **Fam** | `/dir/storage/Fam` | 🟢 Yes | Yes | SMB Share for Network storage - Manually Map as O: Drive |
---

## 🌐 NFS Exports

| 📂 Export Path | 🚦 Enabled | 🖥️ Allowed Networks / Hosts | 📝 Comment |
| :--- | :---: | :--- | :--- |
| `/dir/storage/pve` | 🟢 Yes | `10.0.0.x`, `10.0.0.x`, `10.0.0.x`, `10.0.0.x` | PVE Shared Pool via NFS |