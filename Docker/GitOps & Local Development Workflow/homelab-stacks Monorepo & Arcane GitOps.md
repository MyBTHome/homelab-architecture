# homelab-stacks Monorepo & Arcane GitOps

# `homelab-stacks` Monorepo & Arcane GitOps

All Docker Compose definitions across the Homelab infrastructure are consolidated into a single private GitHub monorepo (**`<org>/<repo>`**) and orchestrated centrally via [Arcane](https://<service>.example.com).

---

## 1. Repository Architecture

Rather than maintaining separate repositories per Docker host, `homelab-stacks` uses top-level host directories mapped directly to each Arcane agent:

```text
homelab-stacks/
├── docker-host/                 # Agent ID: 0 (docker-host)
│   ├── authentik/
│   │   └── compose.yaml
│   ├── bookstack/
│   │   └── compose.yaml
│   ├── ollama/
│   │   └── compose.yaml
│   └── ...
├── BT-Mail/                   # Agent ID: <UUID> (homelab-vm)
│   └── mail_npm/
│       └── compose.yaml
└── TrueNAS/                   # Agent ID: <UUID> (truenas-vm)
    ├── books/
    │   └── compose.yaml
    ├── plex_brainz/
    │   └── compose.yaml
    └── ...
```

### Host-to-Agent Mapping

| Directory | Proxmox Host / VM | Role | Arcane Agent ID |
| :--- | :--- | :--- | :--- |
| **`docker-host/`** | `docker-host` (`<service>.example.com`) | Core applications, identity (Authentik), documentation (BookStack), & local AI (Ollama / Open WebUI) | `0` |
| **`BT-Mail/`** | `homelab-vm` (`<service>.example.com`) | Self-hosted mail server & dedicated ingress reverse proxy | `<UUID>` |
| **`TrueNAS/`** | `truenas-vm` (`<service>.example.com`) | Media automation, Plex ecosystem, storage utilities, & NAS reverse proxy | `<UUID>` |

---

## 2. Secrets Management & Repository Hygiene

To keep `homelab-stacks` safe from credential exposure and portfolio-ready:

* **Strict `.env` Exclusion:** Arcane Git Syncs track only `compose.yaml` / `docker-compose.yml` definitions (`Sync Files: Off`). Live `.env` files containing internal FQDNs, mount paths, and environment overrides remain excluded from Git and are backed up separately via **Proxmox Backup Server (PBS)**.
* **Dynamic OpenBao Injection:** Zero plaintext passwords, API keys, or tokens are committed to Git. All secrets are stored in **OpenBao** and injected dynamically at container deployment via Arcane's secret providers (`BAO_Global`, `BAO_Apptainer`, `BAO_TrueNAS`, `BAO_BTMail`).

---

## 3. Arcane Git Sync Configuration Standards

Every project across all three Arcane agents is registered in **Bidirectional** sync mode against the `main` branch of `<org>/<repo>`:

| Setting | Standard Value | Purpose |
| :--- | :--- | :--- |
| **Git Repository** | `homelab-stacks` | Single SSH deploy key credential (`user@example.com:<org>/<repo>`) |
| **Branch** | `main` | Single source of truth across all hosts |
| **Destination Folder** | `<HostFolder>/<project_name>` | Isolates stacks cleanly by host (`docker-host/`, `BT-Mail/`, `TrueNAS/`) |
| **Mode** | `Bidirectional` | Allows both UI edits in Arcane and local Git commits from VS Code |
| **Commit on Save** | `Enabled` | Immediately commits and pushes `compose.yaml` changes made in Arcane's UI |
| **Auto Sync** | `Disabled` | Eliminates GitHub API polling across ~30+ stacks in favor of event-driven GitHub webhooks |
| **Redeploy Policy** | `When running` | Automatically restarts active stacks when updated via Git without accidentally starting archived stacks |

---

## 4. Event-Driven Webhook Pipeline (Code-Server → GitHub → Cloudflare → Arcane)

Rather than relying on scheduled polling, commits pushed to `<org>/<repo>` (from `code-server` on `mail-server`/`truenas` or local workstations) trigger immediate deployments via a zero-trust webhook pipeline that keeps the Arcane management dashboard completely private:

1. [Webhook Dispatch](https://github.com) (GitHub):** On every `push` event from code-server to `main`, GitHub sends three simultaneous `POST` requests (one per Arcane agent) to `https://<service>.example.com/api/webhooks/trigger/<arc_wh_token>`.
2. [Edge Security Bypass](https://dash.cloudflare.com/<APP_ID>/example.com/security/security-rules/custom-rules/<APP_ID>) (Cloudflare WAF):** Custom Rule #1 (`Skip`) explicitly permits `POST` requests matching `<service>.example.com/api/webhooks/trigger/*` to bypass geo-blocking and Super Bot Fight Mode (`GitHub-Hookshot`) without disabling bot protection globally on `example.com`.
3. [Path-Restricted Tunneling](https://dash.cloudflare.com/<APP_ID>/tunnels/<UUID>/routes) (`cloudflared`):** The `<service>.example.com` public hostname routes only `/api/webhooks/trigger/` internally to `http://arcane:3552`, dropping all other paths with `http_status:404`.
[> *[Image placeholder: image-1798859735552.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798859735552.png)
4. [Selective Agent Sync](https://<service>.example.com/system/webhooks) (Arcane):** Each inbound webhook evaluates changes strictly for its assigned agent (`Only sync when managed files change · Skip disabled syncs`), ensuring only stacks with modified `compose.yaml` files are synced and redeployed.
[> *[Image placeholder: image-1798859792851.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798859792851.png)

### Active Inbound Webhooks

| Webhook Name | Target Agent | Token Prefix | Target Scope |
| :--- | :--- | :--- | :--- |
| **Deploy changed yaml(s) to docker-host projects** | `docker-host` (`0`) | `arc_wh_2618b725...` | All on agent · Managed files changed · Skip disabled |
| **Sync updated yaml(s) to mail-server projects** | `BT-Mail` (`c49c30c9...`) | `arc_wh_93adf2ce...` | All on agent · Managed files changed · Skip disabled |
| **Sync changed yaml(s) to TrueNAS projects** | `TrueNAS` (`8fb47008...`) | `arc_wh_2f48c139...` | All on agent · Managed files changed · Skip disabled |

> **Testing & Onboarding Notes:** Arcane's `/api/webhooks/trigger/*` endpoint accepts `POST` requests only (`curl -X POST "https://<service>.example.com/api/webhooks/trigger/arc_wh_<token>"` returns `202 Accepted`; `GET` requests return `API endpoint not found`). Adding a future Arcane agent only requires creating a new inbound webhook in Arcane and registering its URL in Github `<org>/<repo>` Settings —no Cloudflare Tunnel or WAF modifications are needed.