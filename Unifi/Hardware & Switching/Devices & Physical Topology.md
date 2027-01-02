# Devices & Physical Topology

> 🔄 **Last Synced:** homelab-vm 03:17:44 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Unifi**)

## 📊 Summary

| 🖥️ Total Devices | 🟢 Online | 🔴 Offline |
| :---: | :---: | :---: |
| **5** | **5** | **0** |

---

## 🛡️ Managed Hardware Inventory

| 🚦 Status | 🏷️ Name | 📦 Model | 🌐 IP | 🧬 MAC Address | 💾 Firmware | 🔌 Uplink |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 🟢 **Online** | **16-Switch** | `USL16LPB` | `10.0.0.x` | 2001:db8::1 | `7.6.11.17272` | OPNsense Gateway |
| 🟢 **Online** | **Bsmnt-AP** | `UAL6` | `10.0.0.x` | 2001:db8::1 | `6.7.63.15909` | 16-Switch (Port 1) |
| 🟢 **Online** | **Closet-AP** | `UAL6` | `10.0.0.x` | 2001:db8::1 | `6.7.63.15909` | 16-Switch (Port 4) |
| 🟢 **Online** | **Flex-4** | `USMINI` | `10.0.0.x` | 2001:db8::1 | `2.1.6.762` | 16-Switch (Port 5) |
| 🟢 **Online** | **Upper-AP** | `UAL6` | `10.0.0.x` | 2001:db8::1 | `6.7.63.15909` | 16-Switch (Port 3) |
---

## 🗺️ Physical Network Topology

```text
OPNsense Gateway (Router / Firewall / DHCP)
└── 16-Switch (USL16LPB) [Uplink: 1000 Mbps]
    ├── Port 1 (1000 Mbps) ──> Bsmnt-AP (UAL6)
    ├── Port 4 (1000 Mbps) ──> Closet-AP (UAL6)
    ├── Port 5 (1000 Mbps) ──> Flex-4 (USMINI)
    ├── Port 3 (1000 Mbps) ──> Upper-AP (UAL6)
```

---

## 🔌 Switch Port Allocations

### 🔀 16-Switch (`10.0.0.x`)

| #️⃣ Port | 🏷️ Name | ⚡ Link Speed | 🔋 PoE | 🧬 Connected MAC |
| :---: | :--- | :---: | :---: | :--- |
| **1** | Bsmnt AP | 🟢 1000 Mbps | ⚡ 4.11W | `70:⁠a7:⁠41:⁠c6:⁠9b:⁠54` |
| **2** | BTServer | 🟢 1000 Mbps | — | `9c:⁠6b:⁠00:⁠a9:⁠b2:⁠8f` |
| **3** | Upper AP | 🟢 1000 Mbps | ⚡ 4.24W | `70:⁠a7:⁠41:⁠c6:⁠69:⁠4c` |
| **4** | Closet-AP | 🟢 1000 Mbps | ⚡ 4.07W | `70:⁠a7:⁠41:⁠cf:⁠7a:⁠00` |
| **5** | Attic Switch | 🟢 1000 Mbps | ⚡ 1.39W | `60:⁠22:⁠32:⁠3c:⁠ed:⁠2c` |
| **6** | RP4 | ⚪ Down | — | `d8:⁠9e:⁠f3:⁠00:⁠64:⁠95` |
| **7** | pve-node-02 | 🟢 1000 Mbps | — | `cc:⁠28:⁠aa:⁠46:⁠84:⁠46` |
| **8** | FireStick Max | 🟢 100 Mbps | — | `8c:⁠2a:⁠85:⁠e5:⁠df:⁠30` |
| **9** | HisenseTV | 🟢 10 Mbps | — | `ca:⁠2c:⁠4f:⁠6b:⁠9d:⁠86` |
| **10** | PS5 | 🟢 100 Mbps | — | `70:⁠66:⁠2a:⁠b7:⁠a0:⁠78` |
| **11** | pve-node-01 | 🟢 1000 Mbps | — | `bc:⁠24:⁠11:⁠3d:⁠55:⁠61` |
| **12** | MstrBd Stick | 🟢 1000 Mbps | — | `28:⁠73:⁠f6:⁠a0:⁠4e:⁠a4` |
| **13** | BT-Backup | ⚪ Down | — | `dc:⁠4a:⁠3e:⁠6f:⁠ff:⁠a6` |
| **14** | Mstr Bd Stick | ⚪ Down | — | — |
| **15** | Bsmnt-Workstation | 🟢 1000 Mbps | — | `84:⁠5c:⁠31:⁠56:⁠73:⁠4a` |
| **16** | OPNSense LAN In | 🟢 1000 Mbps | — | `bc:⁠24:⁠11:⁠ab:⁠93:⁠f4` |
### 🔀 Bsmnt-AP (`10.0.0.x`)

| #️⃣ Port | 🏷️ Name | ⚡ Link Speed | 🔋 PoE | 🧬 Connected MAC |
| :---: | :--- | :---: | :---: | :--- |
| **1** | Port 1 | 🟢 1000 Mbps | — | `bc:⁠24:⁠11:⁠ab:⁠93:⁠f4` |
### 🔀 Closet-AP (`10.0.0.x`)

| #️⃣ Port | 🏷️ Name | ⚡ Link Speed | 🔋 PoE | 🧬 Connected MAC |
| :---: | :--- | :---: | :---: | :--- |
| **1** | Port 1 | 🟢 1000 Mbps | — | `f4:⁠e2:⁠c6:⁠5f:⁠0f:⁠9c` |
### 🔀 Flex-4 (`10.0.0.x`)

| #️⃣ Port | 🏷️ Name | ⚡ Link Speed | 🔋 PoE | 🧬 Connected MAC |
| :---: | :--- | :---: | :---: | :--- |
| **1** | Port 1 | 🟢 1000 Mbps | — | `f4:⁠e2:⁠c6:⁠5f:⁠0f:⁠9c` |
| **2** | MstrBed Station | ⚪ Down | — | `84:⁠5c:⁠31:⁠9c:⁠64:⁠71` |
| **3** | Port 3 | ⚪ Down | — | — |
| **4** | Port 4 | ⚪ Down | — | — |
| **5** | Port 5 | ⚪ Down | — | — |
### 🔀 Upper-AP (`10.0.0.x`)

| #️⃣ Port | 🏷️ Name | ⚡ Link Speed | 🔋 PoE | 🧬 Connected MAC |
| :---: | :--- | :---: | :---: | :--- |
| **1** | Port 1 | 🟢 1000 Mbps | — | `f4:⁠e2:⁠c6:⁠5f:⁠0f:⁠9c` |