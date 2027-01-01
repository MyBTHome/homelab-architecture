# Page 1: Scheduled Updates, Pruning & Exclusions

## Overview
Container image checks, unattended application updates, and Docker garbage collection across all connected agents (`docker-host`, `BT-Mail`, `TrueNAS`) are managed natively inside **Arcane** rather than Ansible Semaphore so container exclusion rules remain centralized in the Arcane UI.

<p class="callout info"><strong>Schedule Coordination:</strong> Arcane container updates (<code>6:00 AM</code>) and pruning (<code>8:00 AM</code>) run several hours after the nightly Ansible Semaphore OS patching waves (<code>11:00 PM</code>) and off-host Nextcloud PBS backups (<code>2:00 AM</code>) to prevent container restarts during active backup windows.</p>

## Global Automation Schedules (All Agents)

| Automation Feature | Status | Cron Expression | Local Time (CST) | Behavior & Scope |
| :--- | :--- | :--- | :--- | :--- |
| **Image Update Watcher** | Enabled | `Mixed` | Periodic | Checks container registries for updated digests (read-only; does not restart containers) |
| **Auto Update** | Enabled | `0 6 * * *` | 6:00 AM Daily | Automatically pulls and recreates containers when new images are available (`0` hour delay), skipping excluded containers |
| **Scheduled Prune** | Enabled | `0 8 * * *` | 8:00 AM Daily | Removes unused containers, dangling images, volumes, and networks |
| **Vulnerability Scan** | Disabled | `0 3 * * *` | 3:00 AM Daily | Trivy container image scanning (currently toggled off) |
| **Auto-Heal** | Disabled | `Mixed` | Periodic | Automatic restart of unhealthy containers (currently toggled off) |

## Excluded Containers Policy
Auto-update mode is set to **All except the listed ones**. Critical infrastructure, mail stack, identity, and stateful applications are explicitly excluded from unattended updates so major version or schema upgrades require manual review:

* **Orchestration:** `arcane`, `arcane-edge-agent`
* **Identity & SSO:** `auth_ldap`, `auth_rac`, `auth_server`, `auth_worker`
* **Mailcow Stack (`BT-Mail`):**
  * `mail-server-acme-mailcow-1`, `mail-server-clamd-mailcow-1`, `mail-server-dockerapi-mailcow-1`
  * `mail-server-dovecot-mailcow-1`, `mail-server-memcached-mailcow-1`, `mail-server-mysql-mailcow-1`
  * `mail-server-netfilter-mailcow-1`, `mail-server-nginx-mailcow-1`, `mail-server-ofelia-mailcow-1`
  * `mail-server-olefy-mailcow-1`, `mail-server-php-fpm-mailcow-1`, `mail-server-postfix-mailcow-1`
  * `mail-server-postfix-tlspol-mailcow-1`, `mail-server-redis-mailcow-1`, `mail-server-rspamd-mailcow-1`
  * `mail-server-sogo-mailcow-1`, `mail-server-unbound-mailcow-1`, `mail-server-watchdog-mailcow-1`
* **TrueNAS / Security:** `ix-clamav-clamav-1`
* **Stateful & Core Apps:** `cloud` *(Nextcloud)*, `plex`, `qbittorrent`, `rocket`