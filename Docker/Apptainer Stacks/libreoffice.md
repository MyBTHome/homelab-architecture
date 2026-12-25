# libreoffice

> 🔄 **Last Synced:** 2026-12-25 03:16:26 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/libreoffice" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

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
      - proxy
    environment:
      - PUID=2082
      - PGID=2082
      - TZ=${TIME_ZONE}
    volumes:
      - ${CONFIG_DIR}:/config
#    ports:
#      - 3000:3000
#      - 3001:3001
    shm_size: "1gb"
    restart: unless-stopped

networks:
  proxy:
    external: true
```