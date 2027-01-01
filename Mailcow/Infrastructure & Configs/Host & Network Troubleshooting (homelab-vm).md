# Host & Network Troubleshooting (homelab-vm)

##Sudden Total Network Outage (OPNsense CrowdSec False Positive)

> **Critical Dependency Warning**
> Not only does `homelab-vm` (`10.0.0.x` on the `Outside` VLAN) hosts both **Mailcow** via **NPMPlus**, it also proxies Plex and Jellyfin on truenas-vm. A network block on this VM simultaneously takes down **Mailcow**, **Plex**, and **Jellyfin**.

### Symptoms
* `ping 1.1.1.1` and `ping 10.0.0.x` from the `VM xterm.js console` in [Proxmox Admin Portal](https://<service>.example.com)
* Docker logs report `failed to query external DNS server`.
* Direct SSH from Proxmox host `pve-node-02` to `10.0.0.x` times out.
* Layer 2 ARP check (`ip neigh`) inside `homelab-vm` still shows `10.0.0.x dev ens18 ... REACHABLE` (confirming Proxmox virtual networking and VLAN tagging are intact).

### Root Cause
Outbound Mailcow/container probes hitting blocked ports in OPNsense trigger CrowdSec's `firewallservices/pf-scan-multi_ports` scenario, causing OPNsense's `CrowdSec (IPv4) in` rule to drop all traffic to and from `10.0.0.x`.

### Recovery Steps
1. **Verify in OPNsense:** Check **Firewall -> Log Files -> Live View** (filter `10.0.0.x`) for `CrowdSec (IPv4) in` block events.
2. **Unban `10.0.0.x` via OPNsense SSH:**
   ```sh
   cscli decisions delete --ip 10.0.0.x
   ```
3. **Full Runbook & Whitelist Maintenance:** See [CrowdSec: Local Subnet Whitelisting & False Positive Bans](/books/opnsense/page/local-subnet-whitelisting-false-positive-bans).

---

## Emergency Console Access (`xterm.js`)
If SSH from `pve-node-02` to `10.0.0.x` is unavailable, connect via Proxmox's **`>_ Console -> xterm.js`** (`pve-node-02` -> `homelab-vm`), which is enabled on this VM (`serial0`) and provides full clipboard copy/paste and scrollback support.

* **Proxmox Setup Reference (for other VMs):** See [Enabling xterm.js Serial Console on Linux VMs](/books/proxmox/page/enabling-xtermjs-serial-console-on-linux-vms)
* **Quick Network Diagnostic One-Liner:** Filter out Mailcow/Docker `veth` and bridge interfaces to check interface status, gateway routing, and Layer 2 ARP reachability at a glance:
  ```bash
  ip -br a | grep -vE 'veth|br-' && ip route && ip neigh
  ```