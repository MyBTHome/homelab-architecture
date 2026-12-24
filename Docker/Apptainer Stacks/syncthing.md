# syncthing

> 🔄 **Last Synced:** 2026-12-24 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/syncthing" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `default` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **syncthing** | `servsync` | `linuxserver/syncthing:latest` | `default` | `${SYNCTHING_CONFIG_PATH}`, `${MNT_NEXTCLOUD}`, `${MNT_BENOTES}`, `${MNT_VAULTWARDEN}`, `${MNT_MEALIE}`, `${MNT_SIGNAL}`, `${MNT_NUCSYNC}`, `${MNT_SERVSYNC}`, `${MNT_JITSI}`, `${MNT_SERVTAINER}`, `${MNT_NUCTAINER}`, `${MNT_MATTERMOST}`, `${MNT_TESTCLOUD}`, `${MNT_SERVMIN}`, `${MNT_NUCMIN}`, `${MNT_NUCCATI}`, `${MNT_SERVCATI}`, `${MNT_MAILCOW}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  syncthing:
    image: linuxserver/syncthing:latest
    container_name: servsync
    hostname: ${SYNCTHING_HOSTNAME}
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TIME_ZONE}
    volumes:
      - ${SYNCTHING_CONFIG_PATH}:/config
      - ${MNT_NEXTCLOUD}:/Nextcloud
      - ${MNT_BENOTES}:/Benotes
      - ${MNT_VAULTWARDEN}:/Vault
      - ${MNT_MEALIE}:/Mealie
      - ${MNT_SIGNAL}:/Signal
      - ${MNT_NUCSYNC}:/NucSync
      - ${MNT_SERVSYNC}:/ServSync
      - ${MNT_JITSI}:/NucJits
      - ${MNT_SERVTAINER}:/Serv-Portainer
      - ${MNT_NUCTAINER}:/Nuc-Portainer
      - ${MNT_MATTERMOST}:/Matter
      - ${MNT_TESTCLOUD}:/TestCloud
      - ${MNT_SERVMIN}:/Servmin
      - ${MNT_NUCMIN}:/Nucmin
      - ${MNT_NUCCATI}:/Nuccati
      - ${MNT_SERVCATI}:/Servcati
      - ${MNT_MAILCOW}:/Mailcow
    network_mode: host
    ports:
      - "${SYNCTHING_PORT_GUI}"
      - "${SYNCTHING_PORT_SYNC_TCP}"
      - "${SYNCTHING_PORT_SYNC_UDP}"
      - "${SYNCTHING_PORT_DISCOVERY}"
    restart: unless-stopped
```