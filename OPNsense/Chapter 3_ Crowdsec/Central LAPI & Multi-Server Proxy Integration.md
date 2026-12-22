# Central LAPI & Multi-Server Proxy Integration

**Portal:** [OPNsense WebGUI](https://firewall.example.com/ui/crowdsec/general/index) (`Services -> CrowdSec`)  
**LAPI Listen URI:** `0.0.0.0:8085` (`http://10.0.0.x:8085` on `Outside` VLAN)  
**Firewall Bouncer:** `Firewall-Bouncer` (`127.0.0.1` — enforces bans across all WAN/VLAN interfaces via `pf`)

---

## Architecture Overview

OPNsense acts as the **central CrowdSec Local API (LAPI) brain** and **network-wide Layer 3/4 firewall bouncer** for the entire homelab.

* **Network-Wide Enforcement:** Any malicious IP detected by a remote reverse proxy agent (such as `mailproxy-agent` on `108-mail-server`) is reported to OPNsense's LAPI (`:8085`). OPNsense immediately propagates that ban to its local `pf` firewall bouncer—dropping the IP across all ports and VLANs—as well as back to every connected NPMplus bouncer.
* **VLAN Isolation:** Proxy hosts on segregated VLANs (such as `Outside` / `10.0.0.x/24`) are blocked from accessing the OPNsense WebGUI (`:443`) and SSH (`:22`), and are only permitted to reach port `8085/TCP` on their local OPNsense gateway.

---

## OPNsense Configuration

### 1. CrowdSec LAPI Settings
In **Services -> CrowdSec -> Settings**:
* **Enable LAPI:** Checked
* **LAPI listen address:** `0.0.0.0` (changed from `127.0.0.1` so remote VLAN agents can connect)
* **LAPI listen port:** `8085`

> **Note:** Changing the LAPI listen address in the OPNsense WebGUI requires a manual daemon restart via SSH (`sudo service crowdsec restart`) to bind to `*:8085`.

### 2. Firewall Rules (`Outside` Interface)
In **Firewall -> Rules -> `Outside`** (positioned **above** RFC1918 / `This Firewall` block rules):

| Field | Value |
| :--- | :--- |
| **Action** | `Pass` |
| **Interface** | `Outside` |
| **Protocol** | `IPv4 TCP` |
| **Source** | `DMZ_Docker` (`10.0.0.x` / `108-mail-server`) |
| **Destination** | `Outside address` (`10.0.0.x`) |
| **Destination Port** | `8085` |
| **Description** | `Allow mailproxy to Crowdsec LAPI` |

---

## Registered Agents & Bouncers

| Name | Role | Host / IP | Features / Type |
| :--- | :--- | :--- | :--- |
| `localhost` | Local Engine & LAPI | `127.0.0.1` (OPNsense) | `capi, lapi, log_processor, papi` |
| `Firewall-Bouncer` | Edge `pf` Bouncer | `127.0.0.1` (OPNsense) | `crowdsec-firewall-bouncer` |
| `mailproxy-agent` | Log Processor & WAF | `10.0.0.x` (`108-mail-server`) | `log_processor, waf` |
| `mailproxy-npmplus` | NPMplus Lua Bouncer | `10.0.0.x` (`108-mail-server`) | `crowdsec-npmplus-bouncer` |

---

## Management & Troubleshooting Commands (OPNsense SSH)

> **Need SSH access?** See the **[[Remote Access](https://bookstack.example.com/books/remote-access)]** book for step-by-step instructions on connecting to OPNsense and internal hosts via SSH.

### Inspect Connected Agents & Bouncers
```bash
# List all registered log processors / WAF agents and check heartbeats
sudo cscli machines list

# List all active bouncers and verify last LAPI pull timestamps
sudo cscli bouncers list
```
### Register a New Proxy Agent or Bouncer
*(Always pass `-f -` when adding remote machines so OPNsense's local credentials file is not overwritten.)*

> **Important:** Copy and save both the auto-generated **agent password** and the **bouncer API key** immediately when printed to the terminal—OPNsense only displays the bouncer API key once and cannot retrieve it later. Store them in the corresponding project environment in [Arcane mail_npm project](https://arcane.example.com/projects/<UUID>?env=<UUID>&tab=compose).

```bash
# Register a new remote log processor agent (auto-generates password to stdout)
sudo cscli machines add <agent-name> -f - --auto

# Generate a one-time API key for a new NPMplus bouncer
sudo cscli bouncers add <bouncer-name>
```

### View & Manage Active Bans (Decisions)
```bash
# View active local bans
sudo cscli decisions list

# View all bans including CrowdSec Central API (CAPI) community blocklists
sudo cscli decisions list --all

# Manually unban an IP address
sudo cscli decisions delete --ip <IP_ADDRESS>

# Manually ban an IP address for testing
sudo cscli decisions add --ip <IP_ADDRESS> --duration 15m --reason "manual block"
```

### Service & Port Verification
```bash
# Verify CrowdSec LAPI is listening on all interfaces (*:8085)
sudo sockstat -l | grep 8085

# Restart CrowdSec LAPI service after listen address or whitelist changes
sudo service crowdsec restart
```