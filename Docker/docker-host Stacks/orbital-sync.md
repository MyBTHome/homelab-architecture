# orbital-sync

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `default` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **orbital-sync** | `pihole_orbital` | `ghcr.io/mattwebbio/orbital-sync:latest` | `default` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:

   orbital-sync:
        image: ghcr.io/mattwebbio/orbital-sync:latest
        container_name: pihole_orbital
        environment:
          PRIMARY_HOST_BASE_URL: ${PRIMARY_HOST_BASE_URL}
          PRIMARY_HOST_PASSWORD: <REDACTED>}
          SECONDARY_HOSTS_1_BASE_URL: ${SECONDARY_HOSTS_1_BASE_URL}
          SECONDARY_HOSTS_1_PASSWORD: <REDACTED>}
          INTERVAL_MINUTES: 15  # Adjust sync interval as needed
          NODE_TLS_REJECT_UNAUTHORIZED: 0
```