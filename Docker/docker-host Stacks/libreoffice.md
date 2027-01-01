# libreoffice

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **libreoffice** | `libreoffice` | `linuxserver/libreoffice:latest` | `proxy` | `${CONFIG_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  libreoffice:
    image: linuxserver/libreoffice:latest
    container_name: libreoffice
    networks:
      - proxy-net
    environment:
      - PUID=homelab-vm=homelab-vm=${TIME_ZONE}
    volumes:
      - ${CONFIG_DIR}:/config
#    ports:
#      - 3000:3000
#      - 3001:3001
    shm_size: "1gb"
    restart: unless-stopped

networks:
  proxy-net:
    external: true
```