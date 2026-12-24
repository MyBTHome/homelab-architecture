# DNS, Dynu Relay & Outproxy

> 🔄 **Last Synced:** 2026-12-24 03:18:20 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Mailcow**)

## 📊 Summary

| 🌐 Primary Domain | 📡 Configured Relayhosts | 🟢 Active Relayhosts | 🔄 Inbound Gateway |
| :---: | :---: | :---: | :---: |
| example.com | 1 | 1 | Dynu Store & Forward |

---

## 📨 Dynu Store-and-Forward & SMTP Relay Architecture

Because residential ISP connections (Spectrum) block inbound/outbound port `25` and assign dynamic IP addresses, mail routing is handled through the <a href="https://www.dynu.com/en-US/ControlPanel/Login" target="_blank" rel="noopener noreferrer">Dynu Control Panel</a> *(use **Sign in with Passkey** via the shared login in the password vault)*:

* **Inbound Store & Forward:** Cloudflare public `MX` records for `example.com` point to Dynu's mail gateways (`store1.dynu.com` and `store2.dynu.com`), which accept incoming mail on port `25` (which is open in <a href="https://firewall.example.com/ui/firewall/d_nat" target="_blank" rel="noopener noreferrer">OPNsense Firewall Port Forward</a> and restricted to **ONLY** Dynu IP addresses), queue messages if the homelab is offline, and forward them to Mailcow when back online.
* **Outbound SMTP Relay:** Mailcow initiates an outbound **STARTTLS** connection on port `587` to Dynu's authenticated relay (`relay.dynu.com` — `A` record setup in Cloudflare, a third-party relay service costing **\$20/year**). Because this traffic is relayed through Dynu servers, port `587` is **not open** on the OPNsense firewall. Dynu's servers handle external port `25` delivery to recipient domains and apply **DKIM** signing via Dynu's DKIM portal (`mail._domainkey.relay.example.com` TXT record in Cloudflare).
---

## 📡 Outbound SMTP Relayhosts (Dynu)

| 🚦 Status | 🔢 ID | 🖥️ Relay Hostname | 👤 Username |
| :---: | :---: | :--- | :--- |
| 🟢 Yes | 1 | **Homelab-net-relay.dynu.com** | user@example.com |
---

## 🔍 Live Public DNS Authentication (`example.com`)

```text
Public IP: <PUBLIC_IP>
PTR: syn-024-178-016-193.res.spectrum.com. 
MX: 20 store2.dynu.com. 10 store1.dynu.com. 
SPF/TXT: "v=spf1 a:spf-relay.dynu.com ~all" 
DKIM (mail._domainkey.relay): "k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAuKwxu8o1wHoHuIfcSKsWiX3ujdfjzVfZ93J7aCXJN1vLBENQM17SgYk9FrD5WlrWG+vd8s7jacHI8ZlLPn/j+ePWWURn+b5WZz+dsN4q3DHba2UXiqeUa+CZOuPN2tvala3f3ZgUUi43WXPtiBOhf1hx0dQMgUs4iUMcX3ocd3shH9Y5owd5nYqDfgQIqMdYZdL4xvqbBO" "rZ7wnGsmNB1+K71rgTZv3HMfUdetEKrDVpjEYWAIGokptia410Ct0AiQCWOjGoEZMhNIQ+5hDCz1MchLHMjb9DWKn8spEJlBTk0oT9wyozdEqYGdUu5+stSKNdrgA8DOqO6nYq8a+D8QIDAQAB" 
DMARC: "v=DMARC1; p=quarantine; rua=mailto:<APP_ID>@dmarc-reports.cloudflare.net" 
```

---

## 🛠️ Postfix & Compose Routing Overrides (`outproxy`)

```yaml
=== docker-compose.override.yml ===
None

=== data/conf/postfix/extra.cf ===
None
```

---