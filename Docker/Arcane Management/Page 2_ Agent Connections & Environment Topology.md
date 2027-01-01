# Page 2: Agent Connections & Environment Topology

## Overview
**Arcane** runs natively on `docker-host` as the central Docker management plane and connects to remote Docker hosts across the Homelab network via outbound **WebSocket Edge Agents** (`agent://`). Because remote agents initiate outbound WebSocket connections back to `https://<service>.example.com`, no inbound Docker daemon ports (`2375`/`2376`) need to be exposed on remote hosts.

## Managed Environments Matrix

| Agent Name | Endpoint / Identifier | Connection Type | Status | Compose Projects Path | Primary Workloads |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **docker-host** | `https://<service>.example.com` | `Local` *(Docker Socket)* | Enabled | `/srv/arcane/compose` | Arcane Controller, Authentik (`auth_*`), MariaDB/Postgres/MongoDB, Nextcloud, Nginx Proxy Manager, Plex |
| **TrueNAS** | `agent://truenas` | `WebSocket` *(Edge Agent)* | Enabled | `/dir/fast-pool/appdata/arcane/compose` | TrueNAS Scale apps (`ix-clamav`, storage/media utilities) |
| **BT-Mail** | `agent://bt-mail` | `WebSocket` *(Edge Agent)* | Enabled | `/srv/arcane/data/projects` | Mailcow Dockerized mail stack (`mail-server-*`), `mail_npm` |

## Edge Agent Enrollment & Maintenance
* **Enrollment Tokens:** Managed in Arcane under **Agents -> Enrollment Tokens**. Tokens are single-use or scoped credentials stored in Vaultwarden/Bitwarden rather than committed to Git.
* **Agent Upgrades (`Update All`):** Remote WebSocket agents (`TrueNAS`, `BT-Mail`) are excluded from unattended 6:00 AM container auto-updates (`arcane-edge-agent`) so agent versions stay synchronized with the `docker-host` Arcane manager. Use the **Update All** button in the **Agents** view after upgrading the primary `arcane` controller container.


## Troubleshooting Disconnected Agents
1. **Verify Controller Reachability:** From the remote host (`TrueNAS` or `BT-Mail`), confirm `https://<service>.example.com` resolves and responds without TLS certificate errors.
2. **Inspect Edge Agent Logs:** Run `docker logs arcane-edge-agent --tail 50` on the affected host to check for WebSocket handshake or token authentication errors.
3. **Re-enroll If Needed:** Generate a fresh token under **Agents -> Enrollment Tokens**, update the `AGENT_TOKEN` variable in the remote host's `arcane-edge-agent` Compose stack, and recreate the container.