# nextcloud

> 🔄 **Last Synced:** 2026-12-23 03:16:23 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/nextcloud" target="_blank" rel="noopener noreferrer">GitHub</a> | **5** | `proxy`, `cloud`, `mariadb` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **nextcloud** | `cloud` | `linuxserver/nextcloud:latest` | `proxy, cloud, mariadb` | `${NEXTCLOUD_CONFIG_PATH}`, `${NEXTCLOUD_DATA_PATH}` |
| **go-vod** | `cloud-govod` | `radialapps/go-vod:latest` | `cloud` | `${NEXTCLOUD_DATA_PATH}` |
| **cache** | `cloud-redis` | `redis:latest` | `cloud` | `${REDIS_DATA_PATH}` |
| **notify_push** | `cloud-notify` | `icewind1991/notify_push:latest` | `proxy, cloud, mariadb` | — |
| **documentserver** | `cloud-office` | `onlyoffice/documentserver:latest` | `proxy, cloud` | `${ONLYOFFICE_LOG_PATH}`, `${ONLYOFFICE_DATA_PATH}`, `${ONLYOFFICE_FONTS_PATH}`, `${ONLYOFFICE_LIB_PATH}`, `${ONLYOFFICE_POSTGRES_PATH}`, `${ONLYOFFICE_RABBIT_PATH}`, `${ONLYOFFICE_REDIS_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  proxy:
    external: true
  mariadb:
    external: true
  cloud:
    name: ${CLOUD_NETWORK_NAME}
    driver: bridge

services:
  nextcloud:
    image: linuxserver/nextcloud:latest
    container_name: cloud
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TIME_ZONE}
      - DOCKER_MODS=linuxserver/mods:nextcloud-memories
      - INSTALL_PACKAGES=perl|exiftool
    volumes:
      - ${NEXTCLOUD_CONFIG_PATH}:/config
      - ${NEXTCLOUD_DATA_PATH}:/data
    restart: unless-stopped
    networks:
      - proxy
      - cloud
      - mariadb

  go-vod:
    image: radialapps/go-vod:latest
    container_name: cloud-govod
    restart: unless-stopped
    init: true
    depends_on:
      - nextcloud
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    environment:
      - NEXTCLOUD_HOST=${NEXTCLOUD_URL}
      - NVIDIA_VISIBLE_DEVICES=all
      - NVIDIA_DRIVER_CAPABILITIES=compute,video,utility
      - CACHE_DIR=/tmp/go-vod
    volumes:
      - ${NEXTCLOUD_DATA_PATH}:/data:ro
    tmpfs:
      - /tmp/go-vod:size=4G
    networks:
      - cloud 

  cache:
    image: redis:latest
    container_name: cloud-redis
    restart: unless-stopped
 #   ports:
 #     - 6379:6379
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes: 
      - ${REDIS_DATA_PATH}:/data
    networks:
      - cloud

  notify_push:
    container_name: cloud-notify
    image: icewind1991/notify_push:latest
    restart: unless-stopped
#    ports:
#      - 7867:7867
    environment:
      - PORT=7867
      - NEXTCLOUD_URL=http://cloud
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
    networks:
      - proxy
      - cloud
      - mariadb

  documentserver:
    image: onlyoffice/documentserver:latest
    container_name: cloud-office
    networks:
      - proxy
      - cloud
    volumes:
      - ${ONLYOFFICE_LOG_PATH}:/var/log/onlyoffice
      - ${ONLYOFFICE_DATA_PATH}:/var/www/onlyoffice/Data
      - ${ONLYOFFICE_FONTS_PATH}:/usr/share/fonts/truetype/custom
      - ${ONLYOFFICE_LIB_PATH}:/var/lib/onlyoffice
      - ${ONLYOFFICE_POSTGRES_PATH}:/var/lib/postgresql
      - ${ONLYOFFICE_RABBIT_PATH}:/var/lib/rabbitmq
      - ${ONLYOFFICE_REDIS_PATH}:/var/lib/redis
#    ports:
#      - 44301:443
#      - 8087:80
    environment:
      - JWT_ENABLED=true
      - JWT_SECRET: <REDACTED>}
   #   - SSL_CERTIFICATE_PATH=${CONTAINER_ONLYOFFICE_SSL_CERT}
   #   - SSL_KEY_PATH=${CONTAINER_ONLYOFFICE_SSL_KEY}
   #   - USE_UNAUTHORIZED_STORAGE=true
    restart: unless-stopped
```