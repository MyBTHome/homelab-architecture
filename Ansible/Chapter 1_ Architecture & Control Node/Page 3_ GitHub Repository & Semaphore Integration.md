# Page 3: GitHub Repository & Semaphore Integration

## Overview
All Ansible playbooks, Jinja2 documentation templates, helper scripts, and collection requirements are version-controlled in a private GitHub repository (`Homelab/homelab-ansible`) rather than stored locally on the control node. Every time a Task Template executes, Semaphore automatically pulls the latest commit from the `main` branch before running Ansible.

---

## 1. Repository Details & Folder Layout

| Attribute | Value |
| :--- | :--- |
| **Repository URL (SSH)** | `user@example.com:Homelab/homelab-ansible.git` |
| **Web URL** | `https://github.com` |
| **Visibility** | Private |
| **Default Branch** | `main` |
| **Authentication** | Repository Deploy Key (`Ansible SSH Key` from Vaultwarden) |

### Directory Structure
```text
homelab-ansible/
├── collections/    # Ansible Galaxy collection requirements (requirements.yml)
├── files/          # Helper Bash and Python scripts executed on target hosts
├── playbooks/      # Patching, backup, certificate, and BookStack sync playbooks
├── tasks/          # Shared reusable task files (e.g., BookStack API publishing)
├── templates/      # Jinja2 Markdown templates (.md.j2) for auto-documentation
└── README.md       # Repository overview
```

> **Security Rule:** Never commit plain-text IP inventories, SSH private keys, or SMTP credentials to GitHub. All inventories live inside Semaphore's encrypted SQLite database, and secrets are injected at runtime via Semaphore **Variable Groups**.

---

## 2. GitHub Deploy Key Setup
1. Generate an **Ed25519** SSH key pair inside **Vaultwarden (Bitwarden)**.
2. In GitHub, open **`Homelab/homelab-ansible` -> Settings -> Deploy keys -> Add deploy key**:
   * **Title:** `Semaphore LXC`
   * **Key:** Paste the public key from Vaultwarden (`ssh-ed25519 ...`).
   * **Allow write access:** Unchecked (read-only pull access is all Semaphore requires).
3. In Semaphore, open **Key Store -> New Key**:
   * **Name:** `Ansible SSH Key`
   * **Type:** `SSH Key`
   * **Private Key:** Paste the full private key block (`<REDACTED_PEM_KEY>`).
4. In Semaphore, open **Repositories -> New Repository**:
   * **Name:** `homelab-ansible`
   * **URL or path:** `user@example.com:Homelab/homelab-ansible.git`
   * **Branch:** `main`
   * **Access Key:** `Ansible SSH Key`

---

## 3. Semaphore Variable Groups (`SMTP Credentials`)
To send detailed HTML reports directly from Ansible playbooks without exposing credentials in GitHub, SMTP settings are stored in a Semaphore **Variable Group**:

1. Navigate to **Variable Groups -> New Group** and name it **`SMTP Credentials`**.
2. Add the following variables under **Extra Variables** (sourced from Vaultwarden **`Note: DYNU SMTP Credentials`**):

| Variable Name | Description | Source |
| :--- | :--- | :--- |
| `smtp_host` | Dynu SMTP relay hostname | Vaultwarden (`Note: DYNU SMTP Credentials`) |
| `smtp_user` | Dynu SMTP authentication username | Vaultwarden (`Note: DYNU SMTP Credentials`) |
| `smtp_pass` | Dynu SMTP relay password | Vaultwarden (`Note: DYNU SMTP Credentials`) |

3. Attach **`SMTP Credentials`** under the **Variable Groups** dropdown on every patching and backup Task Template.

---

## 4. Notification & Alerting Architecture
Homelab uses a dual-layer notification setup:

1. **Detailed Run Summaries (Ansible `community.general.mail`):** Patching and backup playbooks send custom HTML emails directly via Dynu SMTP (`STARTTLS`, port `587`).
2. **Task Failure Alerts (Semaphore Built-In Alerts):**
   * Project-level alerts are enabled under **Dashboard -> Settings -> Allow alerts**.
   * User-level alerts are enabled on the primary Semaphore admin account (**Send alerts** checked, and listed under **Project -> Team**).
   * Standard `TASK` templates automatically email the admin alert address if a playbook crashes before reaching its email step.