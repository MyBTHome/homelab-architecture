# GPU Passthrough: NVIDIA RTX 3060 12GB to VM <VMID> (docker-host)

## Overview
* **Proxmox Host:** `pve-node-02` (Cluster: `btproxmx`)
* **Target VM:** `<VMID> (docker-host)` (Ubuntu Server 24.04)
* **Hardware:** NVIDIA GeForce RTX 3060 12GB
* **PCIe Device ID:** `0000:07:00.0` (mapped as `hostpci0` with `pcie=1`)

## VM Hardware Configuration (`docker-host`)
* **BIOS:** OVMF (UEFI)
* **Machine Type:** `q35`
* **CPU Type:** `host` (6 cores)
* **Memory:** 24.00 GiB
* **PCI Device (`hostpci0`):** `0000:07:00.0,pcie=1` *(PCI-Express enabled)*

## Host Configuration Notes (`pve-node-02`)
1. **IOMMU Enabled:** Enabled in bootloader (`intel_iommu=on` or `amd_iommu=on` + `iommu=pt`).
2. **VFIO Modules Loaded (`/etc/modules`):**
   ```text
   vfio
   vfio_iommu_type1
   vfio_pci
   ```
3. **GPU Bound to `vfio-pci` (`/etc/modprobe.d/vfio.conf`):**
   * Verify device IDs on `pve-node-02` via `lspci -nn | grep -i nvidia`.
   * Ensure NVIDIA/Nouveau drivers are blacklisted on the Proxmox host so `vfio-pci` claims the RTX 3060 at boot.

## Related Documentation
* See the **Nextcloud** book ([GPU Hardware Transcoding (NVIDIA RTX 3060)](/books/nextcloud/page/gpu-hardware-transcoding-nvidia-rtx-3060)) for guest OS NVIDIA driver management, NVIDIA Container Toolkit setup, and `nextcloud-govod` troubleshooting.