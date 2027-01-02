# Site, STP & Global AP Settings

> 🔄 **Last Synced:** homelab-vm 03:17:44 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Unifi**)

## 📊 Summary

| 🕸️ Wireless Meshing | 🌲 STP Mode | 🛠️ Device SSH | 🔄 Auto-Updates |
| :---: | :---: | :---: | :---: |
| 🟢 **Disabled (Wired)** | `RSTP` | ⚪ Disabled | 🟢 Enabled |

---

## 🌲 Global Switching & Spanning Tree (STP)

| ⚙️ Setting | 📋 Configured Value | 📝 Operational Impact |
| :--- | :---: | :--- |
| **Spanning Tree Protocol** | `RSTP` | Prevents Layer 2 switching loops across `16-Switch` and `Flex-4`. |
| **Jumbo Frames** | ⚪ Disabled | Allows 9000 MTU frames across switch ports. |
| **Flow Control** | ⚪ Disabled | Pauses frame transmission during port buffer congestion. |
| **802.1X Control** | ⚪ Disabled | Port-based RADIUS network access control authentication. |

---

## 📡 Global Access Point & Wireless Settings

| ⚙️ Setting | 📋 Configured Value | 📝 Operational Impact |
| :--- | :---: | :--- |
| **Wireless Meshing (Uplink)** | 🟢 Disabled | Should remain **Disabled** when all APs are hardwired to prevent mesh loops. |
| **Uplink Connectivity Monitor** | 🟢 Enabled | Pings gateway (`Gateway`) to verify internet reachability. |
| **Nightly Channel Optimization** | ⚪ Disabled | Automatically reassigns AP channels overnight. |
| **AP Status LEDs** | 🟢 On | Site-wide hardware LED ring visibility. |

---

## 🛠️ Management, Syslog & Monitoring

| ⚙️ Setting | 🚦 Status | 📋 Configuration Details |
| :--- | :---: | :--- |
| **Device SSH Authentication** | ⚪ Disabled | SSH Username: `—` |
| **Automatic Firmware Upgrades** | 🟢 Enabled | Scheduled hour: `3` |
| **Remote Syslog Server** | 🟢 Enabled | Target: `:514` |
| **NetConsole / Debug Logs** | ⚪ Disabled | Target: `—` |
| **SNMP Monitoring (v1/v2c)** | ⚪ Disabled | Community: `—` |
| **UniFi Console & Site Identity** | 🟢 Active | Console: **Homelab** |