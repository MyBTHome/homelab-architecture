# Infisical

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `proxy`, `postgres`, `infisical` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **backend** | `infisical-backend` | `infisical/infisical:v0.167.17` | `proxy, postgres, infisical` | — |
| **redis** | `infisical-dev-redis` | `redis` | `infisical` | `/dir/appdata/infisical/redis/data` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  backend:
    container_name: infisical-backend
    restart: unless-stopped
    depends_on:
      redis:
        condition: service_started
    image: infisical/infisical:v0.167.17 # PIN THIS TO A SPECIFIC TAG
    pull_policy: always
    env_file: .env
#    ports:
#      - 80:8080
    environment:
      SMTP_HOST: ${GLOBAL_EMAIL_HOST}
      SMTP_PORT: ${GLOBAL_EMAIL_PORT}
      SMTP_USERNAME: ${GLOBAL_EMAIL_USERNAME}
      SMTP_PASSWORD: <REDACTED>}
      SMTP_FROM_ADDRESS: ${GLOBAL_EMAIL_FROM}
      NODE_ENV: production
    networks:
      - proxy-net
      - postgres-net
      - infisical

  redis:
    image: redis
    container_name: infisical-dev-redis
    env_file: .env
    restart: always
    environment:
      - ALLOW_EMPTY_PASSWORD: <REDACTED>
    networks:
      - infisical
    volumes:
      - /dir/appdata/infisical/redis/data:/data
      
networks:
  infisical:
    driver: bridge
    name: infisical
  proxy-net:
    external: true
  postgres-net:
    external: true
```