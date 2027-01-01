# Page 1: Patch Day SOP (Step-by-Step Checklist)

# Patch Day SOP (Step-by-Step Checklist)

## Overview
Automated OS updates execute nightly at **11:00 PM / 11:15 PM (`America/Chicago`)** across staggered weekly waves. This Standard Operating Procedure covers verifying automated reports, handling post-reboot checks, and running out-of-band manual patches.

---

## 1. Automated Weekly Patch Verification
After each scheduled 11:00 PM maintenance window, verify the post-run email report sent to `<your_ldap_username>@example.com`:

1. **Check Email Subject Line:**
   * `[Ansible] <hostname> Patch Report - Rebooted: YES/NO` (Standard VMs)
   * `[Proxmox Ansible] <hostname> Patch Report - Rebooted: YES/NO` (Proxmox VE & PBS Nodes)
2. **Verify Upgraded Packages & Kernel:**
   * Confirm package upgrades completed cleanly and review any new kernel version listed when `Rebooted: YES` appears.
3. **Verify Critical Services After Reboot:**
   * **Mondays (`docker-host`, `unifi-controller`, `mail-server`):** Confirm Nginx Proxy Manager routing (`https://example.com`), Authentik OIDC login, UniFi controller, and Mailcow webmail/SMTP are responsive.
   * **Wednesdays / Thursdays (`ubuntu-vm`, `pbs-primary`, `pbs-secondary`):** Confirm Proxmox Backup Server web UI (`:8007`) and scheduled backup datastores are online.
   * **Fridays / Saturdays / Sundays (`pve-node-01`, `pve-node-02`, `pve-node-03`):** Confirm all 3 Proxmox VE nodes show green cluster quorum (`pvecm status`) and guest VMs/LXCs on the rebooted node have restarted cleanly.
4. **Investigate Any Semaphore Failure Alert:**
   * If Semaphore sends a failure notification email, log into [Semaphore](`https://<service>.example.com`) via Authentik, open **Activity / Task History**, and inspect the red task log.

---

## 2. Running an Out-of-Band / Manual Patch
To apply urgent security patches outside the normal weekly schedule:

1. Log into [Semaphore](`https://<service>.example.com`) via **Sign in with Authentik**.
2. Navigate to **Task Templates** and click the **`▶` (Run)** icon next to the target wave template (e.g., `Patch Monday Wave (Fleet)` or `Patch Proxmox - pve-node-01`).
3. *(Optional)* To patch a single specific host inside a multi-host wave (such as `unifi-controller` alone), click **`▶`**, enter `unifi-controller` in the **Limit** prompt override, and click **Run**.
4. Confirm the HTML summary email arrives upon completion.