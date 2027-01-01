# Page 1: Master Automation & Backup Schedule

## Overview
To prevent resource contention, database lockups, or interrupted transfers during nightly OS patching windows, all Homelab patching waves, backup pipelines, certificate syncs, and documentation jobs are staggered in a strict nightly sequence. Local host `cron` jobs on `<service>.example.com` have been retired in favor of centralized orchestration in Semaphore UI.

<p class="callout info"><strong>Timing & Collision Avoidance:</strong> Pre-patch database dumps run at <code>10:30 PM</code> (30 minutes before patching waves start at <code>11:00 PM</code>). Heavy off-host PBS backups run at <code>2:00 AM</code>, <code>2:15 AM</code>, and <code>2:30 AM</code> after all patching waves and reboots complete, followed by BookStack documentation syncs at <code>3:15 AM</code> and off-host GitHub wiki backups at <code>3:30 AM</code>.</p>

## Nightly Maintenance & Backup Jobs

| Schedule Name | Semaphore Template | Cron Expression | Local Time (CST) | Target Inventory | Variable Groups |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Daily docker-host Database Backup** | `Backup Databases (docker-host)` | `30 22 * * *` | 10:30 PM Daily | `docker-host` | `SMTP Credentials` |
| **Sync Authentik LDAP Certs** | `Sync Authentik LDAP Certs` | `0 0 * * 0` | 12:00 AM Sunday | `docker-host` | *None* |
| **Daily Nextcloud+DB Backup** | `Backup Nextcloud (PBS)` | `0 2 * * *` | 2:00 AM Daily | `docker-host` | `SMTP Credentials`, `PBS Credentials` |
| **Daily OPNsense Config Backup** | `Backup OPNsense (PBS)` | `15 2 * * *` | 2:15 AM Daily | `Localhost` *(Semaphore)* | `OPNsense API`, `PBS Credentials`, `SMTP Credentials` |
| **Daily TrueNAS Hosting Backup** | `Backup TrueNAS Hosting (PBS)` | `30 2 * * *` | 2:30 AM Daily | `Localhost` *(Semaphore)* | `OpenBao`, `PBS Credentials`, `SMTP Credentials` |
| **Sync All Docs** | `Sync Docs - All Services` | `15 3 * * *` | 3:15 AM Daily | `Localhost` *(Semaphore)* | `BookStack API` + Service Variable Groups |
| **Backup BookStack to GitHub** | `Push Bookstack to Github` | `30 3 * * *` | 3:30 AM Daily | `Localhost` *(Semaphore)* | `BookStack API`, `SMTP Credentials` |
| **Sync Mailcow NPM Certs** | `Sync Certs - Mailcow` | `0 4 * * 0` | 4:00 AM Sunday | `Mailcow` / `NPM` | *None* |

## Weekly OS Patching Waves (`11:00 PM – 11:15 PM CST`)

| Schedule Name | Semaphore Template | Cron Expression | Local Time (CST) | Target Wave |
| :--- | :--- | :--- | :--- | :--- |
| **Monday Fleet Wave** | `Patch Monday Wave (Fleet)` | `0 23 * * 1` | 11:00 PM Monday | General Fleet VMs/LXCs |
| **Monday mail-server Wave** | `Patch Monday Wave (mail-server)` | `15 23 * * 1` | 11:15 PM Monday | Mailcow (`homelab-vm`) |
| **Wednesday Fleet Wave** | `Patch Wednesday Wave` | `0 23 * * 3` | 11:00 PM Wednesday | Secondary Fleet VMs/LXCs |
| **Wednesday pbs-primary** | `Patch pbs-primary` | `15 23 * * 3` | 11:15 PM Wednesday | Primary PBS (`pbs-primary`) |
| **Thursday pbs-secondary** | `Patch pbs-secondary` | `0 23 * * 4` | 11:00 PM Thursday | Secondary PBS (`pbs-secondary`) |
| **Friday Proxmox (pve-node-01)** | `Patch Proxmox - pve-node-01` | `0 23 * * 5` | 11:00 PM Friday | Proxmox Node (`pve-node-01`) |
| **Saturday Proxmox (pve-node-02)** | `Patch Proxmox - pve-node-02` | `0 23 * * 6` | 11:00 PM Saturday | Proxmox Node (`pve-node-02`) |
| **Sunday Proxmox (pve-node-03)** | `Patch Proxmox - pve-node-03` | `0 23 * * 0` | 11:00 PM Sunday | Proxmox Node (`pve-node-03`) |

## Notification & Alert Routing
* **Custom HTML Reports:** Backup playbooks (`Backup Nextcloud (PBS)`, `Backup OPNsense (PBS)`, `Backup TrueNAS Hosting (PBS)`, and `Push Bookstack to Github`) send formatted HTML summary emails from the Semaphore control node via `community.general.mail` using the `SMTP Credentials` Variable Group.
* **Duplicate Prevention:** Backup templates have **Suppress success notifications** enabled in Semaphore so only the HTML report is sent on healthy runs, while Semaphore's native `config.json` alerting triggers immediately if a playbook fails.