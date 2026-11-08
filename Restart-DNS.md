# Restart DNS

This page explains how to restart the **DNS** service in GoAdmio. DNS is provided by **BIND** (or `named`), which runs as a system service on the server. Restarting it reloads zone files and applies DNS configuration changes.

Location: **Admin Panel → Restart Services → DNS Server**

---

## Overview

GoAdmio's DNS server (**BIND / named**) is the authoritative DNS service for domains whose nameservers point to the server. It answers queries for the zones it hosts — A, AAAA, CNAME, MX, TXT, and other records.

Restarting DNS:

- Reloads all zone files
- Applies changes to `named.conf` and zone templates
- Picks up new or modified DNS records
- Recovers a stalled or hung DNS server

> **Note:** The DNS server is only relevant if you use GoAdmio's **own authoritative DNS** — i.e., domains whose nameservers point to your server (e.g., `ns1.yourdomain.com`, `ns2.yourdomain.com`). See [Nameservers](Nameservers).

---

## When You Do **Not** Need to Restart DNS

If your DNS is managed by **Cloudflare** (or another external provider), the server's DNS service is **not authoritative** for those domains — and restarting it has no effect on their resolution.

| Setup | DNS managed by | Restart DNS needed? |
|---|---|---|
| **Domains on Cloudflare** | Cloudflare | ❌ No |
| **Domains on GoAdmio's nameservers** | GoAdmio (BIND) | ✅ Yes, after zone changes |
| **Domains on external DNS** (Route 53, Namecheap, etc.) | External provider | ❌ No |
| **Domains using GoAdmio's DNS Manager** with server nameservers | GoAdmio (BIND) | ✅ Yes |

> **Tip:** If you manage DNS through [Cloudflare API](Cloudflare-API) or [Cloudflare Proxy](Cloudflare-Proxy), changes take effect immediately at Cloudflare — no server DNS restart is needed.

> **Note:** Even if you use Cloudflare for DNS, the server still runs BIND for **local** resolution and for any zones it hosts. Restarting DNS does not affect Cloudflare-managed domains.

---

## When to Restart DNS

Restart DNS after:

| Change | Why |
|---|---|
| **Adding or editing a zone** | Reloads the zone file |
| **Changing DNS records** in [DNS Manager](DNS-Manager) | Applies the new records |
| **Changing zone templates** | Reloads the templates |
| **Changing nameservers** | Applies the new nameserver configuration |
| **Changing `named.conf`** | Applies the new configuration |
| **DNS is not resolving** | Recovers a hung DNS server |
| **After installing a DNSSEC key** | Loads the new key |
| **After a server crash** | Recovers the DNS service |

> **Tip:** For most zone changes, `rndc reload` is preferable — it reloads the zone without stopping the service. Use `systemctl reload named` or `rndc reload` when supported.

---

## How to Restart DNS via the Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Restart Services**.
3. Locate **DNS Server**.
4. Click **Restart**.
5. Confirm if prompted.
6. Wait for the service to restart — typically a few seconds.

### Verify the restart

1. Open **Service Status** — confirm DNS is running. See [Service Status](Service-Status).
2. Check a zone:
   ```bash
   dig @localhost example.com