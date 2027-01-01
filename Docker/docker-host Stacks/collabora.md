# collabora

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
| **collabora** | `collabora` | `collabora/code:latest` | `proxy` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  collabora:
    image: collabora/code:latest
    container_name: collabora
    networks:
      - proxy-net
    cap_add:
      - MKNOD
      - SYS_CHROOT
      - FOWNER
    environment:
      - domain=${COLLABORA_DOMAIN}
      - username=${COLLABORA_USERNAME}
      - password: <REDACTED>}
      - extra_params=--o:ssl.enable=true
    restart: unless-stopped

networks:
  proxy-net:
    external: true
```