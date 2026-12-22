# Host & Configuration Backups (proxmox-backup-client)

## Overview
In addition to Proxmox VE VM/LXC backups, PBS receives daily agent-based backups orchestrated via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> onto datastore <code>Seagate</code>.

| Backup ID | Source Workload | Schedule (CST) | Contents | Orchestration Runbook |
| :--- | :--- | :--- | :--- | :--- |
| **`host/apptainer`** | Nextcloud & MariaDB (`apptainer.example.com`) | `2:00 AM` Daily | `/mnt/nxtcld/` user data + uncompressed `clouddb_YYYYMMDD.sql` + `RESTORE_README.txt` | <a href="/books/ansible">Ansible → Chapter 5</a> |
| **`host/opnsense`** | OPNsense Firewall (`firewall.example.com`) | `2:15 AM` Daily | Active `config.xml` pulled via OPNsense REST API (`opnsense_config.pxar`) | <a href="/books/ansible">Ansible → Chapter 5</a> |