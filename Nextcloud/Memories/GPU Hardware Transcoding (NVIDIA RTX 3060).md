# GPU Hardware Transcoding (NVIDIA RTX 3060)

## Summary
Nextcloud uses an NVIDIA GeForce RTX 3060 12GB GPU for hardware-accelerated video transcoding (`go-vod` / `nextcloud-govod` for Nextcloud Memories). The GPU is passed through at the hypervisor level from Proxmox node `pve-node-02` to VM `docker-host` and exposed to the container via the NVIDIA Container Toolkit (go to [Proxmox Passthrough page](https://<service>.example.com/books/proxmox/page/gpu-passthrough-nvidia-rtx-homelab-vm)).

---

## Infrastructure & Passthrough Path
1. **Proxmox Host (`pve-node-02`):**
   * **GPU:** NVIDIA GeForce RTX 3060 12GB (`0000:07:00.0`) bound to `vfio-pci`.
   * **VM `docker-host` Hardware:** `hostpci0` (`0000:07:00.0,pcie=1`), `q35` machine type, OVMF (UEFI) BIOS, `host` CPU.
2. **Guest OS (`docker-host` - Ubuntu Server 24.04):**
   * **Driver:** `nvidia-driver-homelab-vm`
   * **Container Runtime:** `nvidia-container-toolkit` configured for Docker (`nvidia-ctk runtime configure --runtime=docker`).
   * **Ansible Patching Note:** VM patching playbooks must use `upgrade: dist` (not `safe`) so matching `linux-modules-nvidia-*` kernel modules install automatically alongside kernel updates.

---

## Troubleshooting & Recovery
**Symptoms:**
* Nextcloud logs show `Transcode failed: Transcoder returned 0`.
* `nextcloud-govod` fails to start with `nvml error: driver not loaded`.

**Fix:**
1. SSH into `docker-host` and check if the GPU driver is loaded:
   ```bash
   nvidia-smi
   ```
2. If `nvidia-smi` fails to communicate with the driver (typically after a Linux kernel update), install matching headers/modules and reboot:
   ```bash
   sudo apt update
   sudo apt install --reinstall linux-headers-\$(uname -r)
   sudo apt dist-upgrade -y
   sudo reboot
   ```
3. Once `nvidia-smi` outputs the RTX 3060 table, restart Docker and start the transcoder container in **Arcane**:
   ```bash
   sudo systemctl restart docker
   ```