# grafana

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **6** | `grafana`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **prometheus** | `grafana-prometheus` | `prom/prometheus:latest` | `grafana` | `${PROMETHEUS_CONFIG_PATH}`, `${PROMETHEUS_DATA_PATH}` |
| **grafana** | `grafana` | `grafana/grafana-oss:latest` | `proxy, grafana` | `${GRAFANA_DATA_PATH}` |
| **homers** | `grafana-homers` | `mcth/homers:latest` | `grafana` | `${HOMERS_CONFIG_PATH}` |
| **pve-exporter** | `grafana-pve-exporter` | `prompve/prometheus-pve-exporter:latest` | `grafana` | — |
| **victorialogs** | `grafana-victorialogs` | `victoriametrics/victoria-logs:latest` | `grafana` | `${VLOGS_DATA_PATH}` |
| **vector** | `grafana-vector` | `timberio/vector:latest-alpine` | `grafana` | `${VECTOR_CONFIG_PATH}`, `/var/run/docker.sock` |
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
      - ${PROMETHEUS_DATA_PATH}:/prometheus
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
      - proxy-net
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
      - PVE_TOKEN_NAME=${GRAFANA_PVE_TOKEN_NAME}
      - PVE_TOKEN_VALUE=${GRAFANA_PVE_TOKEN_VALUE}
      - PVE_VERIFY_SSL=${PVE_VERIFY_SSL}
    networks:
      - grafana
    restart: unless-stopped
    
  victorialogs:
    image: victoriametrics/victoria-logs:latest
    container_name: grafana-victorialogs
    command:
      - "-storageDataPath=/vlogs"
      - "-retentionPeriod=14d"
    volumes:
      - ${VLOGS_DATA_PATH}:/vlogs
    networks:
      - grafana
    restart: unless-stopped

  vector:
    image: timberio/vector:latest-alpine
    container_name: grafana-vector
    ports:
      - "5140:5140/udp"
    volumes:
      - ${VECTOR_CONFIG_PATH}:/etc/vector/vector.yaml:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - grafana
    restart: unless-stopped


networks:
  proxy-net:
    external: true
  grafana:
    name: ${GRAFANA_NETWORK_NAME}
    driver: bridge
```