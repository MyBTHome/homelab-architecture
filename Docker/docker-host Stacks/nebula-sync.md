# nebula-sync

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `default` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **nebula-sync** | `nebula-sync` | `ghcr.io/lovelaze/nebula-sync:latest` | `default` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  nebula-sync:
    image: ghcr.io/lovelaze/nebula-sync:latest
    container_name: nebula-sync
    restart: unless-stopped
    environment:
      - TZ=America/Chicago
      - NEBULA_CRON=*/5 * * * *
      - PRIMARY=${PRIMARY_NEBULA}|${NEBULA_SYNC_PRIMARY_PASSWORD}
      - REPLICAS=${REPLICAS_NEBULA}|${NEBULA_SYNC_REPLICAS_PASSWORD}
      - FULL_SYNC=true
      - SYNC_GRAVITY=true
```