# pia-wireguard

> 🔄 **Last Synced:** 2026-12-23 03:16:23 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `119-truenas` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/TrueNAS-Media/tree/main/pia-wireguard" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `default` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **vpn** | `vpn` | `j0ner/pia-wireguard` | `default` | `${VPN_CONFIG_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  vpn:
    image: j0ner/pia-wireguard
    container_name: vpn
    restart: unless-stopped
    environment:
      - PIA_USER=${PIA_USERNAME}
      - PIA_PASS: <REDACTED>}
      - PIA_REGION_ID=ca_toronto
      - VPN_IP_CHECK_DELAY=5
      - PORT_FORWARDING=true
      - VPN_LAN_NETWORKS=${LOCAL_NETWORK}
      - CONNECTION_FILE=false
      - PERSIST_PORT=true
      - BYPASS_PORTS=${VPN_BYPASS_PORTS}
    volumes:
      - ${VPN_CONFIG_PATH}:/config
    cap_add:
      - NET_ADMIN
    ports:
      - "${VPN_PORT_EXPOSURE}"
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
      - net.ipv6.conf.default.disable_ipv6=1
      - net.ipv6.conf.all.disable_ipv6=1
      - net.ipv6.conf.lo.disable_ipv6=1
    dns:
      - 1.1.1.1
```