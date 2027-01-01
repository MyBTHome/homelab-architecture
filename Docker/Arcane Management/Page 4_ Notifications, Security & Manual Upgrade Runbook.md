# Page 4: Notifications, Security & Manual Upgrade Runbook

## Overview
Container update alerts across all managed environments (`docker-host`, `TrueNAS`, `BT-Mail`) are configured centrally on the [Arcane Manager](`https://<service>.example.com`) and apply globally to every connected remote agent.

## Notification Configuration
* **Active Provider:** `Email` *(configured once on the manager for all agents)*
* **Mobile Push Notifications:** Disabled *(avoids routing alert metadata through external APNs/hosted relays)*
* **Release Notes Links:** Enabled/Disabled per UI toggle *(appends upstream changelog links when available)*
* **SMTP Relay Host:** `Homelab-net-relay.dynu.co`
* **SMTP Port:** `587` *(STARTTLS)*
* **SMTP Username:** `relay@<service>.example.com`
* **SMTP Password: <REDACTED> *Stored in Arcane UI*

## Vulnerability Monitoring Policy
* **Trivy Container Scanning:** Currently **Disabled** (`0 3 * * *` schedule toggled off) to avoid unnecessary CPU and disk I/O overhead during early-morning backup windows. Run ad-hoc scans manually inside Arcane when evaluating new third-party images.

## Manual Upgrade Runbook (Excluded Containers)
Because critical infrastructure, databases, identity services, and stateful apps (`arcane*`, `auth_*`, `mail-server-*`, `db-*`, `cloud`, `plex`, `qbittorrent`, `rocket`) are excluded from the `6:00 AM` unattended auto-update sweep, follow this checklist when Arcane sends an email notification for an excluded container:

1. **Verify Backups First:** Confirm the latest nightly database dump (`10:30 PM`) and Nextcloud/VM backups (`2:00 AM`) succeeded in Ansible Semaphore / Proxmox Backup Server.
2. **Review Upstream Release Notes:** Check for breaking schema migrations or `.env` variable changes (especially for **Authentik**, **Mailcow**, and **Nextcloud**).
3. **Pull & Recreate in Arcane:**
   * Open the stack or container in Arcane and trigger **Pull & Redeploy** (or **Update**).
   * If upgrading the primary `arcane` controller container, click **Update All** on the **Agents** page immediately afterward so `TrueNAS` and `BT-Mail` edge agents match the controller version.
4. **Verify Health & Logs:** Confirm the container reaches `Healthy` / `Running` status and verify application login via Authentik SSO.