# mariadb

> 🔄 **Last Synced:** 2026-12-25 03:16:26 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/mariadb" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `mariadb` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **mariadb** | `db-maria` | `mariadb:10.11` | `mariadb` | `mariadb_data`, `${LETSENCRYPT_PATH}`, `${TUNING_CNF_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  mariadb:
    image: mariadb:10.11
    container_name: db-maria
    restart: always
    labels:
      - com.centurylinklabs.watchtower.enable=false
    environment:
      MARIADB_ROOT_PASSWORD_FILE: /run/secrets/mariadb_root_password
    secrets:
      - mariadb_root_password
    volumes:
      - mariadb_data:/var/lib/mysql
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
      - mariadb

secrets:
  mariadb_root_password: <REDACTED> ${MARIADB_SECRET_FILE}

volumes:
  mariadb_data:
    name: ${MARIADB_VOLUME_NAME}

networks:
  mariadb:
    external: true
```