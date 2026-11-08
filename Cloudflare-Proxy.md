# Cloudflare Proxy

This page explains the **Cloudflare Proxy** feature in GoAdmio. It lets you enable or disable Cloudflare's **proxy** (the "orange cloud") for domain accounts — routing traffic through Cloudflare's edge network for caching, DDoS protection, and performance.

Location: **Admin Panel → Domain API → Cloudflare Proxy**  
Location (User Panel): **Domain API → Cloudflare Proxy** (if enabled for the account)

---

## Overview

When a domain is on Cloudflare, each DNS record can be either **proxied** (orange cloud) or **DNS-only** (grey cloud):

| Mode | Icon | Traffic path |
|---|---|---|
| **Proxied** | 🟠 Orange cloud | Visitors → Cloudflare edge → origin server |
| **DNS-only** | ⚪ Grey cloud | Visitors → origin server directly |

The **Cloudflare Proxy** page in GoAdmio lets you toggle the proxy state for domains on the server — enabling or disabling the orange cloud without leaving the panel.

### What proxying does

When a domain is proxied:

- **Traffic goes through Cloudflare** — the origin server's IP is hidden
- **Caching** — static assets (and optionally HTML) are served from Cloudflare's edge
- **DDoS protection** — Cloudflare absorbs volumetric attacks
- **WAF** — Cloudflare's firewall filters malicious requests
- **Bot management** — Cloudflare can challenge or block bad bots
- **SSL** — Cloudflare terminates TLS at the edge (with a valid origin certificate behind it)
- **Performance** — content is served from the nearest Cloudflare data center

> **Note:** Cloudflare Proxy requires the [Cloudflare API](Cloudflare-API) integration to be configured. GoAdmio uses the API to toggle the proxy state — it cannot do this without valid Cloudflare credentials.

---

## What the Page Shows

| Field / Column | Description |
|---|---|
| **Domain** | The domain whose proxy state is being managed |
| **Proxy Status** | Proxied (🟠) or DNS-only (⚪) |
| **Records** | The DNS records affected (A, AAAA, CNAME) |
| **Actions** | Enable or disable the proxy |
| **Search** | Filter the list by domain |

> **Tip:** The page may show per-record proxy state — some records (e.g., mail) must remain DNS-only, while web records (e.g., `www`) can be proxied.

---

## Proxy vs. DNS-Only: When to Use Each

| Record type | Recommended mode | Why |
|---|---|---|
| **Website A/AAAA records** (`example.com`, `www`) | 🟠 Proxied | Caching, DDoS protection, WAF |
| **Mail records** (MX) | ⚪ DNS-only | Cloudflare does not proxy mail |
| **Mail server A record** (`mail.example.com`) | ⚪ DNS-only | Proxying mail breaks SMTP/IMAP |
| **FTP server A record** | ⚪ DNS-only | Proxying FTP breaks transfers |
| **SSH server A record** | ⚪ DNS-only | Proxying SSH breaks access |
| **API subdomains** | 🟠 Proxied (usually) | DDoS protection, but verify client compatibility |
| **CDN subdomains** | 🟠 Proxied | Caching is the point |
| **Verification records** (TXT) | ⚪ DNS-only | TXT records cannot be proxied |
| **DKIM / SPF / DMARC** (TXT) | ⚪ DNS-only | TXT records cannot be proxied |

> **Warning:** Proxying a mail server's A record breaks email delivery. Cloudflare's proxy only handles HTTP/HTTPS — it does not forward SMTP, IMAP, POP3, or other non-web protocols. Always keep mail, FTP, and SSH records DNS-only.

> **Tip:** Cloudflare's proxy is transparent for HTTP/HTTPS — most websites work without any change. Test after enabling to confirm nothing breaks.

---

## How to Enable the Proxy

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Domain API → Cloudflare Proxy**.
3. Locate the domain.
4. Enable the proxy for the relevant records (A, AAAA, CNAME).
5. Click **Save** (or the toggle).

The records are now proxied through Cloudflare. Traffic begins flowing through the Cloudflare edge within seconds.

### Via the Cloudflare API command

GoAdmio's `/go/cloudflare` command can manage proxy state:

```bash
# Add an A record with proxy enabled
/go/cloudflare domain.com adda 203.0.113.10 --proxy on

# Add an A record without proxy
/go/cloudflare domain.com adda 203.0.113.10 --proxy off