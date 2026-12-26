# Restore Procedures (Full Stack)

# Restore Procedures (Full Stack)

Use this CLI procedure to recover from a corrupted Nextcloud instance, failed major upgrade, database corruption, or complete loss of `/mnt/nxtcld/`.

> **Warning:** Restoring `clouddb_YYYYMMDD.sql.gz` rolls the entire Nextcloud database back to the 2:00 AM backup point. Any shares, tags, calendar/contact updates, or file uploads created after that snapshot will be overwritten.

---

## Reference Links
* [pbs-primary Backup Server](https://pbs-primary.example.com)
* [Ansible Book → Chapt. 5-Pg.3](https://bookstack.example.com/books/ansible/page/page-3-nextcloud-proxmox-backup-server-pbs-pipeline) Nextcloud & Proxmox Backup Server (PBS) Pipeline

---

## Step 1: Stop the Nextcloud Container
SSH into `apptainer.example.com` and stop Nextcloud to prevent active writes during recovery:
* [Connecting to hosts](https://bookstack.example.com/books/remote-access/page/page-3-connecting-to-hosts-using-shared-credentials)

```bash
docker stop cloud
```

## Step 2: Set PBS Environment Variables & List Snapshots (CLI on `apptainer`)
1. Retrieve `pbs_password` from the [`Ansible PBS Credentials`](https://ansible.example.com/project/1/environment) variable group in Semaphore
2. In your **SSH / Termix terminal (CLI) on `apptainer`** (as `root` or `sudo -i`), run the following commands to authenticate with PBS and list available snapshots:

```bash
export PBS_REPOSITORY='pbs-primary@pbs!user@example.com:Seagate'
export PBS_PASSWORD: <REDACTED>

proxmox-backup-client snapshot list --backup-type host --backup-id apptainer
```

## Step 3: Restore `cloud_data.pxar` Back to `/mnt/nxtcld/`
```bash
proxmox-backup-client restore host/apptainer/<YYYY-MM-DDTHH:MM:SSZ> cloud_data.pxar /mnt/nxtcld/
```

## Step 4: Restore the MariaDB Database (`clouddb`)
In your **SSH / Termix terminal (CLI) on `apptainer`**, pull the MariaDB root password from the running `db-maria` container, recreate a clean `clouddb`, and stream the compressed SQL dump directly into MariaDB:

```bash
# 1. Grab the MariaDB root password from the running container
DB_PASS: <REDACTED> exec db-maria printenv MARIADB_ROOT_PASSWORD)

# 2. Recreate clean database
docker exec -i db-maria mariadb -u root -p"$DB_PASS" -e "DROP DATABASE IF EXISTS clouddb; CREATE DATABASE clouddb CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"

# 3. Decompress and import the SQL dump directly via stdin
gunzip -c /mnt/nxtcld/database_backups/clouddb_YYYYMMDD.sql.gz | docker exec -i db-maria mariadb -u root -p"$DB_PASS" clouddb
```

## Step 5: Start Nextcloud & Verify Health
In your **SSH / Termix terminal (CLI) on `apptainer`**, start the container back up and verify its status:

```bash
docker start cloud
docker logs -f cloud
```

Once startup completes (`Ctrl+C` to exit the logs), verify Nextcloud status and ensure maintenance mode is turned off:

```bash
docker exec -u abc cloud php /app/www/public/occ status
docker exec -u abc cloud php /app/www/public/occ maintenance:mode --off
```