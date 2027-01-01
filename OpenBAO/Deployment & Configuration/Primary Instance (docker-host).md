# Primary Instance (docker-host)

## Overview
* **Service:** OpenBao (Primary Secrets Management)
* **Host:** `docker-host`
* **Base Directory:** `/dir/appdata/openbao`
* **Admin URL:** [OpenBAO Admin Portal](https://<service>.example.com)
* **Internal Docker URL:** `http://openbao:8200` (via the external `proxy-net` network)
* **Storage Backend:** Integrated Raft Storage (`/openbao/data`)
* **Auto-Unseal Backend:** Transit Seal via `homelab-vm` (`http://10.0.0.x:8200`)

---

## Directory Structure & Permissions
OpenBao runs inside the container under UID `100` and GID `1000`. Host directories must maintain this ownership so Raft storage and snapshots can write cleanly.

```text
/dir/appdata/openbao/
├── config/
│   └── openbao.hcl
└── data/
    └── raft/
```

To create or fix permissions on the host:
```bash
mkdir -p /dir/appdata/openbao/config /dir/appdata/openbao/data
chown -R 100:1000 /dir/appdata/openbao
```

---

## Server Configuration (`openbao.hcl`)
Located at `/dir/appdata/openbao/config/openbao.hcl`:

```hcl
ui = true
disable_mlock = true

storage "raft" {
  path    = "/openbao/data"
  node_id = "node1"
}

listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = 1
}

seal "transit" {
  address         = "http://10.0.0.x:8200"
  token: <REDACTED> (found in Vaultwarden OpenBao Unsealer (Semaphore LXC) Note)
  disable_renewal = "false"
  key_name        = "autounseal"
  mount_path      = "transit/"
  tls_skip_verify = "true"
}

api_addr     = "https://<service>.example.com"
cluster_addr = "http://127.0.0.1:8201"
```

### Configuration Notes
* **`storage "raft"`:** Required for OpenBao v2.7+ (which deprecated the legacy `file` backend). `cluster_addr` and `node_id` are mandatory even for single-node deployments.
* **`seal "transit"`:** Delegates master key unsealing to the companion OpenBao instance running natively on `homelab-vm` (`10.0.0.x:8200`). See **Transit Auto-Unseal & Recovery Runbook** for token renewal and reboot details.
* **`tls_disable = 1`:** Internal HTTP is used inside the Docker `proxy-net` network; TLS termination is handled externally by the reverse proxy.

---

## Docker Compose & Environment
* **Compose Definition:** Auto-synced via Ansible Semaphore [Sync Docs - Compose Stacks](https://<service>.example.com/project/1/views/1/templates/20/tasks) under the **Docker** [book openbao_secrets](https://<service>.example.com/books/docker/page/openbao-secrets) stack.
* **Environment Variables (`.env`):** Managed inside Arcane (`BAO_CONFIG_DIR` and `BAO_DATA_DIR`) and backed up nightly via Proxmox Backup Server (PBS).
* **Networking:** Attached to the external `proxy-net` network with no host ports exposed directly on `docker-host`.

---

## Reverse Proxy Configuration
* **Domain:** `<service>.example.com`
* **Hosted On:** [Proxy](https://<service>.example.com) NPMPlus
* **Forward Target:** `http://openbao:8200`
* **TLS:** Force SSL enabled (`<service>.example.com` certificate)
* **WAF / Buffering Options:**
  * **Disable CrowdSec AppSec:** Enabled (prevents false positives on JSON API secret payloads)
  * **Disable Request Buffering:** Enabled (ensures streaming UI/API responsiveness)