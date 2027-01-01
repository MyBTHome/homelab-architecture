# Companion Transit Unsealer (homelab-vm)

## Overview
* **Service:** OpenBao (Dedicated Transit Auto-Unseal Companion)
* **Host:** `homelab-vm` LXC (on `pve-node-01`, `10.0.0.x`)
* **OS & Runtime:** Ubuntu 24.04 LTS — Native `systemd` service (`openbao.service`)
* **Listen Address:** `http://10.0.0.x:8200` (Internal LAN only; Web UI disabled)
* **Storage Backend:** Integrated Raft Storage (`/var/lib/openbao/data`)
* **Seal Type:** `static` (`file:///etc/openbao/unseal.key`, `Recovery Seal Type: shamir`)
* **Purpose:** Holds **no KV secrets**; runs only the `transit` secrets engine (`transit/keys/autounseal`) so primary OpenBao (`docker-host`) can unseal itself automatically on restart or reboot—even after a full power outage.

---

## Installation (Official OpenBao APT Repository)
Installed via `pkgs.openbao.org` so updates are managed through standard `apt upgrade` cycles (scheduled on **Wednesdays**, staggered separately from `docker-host`'s **Monday** patch window):

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://openbao.org \
  | sudo tee /etc/apt/keyrings/openbao.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/openbao.asc

cat <<'EOF' | sudo tee /etc/apt/sources.list.d/openbao.sources
Types: deb
URIs: https://openbao.org
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/openbao.asc
EOF

sudo apt-get update && sudo apt-get install -y openbao
```

---

## Server Configuration (`/etc/openbao/openbao.hcl`)
Located at `/etc/openbao/openbao.hcl` on `homelab-vm` (backed up to `/etc/openbao/openbao.hcl.bak`), using a 32-byte static unseal key (`/etc/openbao/unseal.key`, `0600`, owned by `openbao:openbao`) backed up in base64 inside Vaultwarden:

```hcl
ui = false
disable_mlock = true

storage "raft" {
  path    = "/var/lib/openbao/data"
  node_id = "unsealer"
}

listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = 1
}

seal "static" {
  current_key_id = "20261227-1"
  current_key    = "file:///etc/openbao/unseal.key"
}

api_addr     = "http://10.0.0.x:8200"
cluster_addr = "http://127.0.0.1:8201"
```

### Data Directory & Service Management
```bash
sudo mkdir -p /var/lib/openbao/data
sudo chown -R openbao:openbao /var/lib/openbao
sudo systemctl enable --now openbao
```

---

## Transit Engine, Policy & Token Setup
Initialized with `1` key share / `1` threshold (`bao operator init -key-shares=1 -key-threshold=1`), then migrated to `seal "static"` via `bao operator unseal -migrate`. All credentials are saved in Vaultwarden under **`OpenBao Unsealer (Semaphore LXC)`**.

### 1. Transit Secrets Engine & Encryption Key
```bash
export BAO_ADDR="http://127.0.0.1:8200"
bao secrets enable transit
bao write -f transit/keys/autounseal
```

### 2. Least-Privilege `autounseal` HCL Policy
Grants `docker-host` permission **only** to encrypt and decrypt using `transit/keys/autounseal`:
```hcl
path "transit/encrypt/autounseal" {
   capabilities = [ "update" ]
}
path "transit/decrypt/autounseal" {
   capabilities = [ "update" ]
}
```

### 3. Renewable Periodic Token Generation
Primary OpenBao uses an orphan periodic token (`768h` / 32-day renewal window) so it self-renews indefinitely while running:
```bash
bao token create -policy="autounseal" -period="768h" -orphan -field=token
```

---

## Maintenance & Troubleshooting
* **Check Service Status:** `sudo systemctl status openbao`
* **Check Seal Status:** `BAO_ADDR=http://127.0.0.1:8200 bao status` *(Look for `Seal Type: static` and `Sealed: false`.)*
* **Recreating `/etc/openbao/unseal.key` from Vaultwarden Backup:**
  ```bash
  echo "<STATIC_UNSEAL_KEY_BASE64>" | base64 -d | sudo tee /etc/openbao/unseal.key > /dev/null
  sudo chown openbao:openbao /etc/openbao/unseal.key
  sudo chmod 0600 /etc/openbao/unseal.key
  ```