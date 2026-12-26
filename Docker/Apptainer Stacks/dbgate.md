# dbgate

> 🔄 **Last Synced:** 2026-12-26 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/dbgate" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `mariadb`, `postgres`, `mongo`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **dbgate** | `db-gate` | `dbgate/dbgate:latest` | `mariadb, postgres, mongo, proxy` | `dbgate_data`, `${NXTCLD_DB_BAK_DIR}`, `${GENERAL_DB_BAK_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:

  dbgate:
    image: dbgate/dbgate:latest
    container_name: db-gate
    restart: unless-stopped
#    ports:
#      - "8091:3000"
    networks:
      - mariadb
      - postgres
      - mongo
      - proxy
    volumes:
      # This maps a local folder to the container's config directory for persistence
      - dbgate_data:/home/automation/.dbgate
      - ${NXTCLD_DB_BAK_DIR}:/home/automation/.dbgate/files/nextcloud:ro
      - ${GENERAL_DB_BAK_DIR}:/home/automation/.dbgate/files/general:ro
#      - ${LOGIN_CRED_DIR}:/home/dbgate-docker/data    # Optional: Add login credentials for the web interface
    environment:
      # Set a password for the 'admin' user to secure access
#      LOGIN: ${LOGIN_USER}
      PERMISSIONS: admin
      DBGATE_ROOT_DIR: ${DBGATE_ROOT_DIR}
      FILE_BROWSER_ROOT: /backups
#      PASSWORD: 
   
#    secrets:
#      - dbgate_admin_password

#secrets:
#  dbgate_admin_password:
#    file: /srv/docker_secrets/dbgate_admin_password.txt

networks:
  mariadb:
    external: true
  postgres:
    external: true
  mongo:
    external: true
  proxy:
    external: true

volumes:
  dbgate_data:
    name: dbgate
```