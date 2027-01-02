# termix

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `postgres`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **termix-server** | `termix-server` | `ghcr.io/termix-ssh/termix:latest` | `postgres, proxy` | `${APP_DATA_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
 termix-server:
    image: ghcr.io/termix-ssh/termix:latest
    container_name: termix-server
    restart: unless-stopped
#    ports:
#      - "8080:8080"
    environment:
      - DATABASE_DIALECT=postgres
      - DATABASE_URL=${DATABASE_URL}
      - JWT_SECRET: <REDACTED>}
      - APP_URL=${APP_URL}
    volumes:
      - ${APP_DATA_DIR}:/app/data
    networks:
      - postgres-net
      - proxy-net
  
networks:
  postgres-net:
    external: true
  proxy-net:
    external: true
```