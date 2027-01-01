# mariadb

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `mariadb` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **mariadb** | `mariadb-host` | `mariadb:10.11` | `mariadb` | `${MARIADB_DATA_DIR}`, `${LETSENCRYPT_PATH}`, `${TUNING_CNF_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  mariadb-net:
    image: mariadb:10.11
    container_name: mariadb-host
    restart: always
    labels:
      - com.centurylinklabs.watchtower.enable=false
    environment:
      MARIADB_ROOT_PASSWORD: <REDACTED>}
    volumes:
      - ${MARIADB_DATA_DIR}:/var/lib/mysql
      - ${LETSENCRYPT_PATH}:/etc/mysql/ssl:ro
      - ${TUNING_CNF_PATH}:/etc/mysql/conf.d/tuning.cnf:ro
    command:
      - --ssl=1
      - --ssl-cert=${CONTAINER_SSL_CERT}
      - --ssl-key=${CONTAINER_SSL_KEY}
      - --ssl-ca=${CONTAINER_SSL_CA}
      - --innodb-use-native-aio=OFF
      # - --require-secure-transport=ON
    # ports:
    #   - 3306:3306
    networks:
      - mariadb-net

networks:
  mariadb-net:
    external: true
```