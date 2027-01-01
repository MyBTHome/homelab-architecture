# postgres

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `postgres` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **postgres** | `postgres-host` | `postgres:16` | `postgres` | `${PG_DATA_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  postgres-net:
    image: postgres:16
    container_name: postgres-host
    restart: always
    environment:
      POSTGRES_PASSWORD: <REDACTED>}
    volumes:
      - ${PG_DATA_DIR}:/var/lib/postgresql/data
#    ports:
#      - "5432:5432"
    networks:
      - postgres-net
    labels:
      - "com.centurylinklabs.watchtower.enable=false"

networks:
  postgres-net:
    external: true
```