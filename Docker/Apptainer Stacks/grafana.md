# grafana

> 🔄 **Last Synced:** 2026-12-24 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/grafana" target="_blank" rel="noopener noreferrer">GitHub</a> | **4** | `grafana`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **prometheus** | `grafana-prometheus` | `prom/prometheus:latest` | `grafana` | `${PROMETHEUS_CONFIG_PATH}` |
| **grafana** | `grafana` | `grafana/grafana-oss:latest` | `proxy, grafana` | `${GRAFANA_DATA_PATH}` |
| **homers** | `grafana-homers` | `mcth/homers:latest` | `grafana` | `${HOMERS_CONFIG_PATH}` |
| **pve-exporter** | `grafana-pve-exporter` | `prompve/prometheus-pve-exporter:latest` | `grafana` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: grafana-prometheus
#    ports:
#      - "9090:9090"
    volumes:
      - ${PROMETHEUS_CONFIG_PATH}:/etc/prometheus/prometheus.yml
    networks:
      - grafana
    restart: unless-stopped

  grafana:
    image: grafana/grafana-oss:latest
    container_name: grafana
    user: "0"
    environment:
      - GF_SERVER_ROOT_URL=${GF_SERVER_ROOT_URL}
      - GF_INSTALL_PLUGINS=victoriametrics-logs-datasource
    volumes:
      - ${GRAFANA_DATA_PATH}:/var/lib/grafana
    networks:
      - proxy
      - grafana
    restart: unless-stopped

  homers:
    image: mcth/homers:latest
    container_name: grafana-homers
#    ports:
#      - "8000:8000"
    environment:
      - HOMERS_CONFIG=${CONTAINER_HOMERS_CONFIG}
      - CRON_SCHEDULE=${HOMERS_CRON_SCHEDULE}
    volumes:
      - ${HOMERS_CONFIG_PATH}:${CONTAINER_HOMERS_CONFIG}
    networks:
      - grafana
    restart: unless-stopped
    
  pve-exporter:
    image: prompve/prometheus-pve-exporter:latest
    container_name: grafana-pve-exporter
    environment:
      - PVE_USER=${PVE_USER}
      - PVE_TOKEN_NAME=${PVE_TOKEN_NAME}
      - PVE_TOKEN_VALUE=${PVE_TOKEN_VALUE}
      - PVE_VERIFY_SSL=${PVE_VERIFY_SSL}
    networks:
      - grafana
    restart: unless-stopped


networks:
  proxy:
    external: true
  grafana:
    name: ${GRAFANA_NETWORK_NAME}
    driver: bridge
```