# Configuration Backup & Disaster Recovery

## Overview
The live OPNsense firewall configuration (`config.xml`) is backed up automatically every night at **2:15 AM CST** to **Proxmox Backup Server** (`pbs-primary.example.com`). Because OPNsense runs on FreeBSD, backups are orchestrated off-host by **Ansible Semaphore**, which pulls the active XML configuration via the OPNsense REST API and pushes it to PBS using `proxmox-backup-client`.

<p class="callout info"><strong>What Gets Backed Up:</strong> <code>config.xml</code> captures interfaces, VLANs, firewall rules, NAT, Kea DHCP leases/reservations, WireGuard keys/peers, Dynamic DNS, certificates/CAs, local users, and all plugin configurations. Installed plugin packages reinstall automatically upon restore once WAN connectivity initializes.</p>

## Backup Specifications

| Parameter | Detail |
| :--- | :--- |
| **Target Host** | `firewall.example.com` (OPNsense `26.7.11_1+`) |
| **Schedule** | `2:15 AM` CST Daily (`15 2 * * *` via Ansible Semaphore) |
| **API Endpoint** | `GET /api/core/backup/download/this` (`ansible` user → group privilege **Diagnostics: Configuration History**) |
| **Primary Destination** | `pbs-primary.example.com:8007` → Datastore `Seagate` → `host/opnsense` (`opnsense_config.pxar`) |
| **Secondary Replication** | Pulled daily at `7:00 AM` CST to `pbs-secondary` (`Acer`) |
| **Retention Policy** | `Last: 1, Daily: 7, Weekly: 4, Monthly: 3` (enforced centrally on `pbs-primary` at `2:30 AM` CST) |
| **Automation Runbook** | <a href="/books/ansible">Ansible Book → Chapter 5: OPNsense PBS Configuration Backup</a> |

## Disaster Recovery & Full Restore Procedure
1. **Fresh Install:** Install a matching or newer version of **OPNsense** on replacement hardware or a new Proxmox VM and complete initial interface assignment so you can reach the WebGUI over LAN.
2. **Retrieve Backup XML:**
   * Open the **PBS WebUI** (`https://pbs-primary.example.com` or 'pbs-secondary.example.com' if primary is offline).
     * **Sign in with Authentik!**
   * Navigate to **Datastore (`Seagate`) → Content → `host/opnsense`** and expand the latest `opnsense_config.pxar` snapshot.
   * Click the **Browse (`📁`) icon** next to `opnsense_config.pxar.didx` (highlighted below).
[> *[Image placeholder: image-1797391592728.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1797391592728.png)
   * Download `opnsense-config_YYYYMMDD.xml`.
[> *[Image placeholder: image-1797391665979.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1797391665979.png)
3. **Restore Configuration:**
   * Log into the fresh OPNsense WebUI (`https://10.0.0.x` or assigned LAN IP).
   * Navigate to **System → Configuration → Backups**.
   * Under **Restore Backup**, choose `opnsense-config_YYYYMMDD.xml` and click **Restore Configuration**.
4. **Reboot & Verify:**
   * OPNsense will reboot automatically, apply all interfaces/VLANs/firewall rules, and reinstall configured plugins once WAN internet connectivity comes online.
   * Verify WireGuard tunnels, Kea DHCP leases, and DNS resolution after boot completes.