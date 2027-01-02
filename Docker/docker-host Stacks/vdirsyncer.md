# vdirsyncer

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
| **vdirsyncer** | `vdirsyncer` | `bleala/vdirsyncer:latest` | `default` | `/opt/mailcow-dockerized/config`, `/opt/mailcow-dockerized/status` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  vdirsyncer:
    image: bleala/vdirsyncer:latest
    container_name: vdirsyncer
    restart: unless-stopped
    environment:
      - AUTOSYNC=true
      - CRON_TIME=*/15 * * * *  # Syncs every 15 minutes
      - VDIRSYNCER_SYNC_FLAGS=--force-delete # Optional: flags for the sync command
    volumes:
      - /opt/mailcow-dockerized/config:/vdirsyncer/config
      - /opt/mailcow-dockerized/status:/vdirsyncer/status
```