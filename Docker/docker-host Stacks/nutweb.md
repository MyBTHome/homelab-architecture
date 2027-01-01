# nutweb

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **nutweb** | `nutweb` | `ghcr.io/superioone/nut_webgui:latest` | `proxy` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  nutweb:
    image: ghcr.io/superioone/nut_webgui:latest
    container_name: nutweb
    restart: always
#    ports:
#      - 9005:9000
    environment:
      LISTEN: "0.0.0.0"
      LOG_LEVEL: "debug"
    configs:
      - source: nutweb_config
        target: /etc/nut_webgui/config.toml
    networks:
      - proxy-net

configs:
  nutweb_config:
    content: |
      version = "1"
      default_theme = "tokyo-night"

      [upsd.pve-node-01]
      username = "${UPSD_USER}"
      password: <REDACTED>}"
      address = "${UPSD_ADDR}"
      port = ${UPSD_PORT}
      poll_freq = 60
      poll_interval = 5

networks:
  proxy-net:
    external: true
```