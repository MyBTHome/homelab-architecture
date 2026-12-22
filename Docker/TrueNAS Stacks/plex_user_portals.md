# plex_user_portals

> 🔄 **Last Synced:** 2026-12-21 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `119-truenas` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/TrueNAS-Media/tree/main/plex_user_portals" target="_blank" rel="noopener noreferrer">GitHub</a> | **3** | `plex_net`, `npm` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **seerr** | `seerr` | `ghcr.io/seerr-team/seerr:latest` | `plex_net, npm` | `${SEERR_CONFIG_PATH}` |
| **wizarr** | `wizarr` | `ghcr.io/wizarrrr/wizarr` | `plex_net, npm` | `${WIZARR_DATA_PATH}` |
| **aurral** | `aurral` | `ghcr.io/lklynet/aurral:latest` | `plex_net, npm` | `${AURRAL_CONFIG_PATH}`, `${HGST_PLEX_MEDIA_PATH}`, `${NVME_DOWNLOADS_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  plex_net:
    external: true
  npm:
    external: true

services:
  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    networks:
      - plex_net
      - npm
#    ports:
#      - "${SEERR_PORT}"
    init: true
    environment:
      - TZ=${MY_TZ}
    volumes:
      - ${SEERR_CONFIG_PATH}:/app/config
    healthcheck:
      test: wget --no-verbose --tries=1 --spider ${SEERR_LOCAL_HEALTH_URL} || exit 1
      start_period: 20s
      timeout: 3s
      interval: 15s
      retries: 3
    restart: unless-stopped

  wizarr:
    image: ghcr.io/wizarrrr/wizarr
    container_name: wizarr
    networks:
      - plex_net
      - npm
#    ports:
#      - "${WIZARR_PORT}"
    environment:
      - TZ=${MY_TZ}
      - APP_URL=${WIZARR_APP_URL}
      - DISABLE_BUILTIN_AUTH=false
    volumes:
      - ${WIZARR_DATA_PATH}:/data
    restart: unless-stopped

  aurral:
    image: ghcr.io/lklynet/aurral:latest
    container_name: aurral
    networks:
      - plex_net
      - npm
 #   ports:
 #    - "${AURRAL_PORT}"
    environment:
      - TZ=${MY_TZ}
      - PUID=1000
      - PGID=1000
      - DOWNLOAD_FOLDER=${AURRAL_DOWNLOAD_TARGET}
      - TRUST_PROXY=true
      - AURRAL_PUBLIC_URL=https://aurral.example.com
      - OIDC_ENABLED=true
      - OIDC_ISSUER=${AURRAL_OIDC_ISSUER}
      - OIDC_CLIENT_ID: <REDACTED>}
      - OIDC_CLIENT_SECRET: <REDACTED>}
      - OIDC_REDIRECT_URI=${AURRAL_OIDC_REDIRECT_URI}
      - OIDC_DEFAULT_ROLE=user
      - OIDC_ADMIN_GROUPS=${AURRAL_OIDC_ADMIN_GROUPS}
      - OIDC_GROUPS_CLAIM=groups
      - DISABLE_LOCAL_LOGIN=true
    volumes:
      - ${AURRAL_CONFIG_PATH}:/config
      - ${HGST_PLEX_MEDIA_PATH}:/data
      - ${NVME_DOWNLOADS_PATH}:/downloads
    restart: unless-stopped
```