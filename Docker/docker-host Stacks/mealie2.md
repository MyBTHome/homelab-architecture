# mealie2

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
| **mealie** | `mealie2` | `ghcr.io/mealie-recipes/mealie:latest` | `default` | `/dir/appdata/mealie/data` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  mealie:
    image: ghcr.io/mealie-recipes/mealie:latest
    container_name: mealie2

    ports:
        - "9925:9000" # 
    deploy:
      resources:
        limits:
          memory: 1000M # 
    volumes:
      - /dir/appdata/mealie/data:/app/data/
 #     - /dir/appdata/mealie/data/ssl/cert.pem:/app/data/ssl/cert.pem
 #     - /dir/appdata/mealie/data/ssl/key.pem:/app/data/ssl/key.pem
    environment:
    # Set Backend ENV Variables Here
      - DB_ENGINE=postgres
      - DEFAULT_GROUP=Homelab Home
      - ALLOW_SIGNUP=false
    #  - PUID=1000
    #  - PGID=homelab-vm=America/Chicago
      - MAX_WORKERS=1
      - WEB_CONCURRENCY=1
      - BASE_URL=https://<service>.example.com
      - POSTGRES_USER=mealie2
      - POSTGRES_PASSWORD: <REDACTED>
      - POSTGRES_SERVER=192.168.0.homelab-vm=homelab-vm=mealie2
  #    - TLS_CERTIFICATE_PATH=/app/data/cert.pem
  #    - TLS_PRIVATE_KEY_PATH=/app/data/key.pem
      - THEME_DARK_PRIMARY=#E58325
      - SMTP_HOST=${GLOBAL_EMAIL_HOST}
      - SMTP_PORT=${GLOBAL_EMAIL_PORT}
      - SMTP_FROM_NAME=Homelab-Mealie
      - SMTP_AUTH_STRATEGY=TLS
      - SMTP_FROM_EMAIL=${GLOBAL_EMAIL_FROM}
      - SMTP_USER=${GLOBAL_EMAIL_USERNAME}
      - SMTP_PASSWORD: <REDACTED>}
      - OIDC_AUTH_ENABLED=true
      - OIDC_AUTO_REDIRECT=true
      - OIDC_SIGNUP_ENABLED=true
      - OIDC_USER_CLAIM=preferred_username
      - OIDC_CONFIGURATION_URL=https://<service>.example.com/application/o/mealie2/.well-known/openid-configuration
      - OIDC_REMEMBER_ME=true
      - OIDC_CLIENT_ID: <REDACTED>
      - OIDC_CLIENT_SECRET: <REDACTED>
      - OIDC_PROVIDER_NAME=BT-Authentik
      - OIDC_ADMIN_GROUP=ldapadmins
      - OIDC_USER_GROUP=ldapusers
#      - OIDC_GROUPS_CLAIM=groups
    restart: always

#  postgres:
#    container_name: mealie-db
#    image: postgres:15
#    restart: always
#    volumes:
#      - /dir/appdata/mealie/pgdata:/var/lib/postgresql/data
#    environment:
#      POSTGRES_PASSWORD: <REDACTED>
#      POSTGRES_USER: mealie
#      PGUSER: mealie
#    healthcheck:
#      test: ["CMD", "pg_isready"]
#      interval: 30s
#      timeout: 20s
#      retries: 3
```