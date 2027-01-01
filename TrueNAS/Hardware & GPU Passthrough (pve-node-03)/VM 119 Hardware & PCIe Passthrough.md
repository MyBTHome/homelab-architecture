# VM 119 Hardware & PCIe Passthrough

## Overview
TrueNAS runs virtualized as **VM `119` (`truenas`)** on [Proxmox VE host](https://<service>.example.com) **`pve-node-03`**, using `q35` + `OVMF` (UEFI) with direct PCIe passthrough for both the **NVIDIA GeForce GTX 1660 SUPER** GPU (hardware transcoding) and the **Broadcom / LSI SAS2008 HBA** (native ZFS disk access for `bulk-storage-pool`).

---

## 1. VM `119` Compute & Network Specification (`pve-node-03`)

| Parameter | Configuration | Notes |
| :--- | :--- | :--- |
| **Proxmox Host / VMID** | `pve-node-03` / VM `119` (`truenas`) | `onboot: 1` (starts automatically with `pve-node-03`) |
| **Machine & BIOS** | `q35` / `OVMF` (UEFI) | `efidisk0: local-lvm:vm-homelab-vm` (`4M`) |
| **CPU Allocation** | `6` vCPUs (`1` socket, `type: host`) | Passes host CPU instruction sets directly to TrueNAS |
| **Memory** | `32,768 MiB` (`32 GiB`, `balloon: 0`) | Ballooning disabled (`balloon: 0`) as required for PCIe passthrough & ZFS ARC |
| **Network Interface** | `net0` (`e1000`, `vmbr0`, `tag=6`, `firewall=1`) | Isolated on VLAN `6` |
| **Guest Agent & Display** | `agent: 1` / `vga: qxl` | QEMU guest agent enabled for clean shutdowns & IP reporting |

> **🛡️ Proxmox Firewall Enforcement (`firewall=1`)**
> VM `119`'s virtual NIC (`net0`) has Proxmox firewall filtering enabled (`firewall=1`) on VLAN `6`. Inbound and outbound traffic rules for `truenas-vm` are enforced at the hypervisor level by `pve-firewall`—see [Cluster Firewall Architecture & Rules](https://<service>.example.com/books/proxmox/page/cluster-firewall-architecture-rules) under **Datacenter Firewall** and the [pve-node-03 → VM & LXC Inventory](https://<service>.example.com/books/proxmox/page/vm-lxc-inventory-iDD) rules table in the **Proxmox** book.

---

## 2. PCIe Passthrough Devices (`hostpci`)
Two physical PCIe devices are passed through directly to `truenas-vm` via `VFIO`:

| Proxmox Slot | Host PCIe Bus ID | Device Description | PCI ID | Purpose in TrueNAS |
| :--- | :--- | :--- | :--- | :--- |
| **`hostpci0`** | `0000:01:00` (`pcie=1`) | **NVIDIA TU116 [GeForce GTX 1660 SUPER]** (`6 GiB` VRAM) | `10de:21c4` | Hardware NVENC/NVDEC transcoding for **Plex** and **Jellyfin** (`NVIDIA_VISIBLE_DEVICES=all`) |
| **`hostpci1`** | `0000:04:00` (`pcie=1`) | **Broadcom / LSI SAS2008 PCI-Express Fusion-MPT SAS-2** | `1000:0072` | Direct IT-mode HBA access to all `HGST` drives so ZFS manages SMART & disks natively |

*(Note: `0000:01:00` passes the full multifunction IOMMU group—VGA `01:00.0`, Audio `01:00.1`, USB `01:00.2`, and Serial Bus `01:00.3`—cleanly to the guest.)*

---

## 3. Storage Mapping (Virtual Disks vs. HBA Passthrough)

| Proxmox Device | Backing Storage / Controller | Size / Specs | Role in TrueNAS |
| :--- | :--- | :--- | :--- |
| **`scsi0`** | `local-lvm:vm-homelab-vm` | `32 GiB` (`iothread=1, ssd=1`) | TrueNAS SCALE `boot-pool` (`boot=order=scsi0`) |
| **`scsi6`** | `local-lvm:vm-homelab-vm` | `200 GiB` (`discard=on, ssd=1`) | Backing virtual disk for `nvme` ZFS pool (`nvme/hosting` & `nvme/downloads`) |
| **`hostpci1`** | LSI SAS2008 HBA (`0000:04:00`) | `4×` 3.5" HGST HDDs | Direct IT-mode SAS/SATA controller for `bulk-storage-pool` (`RAIDZ1`, `/dir/storage/media`) |

---

## 4. Verification Commands
* **Verify GPU & Driver Inside TrueNAS (`truenas-vm`):**
  ```bash
  nvidia-smi
  ```
  *(Expected: `NVIDIA GeForce GTX 1660 SUPER`, Driver `580.173.02`, CUDA `13.0`, `6144MiB` VRAM.)*
* **Verify Active Plex / Jellyfin Hardware Transcodes:**
  ```bash
  nvidia-smi pmon -c 1
  ```
* **Inspect Proxmox VM Config (`pve-node-03`):**
  ```bash
  sudo /usr/sbin/qm config 119
  ```