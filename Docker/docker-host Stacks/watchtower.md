# watchtower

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
| **watchtower** | `watchtower` | `containrrr/watchtower:latest` | `default` | `/var/run/docker.sock` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  watchtower:
    image: containrrr/watchtower:latest
    container_name: watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - WATCHTOWER_CLEANUP=true
      - WATCHTOWER_POLL_INTERVAL=3600 # Check every hour
    # Optional: Watch only specific containers by naming them here, or omit to watch all
    # command:
    #   - container_name_1
    #   - container_name_2
```