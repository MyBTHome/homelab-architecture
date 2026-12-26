# plex_brainz

> 🔄 **Last Synced:** 2026-12-26 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `119-truenas` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/TrueNAS-Media/tree/main/plex_brainz" target="_blank" rel="noopener noreferrer">GitHub</a> | **7** | `plex_net`, `npm` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **plex** | `plex` | `lscr.io/linuxserver/plex:latest` | `plex_net` | `${PLEX_CONFIG_DIR}`, `${HGST_PLEX_MEDIA_PATH}`, `${PLEX_TRANSCODE_DIR}` |
| **jellyfin** | `jellyfin` | `lscr.io/linuxserver/jellyfin:latest` | `plex_net, npm` | `${JELLYFIN_CONFIG_DIR}`, `${HGST_PLEX_MEDIA_PATH}`, `${JELLYFIN_TRANSCODE_DIR}` |
| **lidarr** | `lidarr` | `linuxserver/lidarr:nightly` | `plex_net, npm` | `${LIDARR_CONFIG_PATH}`, `${HGST_PLEX_MEDIA_PATH}`, `${NVME_DOWNLOADS_PATH}`, `${HOST_DOCKER_SOCK_PATH}` |
| **sonarr** | `sonarr` | `linuxserver/sonarr:latest` | `plex_net, npm` | `${SONARR_CONFIG_PATH}`, `${HGST_PLEX_MEDIA_PATH}`, `${NVME_DOWNLOADS_PATH}` |
| **radarr** | `radarr` | `linuxserver/radarr:latest` | `plex_net, npm` | `${RADARR_CONFIG_PATH}`, `${HGST_PLEX_MEDIA_PATH}`, `${NVME_DOWNLOADS_PATH}` |
| **bazarr** | `bazarr` | `linuxserver/bazarr:latest` | `plex_net, npm` | `${BAZARR_CONFIG_PATH}`, `${HGST_PLEX_MEDIA_PATH}`, `${NVME_DOWNLOADS_PATH}` |
| **recyclarr** | `recyclarr` | `recyclarr/recyclarr:8` | `plex_net` | `${RECYCLARR_CONFIG_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  plex_net:
    external: true
  npm:
    external: true
    
services:  
  plex:
    image: lscr.io/linuxserver/plex:latest
    container_name: plex
    ports:
      - 32400:32400/tcp
    networks:
#      - npm
      - plex_net
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=${MY_TZ}
      - VERSION=public
#      - PLEX_CLAIM= #optional
      - NVIDIA_VISIBLE_DEVICES=all
      - NVIDIA_DRIVER_CAPABILITIES=all
    volumes:
      - ${PLEX_CONFIG_DIR}:/config
      - ${HGST_PLEX_MEDIA_PATH}:/data
      - ${PLEX_TRANSCODE_DIR}:/transcode
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped
    
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    ports:
       - 8096:8096/tcp
      # - 8920:8920/tcp # Optional: HTTPS port
      # - 7359:7359/udp # Optional: Local network auto-discovery
      # - 1900:1900/udp # Optional: DLNA
    networks:
      - plex_net
      - npm # Uncomment or keep as needed for Nginx Proxy Manager
    environment:
      - PUID=${MY_PUID} # Or 1000, matching your Plex permissions
      - PGID=${MY_PGID} # Or 1000
      - TZ=${MY_TZ}
      - JELLYFIN_PublishedServerUrl=https://jellyfin.${MY_DOMAIN} # Optional: helps with remote discovery
      - NVIDIA_VISIBLE_DEVICES=all
      - NVIDIA_DRIVER_CAPABILITIES=all
    volumes:
      - ${JELLYFIN_CONFIG_DIR}:/config
      - ${HGST_PLEX_MEDIA_PATH}:/data
      - ${JELLYFIN_TRANSCODE_DIR}:/transcode # Keep separate from Plex's transcode folder
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped

  lidarr:
    image: linuxserver/lidarr:nightly
    container_name: lidarr
    privileged: true
    networks:
      - plex_net
      - npm
#    ports:
#      - "${LIDARR_PORT}"
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
      - DOCKER_MODS=linuxserver/mods:universal-docker
      - DOCKER_GROUP_ID=${LIDARR_DOCKER_GID}
      - DOCKER_CONFIG=${LIDARR_CONTAINER_DOCKER_CONF}
      - LIDARR__AUTH__METHOD=External
      - LIDARR__SERVER__ALLOWEDHOSTS=lidarr,lidarr.${MY_DOMAIN}
    volumes:
      - ${LIDARR_CONFIG_PATH}:/config
      - ${HGST_PLEX_MEDIA_PATH}:/data
      - ${NVME_DOWNLOADS_PATH}:/downloads
      - ${HOST_DOCKER_SOCK_PATH}:/var/run/docker.sock:ro
    restart: unless-stopped

  sonarr:
    image: linuxserver/sonarr:latest
    container_name: sonarr
    networks:
      - plex_net
      - npm
#    ports:
#      - "${SONARR_PORT}"
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
      - SONARR__AUTH__METHOD=External
      - SONARR__SERVER__ALLOWEDHOSTS=sonarr,sonarr.${MY_DOMAIN}
    volumes:
      - ${SONARR_CONFIG_PATH}:/config
      - ${HGST_PLEX_MEDIA_PATH}:/data
      - ${NVME_DOWNLOADS_PATH}:/downloads
    restart: unless-stopped

  radarr:
    image: linuxserver/radarr:latest
    container_name: radarr
    networks:
      - plex_net
      - npm
#    ports:
#      - "${RADARR_PORT}"
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
      - RADARR__AUTH__METHOD=External
      - RADARR__SERVER__ALLOWEDHOSTS=radarr,radarr.${MY_DOMAIN}
    volumes:
      - ${RADARR_CONFIG_PATH}:/config
      - ${HGST_PLEX_MEDIA_PATH}:/data
      - ${NVME_DOWNLOADS_PATH}:/downloads
    restart: unless-stopped

  bazarr:
    image: linuxserver/bazarr:latest
    container_name: bazarr
    networks:
      - plex_net
      - npm
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
    volumes:
      - ${BAZARR_CONFIG_PATH}:/config
      - ${HGST_PLEX_MEDIA_PATH}:/data
      - ${NVME_DOWNLOADS_PATH}:/downloads
#    ports:
#      - "${BAZARR_PORT}"
    restart: unless-stopped

  recyclarr:
    image: recyclarr/recyclarr:8
    container_name: recyclarr
    user: ${MY_PUID}:${MY_PGID}
    networks:
      - plex_net
   # command: sync
    environment:
      - TZ=${MY_TZ}
      - RECYCLARR_CREATE_CONFIG=true
      - CRON_SCHEDULE=@daily
    volumes:
      - ${RECYCLARR_CONFIG_PATH}:/config
   # restart: "no"
    restart: unless-stopped
```