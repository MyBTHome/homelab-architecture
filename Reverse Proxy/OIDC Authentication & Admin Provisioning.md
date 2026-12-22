# OIDC Authentication & Admin Provisioning

🔐 **Authentication Provider:** Authentik (OIDC / SSO)  
**Authorized Admin Group:** `ldapadmins`  
**Provisioning Automation:** <a href="/books/ansible/page/page-4-npmplus-oidc-user-provisioning" target="_blank" rel="noopener noreferrer"><strong>Ansible → Chapter 3 → Page 4: NPMplus OIDC User Provisioning</strong></a>

---

## 📋 Overview

All three NPMplus instances (**Proxy**, **Nasproxy**, and **Mailproxy**) use **Authentik** via OpenID Connect (OIDC) for administrator single sign-on.

Because NPMplus does not automatically create local user accounts on first OIDC login—it only matches the incoming OIDC `email` claim against pre-existing local accounts—user provisioning is automated via Ansible Semaphore.

---

## 🔄 How Access Works

1. **Group Membership:** Admins are added to the **`ldapadmins`** group in Authentik.
2. **Automated Pre-Provisioning:** Ansible queries the Authentik API for active members of `ldapadmins` and creates matching local accounts with `admin` privileges across all three instances.
3. **OIDC Login:** Once provisioned, users sign in via the **Login with Authentik** button on any instance; NPMplus matches their verified email claim to their local admin account.

---

## 🖥️ Covered Instances

| 🖥️ Instance | 📍 Host | 📖 Instance Docs |
| :--- | :--- | :--- |
| **Proxy** | `117-apptainer` | Chapter 1: Proxy |
| **Nasproxy** | `119-truenas` | Chapter 2: Nasproxy |
| **Mailproxy** | `108-mail-server` | Chapter 3: Mailproxy |

---

## 🛠️ Troubleshooting & Automation Details

* **New admin gets an "User not found" / login error:** Run the **`Sync NPMplus Users`** task template in <a href="https://ansible.example.com/project/1/views/1/templates/28/tasks" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> to sync recent `ldapadmins` changes.
* **Full Runbook & Playbook Details:** See <a href="/books/ansible/page/page-4-npmplus-oidc-user-provisioning" target="_blank" rel="noopener noreferrer"><strong>Page 4: NPMplus OIDC User Provisioning</strong></a> in the **Ansible** book for API endpoints, repository file paths (`playbooks/sync_npm_users.yml`), and Semaphore variable group mappings.