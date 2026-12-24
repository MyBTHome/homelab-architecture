# plex_metadata

> 🔄 **Last Synced:** 2026-12-24 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `119-truenas` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/TrueNAS-Media/tree/main/plex_metadata" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `plex_net`, `npm` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **tautulli** | `tautulli` | `linuxserver/tautulli:latest` | `plex_net, npm` | `${TAUTULLI_CONFIG_PATH}` |
| **kometa** | `kometa` | `linuxserver/kometa:latest` | `plex_net` | `${KOMETA_CONFIG_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  plex_net:
    external: true
  npm:
    external: true

services: 

  tautulli:
    image: linuxserver/tautulli:latest
    container_name: tautulli
    networks:
      - plex_net
      - npm
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
    volumes:
      - ${TAUTULLI_CONFIG_PATH}:/config
#    ports:
#      - "${TAUTULLI_PORT}"
    restart: unless-stopped  

  kometa:
    image: linuxserver/kometa:latest
    container_name: kometa
    networks:
      - plex_net
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
      - KOMETA_RUN=True
    volumes:
      - ${KOMETA_CONFIG_PATH}:/config
    restart: unless-stopped
```