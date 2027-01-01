# Local Subnet Whitelisting & False Positive Bans

## Overview & Downstream Impact
CrowdSec on **OPNsense** monitors firewall (`pf`) logs and automatically bans source IPs that trigger intrusion or port-scan scenarios. If an internal server triggers a false positive, OPNsense drops all inbound and outbound traffic for that host via the `CrowdSec (IPv4) in` rule.

### Services Affected When `homelab-vm` (`10.0.0.x`) Is Banned
Because `homelab-vm` (hosted on Proxmox node `pve-node-02`) runs both **Mailcow** and **NPMPlus**, a CrowdSec ban on `10.0.0.x` causes a multi-service outage:
* **Mailcow:** Inbound/outbound SMTP & IMAP fail, and Docker fails external DNS lookups (`10.0.0.x:53`).
* **Plex & Jellyfin:** External/proxied access goes down because **Plex** and **Jellyfin** are reverse-proxied through **NPMPlus** running on `homelab-vm`.
* **Management Access:** Direct SSH connections from `pve-node-02` or other VLANs to `10.0.0.x` time out, even though Layer 2 ARP (`ip neigh`) still shows `10.0.0.x` as `REACHABLE`.

---

## Symptoms & Diagnosis

### 1. Symptoms on the Affected VM (`mail-server`)
* `ping 1.1.1.1` and `ping 10.0.0.x` fail with **100% packet loss**.
* `ip neigh` shows `10.0.0.x dev ens18 ... REACHABLE` (confirming Proxmox bridge/VLAN networking is intact).
* Docker logs report `failed to query external DNS server`.

### 2. Verify in OPNsense
1. **Firewall Live Log:** Navigate to **Firewall -> Log Files -> [Live View](https://<service>.example.com/ui/diagnostics/firewall/log)** and filter for `10.0.0.x`.
   * Look for red `block` entries labeled **`CrowdSec (IPv4) in`** (e.g., blocking `10.0.0.x` to `10.0.0.x:53`).
2. **CrowdSec Decisions:** Navigate to **Services -> CrowdSec -> [Decisions](https://<service>.example.com/ui/crowdsec/decisions/index)** (or run `cscli decisions list` via SSH) to confirm an active ban—typically triggered by **`firewallservices/pf-scan-multi_ports`** due to outbound container/mail probes hitting blocked ports.

---

## Immediate Recovery (Unban an Internal IP)

### Option A: OPNsense Web UI
1. Go to **Services -> CrowdSec -> Decisons**.
2. Locate the internal IP (e.g., `Ip:10.0.0.x`) in the active **Decisions** table.
3. Click the **Delete (Trash)** icon under **Commands**.

### Option B: OPNsense SSH Shell
```sh
cscli decisions list
cscli decisions delete --ip 10.0.0.x
```

---

## Permanent Fix: Local RFC1918 & ASN Whitelist

Custom CrowdSec whitelists must be stored in a standalone YAML file inside `/usr/local/etc/crowdsec/parsers/s02-enrich/` so they persist across CrowdSec Hub upgrades.

### Important Configuration Notes
* **Cover All Local VLANs:** Ensure `10.0.0.x/16` (or every active VLAN subnet such as `10.0.0.x/24` and `10.0.0.x/24`) is included under `cidr:`.
* **Avoid Scenario Expressions in `s02-enrich`:** Enrichment parsers run *before* scenarios are evaluated, so `evt.Meta.scenario` does not exist at this stage.
* **No `.bak` Files in `s02-enrich/`:** CrowdSec loads every file in this directory; keep backup files in `/home/automation/` to prevent duplicate parser name collisions.
* **OPNsense Root Shell (`tcsh`):** OPNsense defaults to `tcsh` for `root`, which does not support `<< 'EOF'` here-docs. Switch to `sh` before writing multi-line files.

### Whitelist Configuration (`/usr/local/etc/crowdsec/parsers/s02-enrich/my_whitelist.yaml`)
```yaml
name: mycustom/whitelists
description: "Local Subnets, Game Server & Cloud ASN Whitelist"
whitelist:
  reason: "Prevent false positive bans on local VLANs and gaming/ISP infra"
  cidr:
    - "10.0.0.x/16"
    - "10.0.0.x.0/8"
    - "10.0.0.x/12"
  expression:
    - "evt.Enriched.ASNNumber in ['16625', '20940', '12222', '21342', '36183', '20115', '15169', '396982']"
```

### Apply & Verify Changes
Run from the OPNsense root SSH shell:
```sh
sh
cat << 'EOF' > /usr/local/etc/crowdsec/parsers/s02-enrich/my_whitelist.yaml
name: mycustom/whitelists
description: "Local Subnets, Game Server & Cloud ASN Whitelist"
whitelist:
  reason: "Prevent false positive bans on local VLANs and gaming/ISP infra"
  cidr:
    - "10.0.0.x/16"
    - "10.0.0.x.0/8"
    - "10.0.0.x/12"
  expression:
    - "evt.Enriched.ASNNumber in ['16625', '20940', '12222', '21342', '36183', '20115', '15169', '396982']"
EOF
exit

service crowdsec reload
cscli parsers list | grep mycustom
```
Verify that `mycustom/whitelists` reports **`enabled`**.