# bookstack

> 🔄 **Last Synced:** 2026-12-22 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/bookstack" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `mariadb`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **bookstack** | `bookstack` | `linuxserver/bookstack:latest` | `mariadb, proxy` | `${BOOKSTACK_CONFIG_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  bookstack:
    image: linuxserver/bookstack:latest
    container_name: bookstack
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
      - APP_URL=${APP_URL}
      - APP_KEY=${APP_KEY}
      - APP_DEBUG=false
      - DB_HOST=${DB_HOST}
      - DB_PORT=${DB_PORT}
      - DB_DATABASE=${DB_DATABASE}
      - DB_USERNAME=${DB_USERNAME}
      - DB_PASSWORD: <REDACTED>}
      - AUTH_METHOD=${AUTH_METHOD}
      - OIDC_NAME=${OIDC_NAME}
      - OIDC_CLIENT_ID: <REDACTED>}
      - OIDC_CLIENT_SECRET: <REDACTED>}
      - OIDC_ISSUER=${OIDC_ISSUER}
      - OIDC_ISSUER_DISCOVER=${OIDC_ISSUER_DISCOVER}
      - AUTH_AUTO_INITIATE=${AUTH_AUTO_INITIATE}
      - OIDC_END_SESSION_ENDPOINT=${OIDC_END_SESSION_ENDPOINT}
      - OIDC_USER_TO_GROUPS=true
      - OIDC_GROUPS_CLAIM=groups
      - OIDC_REMOVE_FROM_GROUPS=true
      - OIDC_FETCH_AVATAR=true
    volumes:
      - ${BOOKSTACK_CONFIG_DIR}:/config
#    ports:
#      - ${BOOKSTACK_PORT}:80
    restart: unless-stopped
    networks:
      - mariadb
      - proxy

networks:
  mariadb:
    external: true
  proxy:
    external: true
```