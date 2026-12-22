# Page 2: SSH Key & Authentik Setup

# SSH Key & Authentik Setup

All Linux servers in this environment enforce **Public Key Authentication only** and resolve users, groups, and authorized keys dynamically through **SSSD + Authentik LDAP Outpost**.

---

## Step 1: Create or Import Your SSH Key in Vaultwarden
1. Log in to your [Vaultwarden Web Vault](https://vault.example.com).
2. Click **+ Add → SSH Key** *(or edit an existing SSH Key item)* and give it a clear name *(e.g., `<your username>`)*.
3. Either let Vaultwarden generate an **`Ed25519`** key pair or paste your existing private and public keys into the item.
4. Copy the **Public Key** (`ssh-ed25519 AAAA...`) and click **Save**.

> **Passphrase Tip:** Because your key is encrypted inside Vaultwarden and gated by `ldapadmins` group membership, a key passphrase is optional. If you do use a passphrase-protected key, add a custom text field named `passphrase` to your Vaultwarden item.

---

## Step 2: Add Your Public Key to Authentik
## Step 2: Add Your Public Key via Authentik User Settings
1. Log in to your [Authentik User Dashboard](https://authentik.example.com).
2. Click the **Settings cogwheel icon** in the top-right corner to open your **User Settings**.
[> *[Image placeholder: image-1796533923758.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1796533923758.png)
3. Locate the **SSH Public Key** (`sshPublicKey`) field and paste your copied public key (`ssh-ed25519 AAAA...`).
4. [> *[Image placeholder: image-1796533942708.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1796533942708.png)
5. Click **Save** to update your profile. *(Make sure your account has already been added to the **`ldapadmins`** group by an existing admin.).  If you are reading then then you already have 😘*

---

## Step 3: Verify Server Access
Once saved in Authentik, **SSSD** automatically pulls your public key onto target Linux hosts via the Authentik LDAP outpost *(allow a few minutes for the SSSD cache to refresh on first setup)*. You do **not** need to manually edit `~/.ssh/authorized_keys` on any server.