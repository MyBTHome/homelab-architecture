# books

> 🔄 **Last Synced:** 2026-12-22 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `119-truenas` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/TrueNAS-Media/tree/main/books" target="_blank" rel="noopener noreferrer">GitHub</a> | **4** | `plex_net`, `npm` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **shelfmark** | `book-shelfmark` | `ghcr.io/calibrain/shelfmark:latest` | `plex_net, npm` | `${SHELFMARK_CONFIG_PATH}`, `${UNIFIED_DATA_PATH}`, `${UNIFIED_DATA_PATH}/Books`, `${NVME_DOWNLOADS_PATH}` |
| **cwa** | `book-cwa` | `ghcr.io/new-usemame/calibre-web-nextgen:latest` | `plex_net, npm` | `${CWA_CONFIG_PATH}`, `${UNIFIED_DATA_PATH}/Books`, `${UNIFIED_DATA_PATH}/downloads/Books` |
| **audiobookshelf** | `book-audiobookshelf` | `ghcr.io/advplyr/audiobookshelf:latest` | `plex_net, npm` | `${AUDIOBOOKSHELF_CONFIG_PATH}`, `${AUDIOBOOKSHELF_METADATA_PATH}`, `${UNIFIED_DATA_PATH}`, `${UNIFIED_DATA_PATH}/Books` |
| **bookbridge** | `bookbridge` | `ghcr.io/cporcellijr/bookbridge:latest` | `plex_net, npm` | `${BOOKBRIDGE_CONFIG_PATH}`, `${UNIFIED_DATA_PATH}/Books` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  plex_net:
    external: true
  npm:
    external: true

services:    
  # THE REQUESTER (The "Overseerr" for Books)
  shelfmark:
    image: ghcr.io/calibrain/shelfmark:latest
    container_name: book-shelfmark
    networks:
      - plex_net
      - npm
    environment:
      - PUID=${APP_USER_ID}
      - PGID=${APP_GROUP_ID}
      - TZ=${MY_TZ}
      - HIDE_LOCAL_AUTH=true    # Hide the local login form
      - OIDC_AUTO_REDIRECT=true  # Skip login page, redirect straight to OIDC
    volumes:
      - ${SHELFMARK_CONFIG_PATH}:/config
      # UNIFIED STORAGE ROOT: Exposes the whole dataset as one drive path
      - ${UNIFIED_DATA_PATH}:/data
      - ${UNIFIED_DATA_PATH}/Books:/calibre-library:ro
      - ${NVME_DOWNLOADS_PATH}:/downloads
#    ports:
#      - "${SHELFMARK_PORT}"
    restart: unless-stopped

  # THE BRAINS & READER (The "Plex")
  cwa:
    image: ghcr.io/new-usemame/calibre-web-nextgen:latest
    container_name: book-cwa
    networks:
      - plex_net
      - npm
    environment:
      - PUID=${APP_USER_ID}
      - PGID=${APP_GROUP_ID}
      - TZ=${MY_TZ}
      - CWA_WATCH_MODE=${CWA_WATCH_MODE_SETTING}
    volumes:
      - ${CWA_CONFIG_PATH}:/config
      - ${UNIFIED_DATA_PATH}/Books:/calibre-library
      - ${UNIFIED_DATA_PATH}/downloads/Books:/cwa-book-ingest
    restart: unless-stopped
    
  audiobookshelf:
    image: ghcr.io/advplyr/audiobookshelf:latest
    container_name: book-audiobookshelf
    networks:
      - plex_net
      - npm
    environment:
      - PUID=${APP_USER_ID}
      - PGID=${APP_GROUP_ID}
      - TZ=${MY_TZ}
    volumes:
      - ${AUDIOBOOKSHELF_CONFIG_PATH}:/config
      - ${AUDIOBOOKSHELF_METADATA_PATH}:/metadata
      - ${UNIFIED_DATA_PATH}:/data
      - ${UNIFIED_DATA_PATH}/Books:/calibre-books-readonly:ro
    restart: unless-stopped

  # THE SYNC BRIDGE (Audiobookshelf <-> Calibre-Web Automated)
  bookbridge:
    image: ghcr.io/cporcellijr/bookbridge:latest
    container_name: bookbridge
    networks:
      - plex_net
      - npm
    environment:
      - TZ=${MY_TZ}
      - CALIBRE_LIBRARY_PATH=/books
    volumes:
      - ${BOOKBRIDGE_CONFIG_PATH}:/data
      - ${UNIFIED_DATA_PATH}/Books:/books
   # ports:
   #   - "${BOOKBRIDGE_PORT}"  # Exposes the UI. Feel free to comment this out if proxying via NPM.
    restart: unless-stopped
```