# Host & Configuration Backups (proxmox-backup-client)

## Overview
In addition to Proxmox VE VM/LXC backups, PBS receives daily agent-based backups orchestrated via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> onto datastore <code>Seagate</code>.

| Backup ID | Source Workload | Schedule (CST) | Contents | Orchestration Runbook |
| :--- | :--- | :--- | :--- | :--- |
| **`host/docker-host`** | Nextcloud & MariaDB (`<service>.example.com`) | `2:00 AM` Daily | `/dir/cloud-storage/` user data + uncompressed `clouddb_YYYYMMDD.sql` + `RESTORE_README.txt` | <a href="/books/ansible">Ansible → Chapter 5</a> |
| **`host/opnsense`** | OPNsense Firewall (`<service>.example.com`) | `2:15 AM` Daily | Active `config.xml` pulled via OPNsense REST API (`opnsense_config.pxar`) | <a href="/books/ansible">Ansible → Chapter 5</a> |