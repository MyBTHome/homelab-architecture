# immich

> 🔄 **Last Synced:** 2026-12-21 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/immich" target="_blank" rel="noopener noreferrer">GitHub</a> | **4** | `immich`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **immich-server** | `immich_server` | `ghcr.io/immich-app/immich-server:v3` | `immich, proxy` | `${UPLOAD_LOCATION}`, `${BK_CAMERA_DIR}`, `${BK_VIDS_DIR}`, `${CK_CAMERA_DIR}`, `${CK_VIDS_DIR}`, `${MSK_CAMERA_DIR}`, `${MMK_CAMERA_DIR}`, `${MMK_VIDS_DIR}`, `/etc/localtime` |
| **database** | `immich_postgres` | `ghcr.io/immich-app/postgres:16-vectorchord1.1.1-pgvector0.8.5` | `immich` | `${DB_DATA_LOCATION}` |
| **immich-machine-learning** | `immich_machine_learning` | `ghcr.io/immich-app/immich-machine-learning:v3-cuda` | `immich` | `${MACHINE_CACHE_DIR}` |
| **redis** | `immich_redis` | `docker.io/valkey/valkey:9` | `immich` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
name: immich

services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:v3
    environment:
      DB_HOSTNAME: database
      DB_USERNAME: ${DB_USERNAME}
      DB_PASSWORD: <REDACTED>}
      DB_DATABASE_NAME: ${DB_DATABASE_NAME}
      REDIS_HOSTNAME: redis
      NVIDIA_VISIBLE_DEVICES: all
      NVIDIA_DRIVER_CAPABILITIES: compute,video,utility
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu, compute, video]
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - ${BK_CAMERA_DIR}:/mnt/nextcloud/BK/Camera:ro
      - ${BK_VIDS_DIR}:/mnt/nextcloud/BK/Vids:ro
      - ${CK_CAMERA_DIR}:/mnt/nextcloud/CK/Camera:ro
      - ${CK_VIDS_DIR}:/mnt/nextcloud/CK/Vids:ro
      - ${MSK_CAMERA_DIR}:/mnt/nextcloud/MSK/Camera:ro
      - ${MMK_CAMERA_DIR}:/mnt/nextcloud/MMK/Camera:ro
      - ${MMK_VIDS_DIR}:/mnt/nextcloud/MMK/Vids:ro
      - /etc/localtime:/etc/localtime:ro
#    ports:
#      - 2283:2283
    networks:
      - immich
      - proxy
    depends_on:
      - redis
      - database
    restart: unless-stopped
    healthcheck:
      disable: false

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:16-vectorchord1.1.1-pgvector0.8.5
    environment:
      POSTGRES_PASSWORD: <REDACTED>}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    networks:
      - immich
    shm_size: 128mb
    restart: always

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:v3-cuda
    environment:
      NVIDIA_VISIBLE_DEVICES: all
      NVIDIA_DRIVER_CAPABILITIES: compute,utility
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    volumes:
      - ${MACHINE_CACHE_DIR}:/cache
    networks:
      - immich
    restart: always
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9
    healthcheck:
      test: redis-cli ping || exit 1
    networks:
      - immich
    restart: always

networks:
  proxy:
    external: true
  immich:
    name: immich
    driver: bridge
```