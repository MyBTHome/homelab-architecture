# dbgate

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `mariadb`, `postgres`, `mongo`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **dbgate** | `db-admin-app` | `dbgate/dbgate:latest` | `mariadb, postgres, mongo, proxy` | `${DBGATE_DATA_DIR}`, `${NXTCLD_DB_BAK_DIR}`, `${GENERAL_DB_BAK_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  dbgate:
    image: dbgate/dbgate:latest
    container_name: db-admin-app
    restart: unless-stopped
#    ports:
#      - "8091:3000"
    networks:
      - mariadb-net
      - postgres-net
      - mongo-net
      - proxy-net
    volumes:
      - ${DBGATE_DATA_DIR}:/home/automation/.dbgate
      - ${NXTCLD_DB_BAK_DIR}:/home/automation/.dbgate/files/nextcloud:ro
      - ${GENERAL_DB_BAK_DIR}:/home/automation/.dbgate/files/general:ro
    environment:
      PERMISSIONS: admin
      DBGATE_ROOT_DIR: ${DBGATE_ROOT_DIR}
      FILE_BROWSER_ROOT: /backups

networks:
  mariadb-net:
    external: true
  postgres-net:
    external: true
  mongo-net:
    external: true
  proxy-net:
    external: true
```