# tabby-web

> 🔄 **Last Synced:** 2026-12-21 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/tabby-web" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `proxy`, `postgres` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **tabby-web** | `${TABBY_WEB_CONTAINER_NAME}` | `—` | `proxy, postgres` | `${TABBY_HOST_DATA_PATH}` |
| **eugeny-connection** | `${TABBY_GATEWAY_CONTAINER_NAME}` | `ghcr.io/eugeny/tabby-connection-gateway:master` | `proxy` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  proxy:
    external: true
  postgres:
    external: true

services:
  tabby-web:
    container_name: ${TABBY_WEB_CONTAINER_NAME}
    restart: unless-stopped
    # ports:
    #   - "${TABBY_EXTERNAL_PORT}:80"
    volumes:
      - ${TABBY_HOST_DATA_PATH}:/app/data
    build:
      context: .
      dockerfile_inline: |
        FROM ghcr.io/eugeny/tabby-web:latest
        RUN /venv/tabby-web-9TtSrW0h-py3.7/bin/pip install --upgrade social-auth-core
    environment:
      DATABASE_URL: ${DATABASE_URL}
      DEBUG: "False"
      PORT: 80
      ALLOWED_HOSTS: ${ALLOWED_HOSTS}
      AUTHENTICATION_BACKENDS: social_core.backends.open_id_connect.OpenIdConnectAuth
      SOCIAL_AUTH_OIDC_KEY: ${SOCIAL_AUTH_OIDC_KEY}
      SOCIAL_AUTH_OIDC_SECRET: <REDACTED>}
      SOCIAL_AUTH_OIDC_OIDC_ENDPOINT: ${SOCIAL_AUTH_OIDC_OIDC_ENDPOINT}
      SOCIAL_AUTH_OIDC_NAME: "Authentik"
    networks:
      - proxy
      - postgres

  eugeny-connection:
    image: 'ghcr.io/eugeny/tabby-connection-gateway:master'
    container_name: ${TABBY_GATEWAY_CONTAINER_NAME}
    restart: unless-stopped
    command: --token-auth --host 0.0.0.0
    environment:
      - TABBY_AUTH_TOKEN: <REDACTED>}
    networks:
      - proxy
```