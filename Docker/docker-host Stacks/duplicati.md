# duplicati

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
| **duplicati** | `btsrvm-cati` | `linuxserver/duplicati:latest` | `default` | `${CONFIG_DIR}`, `${BACKUP_DIR}`, `${SOURCE_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  duplicati:
    image: linuxserver/duplicati:latest
    container_name: btsrvm-cati
    environment:
      - PUID=0
      - PGID=0
      - TZ=America/Chicago
      - CLI_ARGS= #optional
    volumes:
      - ${CONFIG_DIR}:/config
      - ${BACKUP_DIR}:/backups
      - ${SOURCE_DIR}:/source
#    ports:
#      - 8200:8200
    network_mode: bridge
    restart: unless-stopped
```