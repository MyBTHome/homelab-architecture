# postgres

> 🔄 **Last Synced:** 2026-12-21 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/postgres" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `postgres` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **postgres** | `db-postgres` | `postgres:16` | `postgres` | `postgres_data` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  postgres:
    image: postgres:16
    container_name: db-postgres
    restart: always
    environment:
      # This tells PostgreSQL to get the superuser password from the secrets file.
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_root_password
    secrets:
      - postgres_root_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
#    ports:
#      - "5432:5432"
    networks:
      - postgres
    labels:
      - "com.centurylinklabs.watchtower.enable=false"

secrets:
  postgres_root_password: <REDACTED> ${POSTGRES_SECRET_FILE}

volumes:
  postgres_data:
    name: ${POSTGRES_VOLUME_NAME}

networks:
  postgres:
    external: true
```