# mealie

> 🔄 **Last Synced:** 2026-12-23 03:16:23 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/mealie" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy`, `postgres`, `ollama` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **mealie** | `mealie` | `ghcr.io/mealie-recipes/mealie:latest` | `proxy, postgres, ollama` | `${APP_DATA_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  mealie:
    image: ghcr.io/mealie-recipes/mealie:latest
    container_name: mealie
#    ports:
#        - "9925:9000"
    deploy:
      resources:
        limits:
          memory: 1000M
    networks:
      - proxy
      - postgres
      - ollama
    volumes:
      - ${APP_DATA_DIR}:/app/data/
    environment:
      - DB_ENGINE=postgres
      - DEFAULT_GROUP=Homelab Home
      - ALLOW_SIGNUP=false
      - ALLOW_PASSWORD_LOGIN=false
 #     - PUID=1000
 #     - PGID=1000
      - TZ=${TIME_ZONE}
      - MAX_WORKERS=1
      - WEB_CONCURRENCY=1
      - BASE_URL=${BASE_URL}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD: <REDACTED>}
      - POSTGRES_SERVER=postgres
      - POSTGRES_DB=${POSTGRES_DB}
      - THEME_DARK_PRIMARY=#E58325
      - SMTP_HOST=${SMTP_HOST}
      - SMTP_PORT=587
      - SMTP_FROM_NAME=Homelab-Mealie
      - SMTP_AUTH_STRATEGY=TLS
      - SMTP_FROM_EMAIL=${SMTP_FROM_EMAIL}
      - SMTP_USER=${SMTP_USER}
      - SMTP_PASSWORD: <REDACTED>}
      - OIDC_AUTH_ENABLED=true
      - OIDC_AUTO_REDIRECT=true
      - OIDC_SIGNUP_ENABLED=true
      - OIDC_USER_CLAIM=preferred_username
      - OIDC_CONFIGURATION_URL=${OIDC_CONFIGURATION_URL}
      - OIDC_REMEMBER_ME=true
      - OIDC_CLIENT_ID: <REDACTED>}
      - OIDC_CLIENT_SECRET: <REDACTED>}
      - OIDC_PROVIDER_NAME=BT-Authentik
      - OIDC_ADMIN_GROUP=${OIDC_ADMIN_GROUP}
      - OIDC_USER_GROUP=${OIDC_USER_GROUP}
      - OIDC_GROUPS_CLAIM=groups
    restart: always

networks:
  postgres:
    external: true
  proxy:
    external: true
  ollama:
    external: true
```