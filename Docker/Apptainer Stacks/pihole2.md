# pihole2

> 🔄 **Last Synced:** 2026-12-22 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/pihole2" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `default` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **pihole** | `pihole` | `pihole/pihole:latest` | `default` | `${PIHOLE_ETC_PATH}`, `${PIHOLE_DNSMASQ_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
# More info at https://github.com/pi-hole/docker-pi-hole/ and https://docs.pi-hole.net/
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    network_mode: host
    hostname: ${PIHOLE_HOSTNAME}
    # For DHCP it is recommended to remove these ports and instead add: network_mode: "host"
    ports:
      - "${DNS_PORT_TCP}"
      - "${DNS_PORT_UDP}"
    #  - "67:67/udp" # Only required if you are using Pi-hole as your DHCP server
      - "${HTTP_PORT_MAPPING}"
      - "${HTTPS_PORT_MAPPING}"
    environment:
      TZ: '${TIME_ZONE}'
    #  WEBPASSWORD: <REDACTED>}'
      FTLCONF_MAXLOAD: "${PIHOLE_MAX_LOAD}"
      FTLCONF_LOCAL_IPV4: "${PIHOLE_LOCAL_IPV4}"
      DNSMASQ_LISTENING: "${PIHOLE_DNS_LISTENING_MODE}"
    # Volumes store your data between container upgrades
    volumes:
      - '${PIHOLE_ETC_PATH}:/etc/pihole'
      - '${PIHOLE_DNSMASQ_PATH}:/etc/dnsmasq.d'
    #dns:
    #  - '1.1.1.1'
    #  - '1.0.0.1'
    #   https://github.com/pi-hole/docker-pi-hole#note-on-capabilities
    #cap_add:
    #  - NET_ADMIN # Required if you are using Pi-hole as your DHCP server, else not needed
    restart: unless-stopped
```