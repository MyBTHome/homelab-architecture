# plex_downloaders

> 🔄 **Last Synced:** 2026-12-22 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `119-truenas` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/TrueNAS-Media/tree/main/plex_downloaders" target="_blank" rel="noopener noreferrer">GitHub</a> | **9** | `plex_net`, `npm` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **vpn** | `gluetun` | `qmcgaw/gluetun:v3` | `plex_net, npm` | `${GLUETUN_CONFIG_DIR}` |
| **vpn_slskd** | `gluetun_slskd` | `qmcgaw/gluetun:v3` | `plex_net, npm` | `${GLUETUN_CONFIG_DIR}_slskd` |
| **slskd** | `slskd` | `slskd/slskd:latest` | `default` | `${SLSKD_CONFIG_PATH}`, `${HGST_PLEX_MEDIA_PATH}`, `${NVME_DOWNLOADS_PATH}`, `${SLSKD_CONFIG_PATH}/slskd.yml` |
| **qbittorrent** | `qbittorrent` | `lscr.io/linuxserver/qbittorrent:5.2.4` | `default` | `${QBIT_CONFIG_PATH}`, `${UNIFIED_DATA_PATH}`, `${ORBIT_BOOK_DIR}` |
| **qbittorrent-port-forward** | `qbt_port_sync` | `kirari04/qbittorrent-port-forward-gluetun-server:latest` | `default` | — |
| **mousehole** | `mousehole` | `tmmrtn/mousehole:latest` | `default` | `${MOUSEHOLE_HOST_DIR}` |
| **sabnzbd** | `sabnzbd` | `lscr.io/linuxserver/sabnzbd:latest` | `plex_net, npm` | `${SABNZBD_CONFIG_PATH}`, `${UNIFIED_DATA_PATH}`, `${ORBIT_BOOK_DIR}`, `${NVME_DOWNLOADS_PATH}`, `${SABNZBD_CUSTOM_INIT_PATH}` |
| **prowlarr** | `prowlarr` | `lscr.io/linuxserver/prowlarr:latest` | `plex_net, npm` | `${PROWLARR_CONFIG_PATH}` |
| **flaresolverr** | `flaresolverr` | `ghcr.io/flaresolverr/flaresolverr:latest` | `plex_net` | `${FLARESOLVERR_CONFIG_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  plex_net:
    external: true
  npm:
    external: true

services:
  vpn:
    image: qmcgaw/gluetun:v3
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - "${HOST_TUN_DEVICE}:/dev/net/tun"
    sysctls:
      - net.ipv6.conf.all.disable_ipv6=1
#    ports:
#      - "5010:5010"   # mousehole
#      - "10095:10095" # qbittorrent WebUI
    networks:
      - plex_net
      - npm
    volumes:
      - "${GLUETUN_CONFIG_DIR}:/gluetun"
    environment:
    - VPN_SERVICE_PROVIDER=private internet access
    - VPN_TYPE=openvpn
    - OPENVPN_PROTOCOL=udp
    - OPENVPN_USER=${PIA_USERNAME}
    - OPENVPN_PASSWORD: <REDACTED>}
    - SERVER_REGIONS=${PIA_LOCATION} # use ${PIA_SLSKD_LOCATION} on vpn_slskd
    - VPN_PORT_FORWARDING=on
    - PORT_FORWARD_ONLY=true
    - UPDATER_PERIOD=24h
    - HTTP_CONTROL_SERVER_ADDRESS=0.0.0.0:8000 # use 8001 on vpn_slskd
    - HTTPPROXY=on # keep on vpn, omit on vpn_slskd
    healthcheck:
      test: ["CMD", "/gluetun-entrypoint", "healthcheck"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 60s
    restart: unless-stopped

  vpn_slskd:
    image: qmcgaw/gluetun:v3
    container_name: gluetun_slskd
    cap_add:
      - NET_ADMIN
    devices:
      - "${HOST_TUN_DEVICE}:/dev/net/tun"
    sysctls:
      - net.ipv6.conf.all.disable_ipv6=1
#    ports:
#      - "8001:8001"
#      - "5030:5030"   # slskd WebUI
    networks:
      - plex_net
      - npm
    volumes:
      - "${GLUETUN_CONFIG_DIR}_slskd:/gluetun"
    environment:
    - VPN_SERVICE_PROVIDER=private internet access
    - VPN_TYPE=openvpn
    - OPENVPN_PROTOCOL=udp
    - OPENVPN_USER=${PIA_USERNAME}
    - OPENVPN_PASSWORD: <REDACTED>}
    - SERVER_REGIONS=${PIA_SLSKD_LOCATION}
    - VPN_PORT_FORWARDING=on
    - PORT_FORWARD_ONLY=true
    - UPDATER_PERIOD=24h
    - HTTP_CONTROL_SERVER_ADDRESS=0.0.0.0:8001 
    healthcheck:
      test: ["CMD", "/gluetun-entrypoint", "healthcheck"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 60s
    restart: unless-stopped

  slskd:
    image: slskd/slskd:latest
    container_name: slskd
    user: "${MY_PUID}:${SLSKD_PGID}"
    network_mode: "service:vpn_slskd"
    depends_on:
      vpn_slskd:
        condition: service_healthy
    environment:
      - TZ=${MY_TZ}
      - SLSKD_NO_AUTH=true
      - SLSKD_REMOTE_CONFIGURATION=true
      - SLSKD_VPN=true
      - SLSKD_VPN_PORT_FORWARDING=true
      - SLSKD_VPN_GLUETUN_URL=http://127.0.0.1:8001
      - SLSKD_VPN_GLUETUN_API_KEY: <REDACTED>}
    volumes:
      - "${SLSKD_CONFIG_PATH}:/app"
      - "${HGST_PLEX_MEDIA_PATH}:/data"
      - "${NVME_DOWNLOADS_PATH}:/downloads"
      - "${SLSKD_CONFIG_PATH}/slskd.yml:/app/slskd.yml"
    restart: unless-stopped

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:5.2.4
    container_name: qbittorrent
    network_mode: "service:vpn"
    depends_on:
      vpn:
        condition: service_healthy
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
      - QBT_API_KEY: <REDACTED>}
      - WEBUI_PORT=10095
    volumes:
      - "${QBIT_CONFIG_PATH}:/config"
      - "${UNIFIED_DATA_PATH}:/data"
      - "${ORBIT_BOOK_DIR}:/media"
    restart: unless-stopped

  qbittorrent-port-forward:
    image: kirari04/qbittorrent-port-forward-gluetun-server:latest
    container_name: qbt_port_sync
    network_mode: "service:vpn"
    depends_on:
      vpn:
        condition: service_healthy
      qbittorrent:
        condition: service_started
    environment:
      - QBT_API_KEY: <REDACTED>}
      - QBT_ADDR=http://127.0.0.1:10095
      - GTN_ADDR=http://${GLUETUN_AUTH_USERNAME}:${GLUETUN_AUTH_PASSWORD}@127.0.0.1:8000
      - LOOP_TIMEOUT=300
    restart: unless-stopped

  mousehole:
    image: tmmrtn/mousehole:latest
    container_name: mousehole
    network_mode: "service:vpn"
    depends_on:
      vpn:
        condition: service_healthy
    environment:
      - TZ=${MY_TZ}
#      - MOUSEHOLE_AUTH_PASSWORD: <REDACTED>}
      - MOUSEHOLE_INSECURE_ALLOW_NO_AUTH=true
      - MOUSEHOLE_ALLOWED_HOSTS=${MOUSEHOLE_ALLOWED_HOSTS}
      - MOUSEHOLE_ALLOWED_ORIGINS=${MOUSEHOLE_ALLOWED_ORIGINS}
    volumes:
      - "${MOUSEHOLE_HOST_DIR}:/var/lib/mousehole"
    restart: unless-stopped

  sabnzbd:
    image: lscr.io/linuxserver/sabnzbd:latest
    container_name: sabnzbd
    networks:
      - plex_net
      - npm
    group_add:
      - "${SABNZBD_GROUP_ADD_GID}"
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
      - DOCKER_MODS=linuxserver/mods:universal-docker
    volumes:
      - "${SABNZBD_CONFIG_PATH}:/config"
      - "${UNIFIED_DATA_PATH}:/data"
      - "${ORBIT_BOOK_DIR}:/media"
      - "${NVME_DOWNLOADS_PATH}:/downloads"
      - "${SABNZBD_CUSTOM_INIT_PATH}:/custom-cont-init.d:ro"
    restart: unless-stopped

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    networks:
      - plex_net
      - npm
    environment:
      - PUID=${MY_PUID}
      - PGID=${MY_PGID}
      - TZ=${MY_TZ}
      - PROWLARR__AUTH__METHOD=External
      - PROWLARR__SERVER__ALLOWEDHOSTS=prowlarr,prowlarr.${MY_DOMAIN}
    volumes:
      - "${PROWLARR_CONFIG_PATH}:/config"
    restart: unless-stopped

  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    networks:
      - plex_net
    environment:
      - LOG_LEVEL=${LOG_LEVEL:-info}
      - TZ=${MY_TZ}
    volumes:
      - "${FLARESOLVERR_CONFIG_PATH}:/config"
    restart: unless-stopped
```