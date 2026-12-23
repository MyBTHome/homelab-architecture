# devo

> 🔄 **Last Synced:** 2026-12-23 03:16:23 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/devo" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `postgres`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **devo** | `devo-server` | `devolutions/devolutions-server:release-2026.3` | `postgres, proxy` | `devo` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  devo:
    image: devolutions/devolutions-server:release-2026.3
    container_name: devo-server
    restart: unless-stopped
#    ports:
#      - "5000:5000"
    networks:
      - postgres
      - proxy
    environment:
      - DATABASE_TYPE=${DB_TYPE}
      - DATABASE_ENCRYPT=false
#     - DATABASE_TRUST_SERVER_CERTIFICATE=true
      - DATABASE_HOST=${DB_HOST}
      - DATABASE_NAME=${DATABASE_NAME}
      - DATABASE_USERNAME=${DATABASE_USERNAME}
      - DATABASE_PASSWORD: <REDACTED>}
      - HOSTNAME=${HOSTNAME}
      - WEB_SCHEME=http
      - PORT=5000
      - EXTERNAL_WEB_SCHEME=https
      - EXTERNAL_WEB_PORT=443
      - EXTERNAL_WEB_HOSTNAME=${HOSTNAME}
      - DVLS_DATABASE_UPGRADE_ON_STARTUP=true 
    volumes:
      - devo:/opt/devolutions/dvls/App_Data

volumes:
  devo:
    name: devo

networks:
  postgres:
    external: true
  proxy:
    external: true
```