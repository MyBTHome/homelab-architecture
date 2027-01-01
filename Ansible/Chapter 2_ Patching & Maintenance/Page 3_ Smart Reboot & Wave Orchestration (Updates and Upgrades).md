# Page 3: Smart Reboot & Wave Orchestration (Updates and Upgrades)

## Overview
Rather than patching the entire infrastructure simultaneously, Homelab divides updates into **day-based maintenance waves** running at **11:00 PM / 11:15 PM (`America/Chicago`)**. This ensures critical dependencies (reverse proxy, identity/SSO, mail, backup servers, and cluster hypervisors) never reboot at the same time and cluster quorum is always preserved.

---

## 1. Weekly Maintenance Schedule Matrix (`America/Chicago`)


| Day & Time | Cron Expression | Semaphore Schedule | Task Template | Target Host(s) | Upgrade Mode |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Monday @ 11:00 PM** | `0 23 * * 1` | `Monday Fleet Wave` | `Patch Monday Wave (Fleet)` | `docker-host`, `unifi-controller` | `dist` |
| **Monday @ 11:15 PM** | `15 23 * * 1` | `Monday mail-server Wave` | `Patch Monday Wave (mail-server)` | `mail-server` | `dist` |
| **Wednesday @ 11:00 PM** | `0 23 * * 3` | `Wednesday Fleet Wave` | `Patch Wednesday Wave` | `ubuntu-vm`, `semaphore` | `dist` |
| **Wednesday @ 11:15 PM** | `15 23 * * 3` | `Wednesday pbs-primary` | `Patch pbs-primary` | `pbs-primary` | `dist` |
| **Thursday @ 11:00 PM** | `0 23 * * 4` | `Thursday pbs-secondary` | `Patch pbs-secondary` | `pbs-secondary` | `dist` |
| **Friday @ 11:00 PM** | `0 23 * * 5` | `Friday Proxmox (pve-node-01)` | `Patch Proxmox - pve-node-01` | `pve-node-01` | `dist` |
| **Saturday @ 11:00 PM** | `0 23 * * 6` | `Saturday Proxmox (pve-node-02)` | `Patch Proxmox - pve-node-02` | `pve-node-02` | `dist` |
| **Sunday @ 11:00 PM** | `0 23 * * 0` | `Sunday Proxmox (pve-node-03)` | `Patch Proxmox - pve-node-03` | `pve-node-03` | `dist` |

---

## 2. How Wave Isolation Works (`Limit` + `serial: 1`)
* **Semaphore `Limit` Filter:** Each Task Template attaches a specific group or hostname filter (e.g., `monday_wave`, `wednesday_wave`, `pve-node-01`) so a single shared playbook only targets that night's designated host(s).
* **Sequential Execution (`serial: 1`):** Multi-host waves (such as `monday_wave`) execute sequentially one host at a time (`serial: 1`), ensuring `proxy` and `docker-host` never reboot at the exact same moment.
* **Hypervisor Quorum Protection:** Proxmox VE nodes (`pve-node-01`, `pve-node-02`, `pve-node-03`) and Proxmox Backup Servers (`pbs-primary`, `pbs-secondary`) are isolated onto separate days so at least two cluster nodes remain online at all times during kernel reboots.

---

## 3. Conditional Reboot Logic (`/var/run/reboot-required`)
Both `apt-update.yml` and `proxmox-update.yml` inspect `/var/run/reboot-required` after package upgrades complete:
* **If no kernel or core library update occurred:** The reboot task is skipped (`Rebooted: NO`), minimizing service interruption.
* **Standard Hosts (`ansible.builtin.reboot`):** When `/var/run/reboot-required` exists, Ansible initiates a controlled reboot, waits for SSH to return (`reboot_timeout: 300` for VMs/LXCs; `600` for Proxmox/PBS nodes), and confirms the new kernel version in the post-run HTML email report.
* **Semaphore Control Node (`shutdown -r +1`):** When `semaphore` (`control_node`) requires a reboot on Wednesday nights, it schedules a 1-minute delayed reboot (`shutdown -r +1`) rather than an immediate `ansible.builtin.reboot` so Semaphore can finish emailing its HTML patch report before going down.
* **OpenBao Auto-Unseal Continuity:** Staggering `docker-host` (Monday) and `semaphore` (Wednesday)—combined with `seal "static"` on `homelab-vm` and `seal "transit"` on `docker-host`—ensures both OpenBao instances unseal 100% automatically after any wave or hypervisor reboot (`pve-node-01` on Friday, `pve-node-02` on Saturday).