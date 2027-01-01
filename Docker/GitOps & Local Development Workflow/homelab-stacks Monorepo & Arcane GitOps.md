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
| **Auto Sync** | `Disabled` | Prevents excessive GitHub API polling across ~30+ stacks; relies on webhooks or manual sync |
| **Redeploy Policy** | `When running` | Automatically restarts active stacks when updated via Git without accidentally starting archived stacks |

---

## 4. Automated BookStack Documentation Pipeline

BookStack documentation for all Docker stacks is kept in sync automatically via **Ansible Semaphore** (`Sync Docs - Compose Stacks` -> `playbooks/sync_compose_docs.yml`):

1. **Single Repository Clone:** Ansible clones `homelab-stacks` once into `/tmp/compose_sync/homelab-stacks`.
2. **Live Status Enrichment:** `tasks/sync_single_compose_repo.yml` queries each Arcane agent's REST API (`/projects` and `/projects?archived=true`) to map real-time container states (`🟢 Running`, `🟡 Partially Running`, `🔴 Stopped`, `📦 Archived`).
3. **Chapter Routing:** Each top-level folder (`docker-host/`, `BT-Mail/`, `TrueNAS/`) is rendered through `templates/compose_stack.md.j2` and published into its corresponding chapter (**docker-host Stacks**, **BT-Mail Stacks**, **TrueNAS Stacks**).
4. **Orphan Pruning:** Any BookStack page whose corresponding stack folder no longer exists in `homelab-stacks` is automatically deleted to prevent documentation drift.