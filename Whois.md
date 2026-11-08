# Whois

This page explains the **Whois** tool in GoAdmio. It lets you look up public registration information for any domain name — registrant details, registrar, creation and expiry dates, nameservers, and status.

Location: **Admin Panel → DNS Tools → Whois**  
Location (User Panel): **DNS Tools → Whois**

---

## Overview

**Whois** (pronounced "who is") is the public directory of domain name registrations. For any registered domain, it returns administrative and technical details such as:

- **Who owns it** (registrant name and organization, when not privacy-protected)
- **Who registered it** (the registrar)
- **When it was created, updated, and when it expires**
- **Which nameservers** it uses
- **Its current status** (active, clientTransferProhibited, etc.)

The **Whois** page in GoAdmio provides a simple lookup form. Enter any domain and it queries the appropriate Whois/RDAP service, displaying the results in a readable view.

> **Note:** Whois is a **lookup** tool, not a management tool. It does not modify the domain — it only reads public registration data. For DNS record management, see [DNS Manager](DNS-Manager). For domain registration and renewal, use your registrar.

---

## What the Page Shows

| Field / Element | Description |
|---|---|
| **Domain** | The domain name to look up (e.g., `example.com`) |
| **Search** | Run the Whois query |
| **Results** | The registration record returned by the Whois/RDAP service |

### Typical Whois Record Fields

| Field | Description |
|---|---|
| **Domain Name** | The queried domain |
| **Registrar** | The company where the domain is registered (e.g., `Namecheap`, `GoDaddy`) |
| **Registrar IANA ID** | The registrar's official IANA identifier |
| **Creation Date** | When the domain was first registered |
| **Updated Date** | When the registration record was last changed |
| **Expiry Date** | When the registration expires |
| **Domain Status** | EPP status codes (e.g., `clientTransferProhibited`, `active`) |
| **Registrant** | The domain owner — often hidden behind privacy protection |
| **Registrant Country** | The owner's country (when available) |
| **Admin / Tech Contact** | Administrative and technical contacts |
| **Name Servers** | The DNS servers the domain points to |
| **DNSSEC** | Whether DNSSEC is signed |
| **Whois Server** | The registry or registrar server that answered the query |

> **Tip:** The exact fields returned depend on the domain's TLD (e.g., `.com`, `.org`, `.eg`) and the registrar's policies. Some TLDs return extensive data; others return very little.

---

## How to Look Up a Domain

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **DNS Tools → Whois**.
3. Enter the **domain name** (e.g., `example.com`).
4. Click **Search** (or **Lookup**).

The registration record is displayed. Scroll through the results to find the fields you need.

---

## Understanding Whois Results

### Privacy Protection

Most modern registrars enable **privacy protection** by default for individuals. When active, the registrant's name, address, phone, and email are replaced with the registrar's privacy service details.

| Situation | What you see |
|---|---|
| **Privacy protection active** | Registrar's privacy service contact (e.g., `owner1234@example.com.whoisprivacyservice.org`) |
| **Privacy protection inactive** | The registrant's actual details |
| **Business / legal entity** | Often shows real organization details, even with privacy enabled |

> **Note:** Privacy protection is standard practice, not a sign of a suspicious domain. To contact the owner, email the privacy service address — the registrar forwards the message to the real owner.

### Domain Status Codes

| Status | Meaning |
|---|---|
| **active** | Normal, working domain |
| **clientTransferProhibited** | Transfer lock enabled — protects against unauthorized transfers |
| **clientUpdateProhibited** | Updates locked — often set during transfer or dispute |
| **clientHold** | Domain is suspended — often for non-payment or legal issues |
| **serverHold** | Registry-level suspension |
| **pendingDelete** | Domain is about to be deleted |
| **redemptionPeriod** | Domain has expired and can be restored by the owner |

> **Tip:** A `clientHold` or `serverHold` status means the domain is not resolving. If a customer's site is down, check this status first — the problem may be at the registrar, not on your server.

### Dates

| Date | What it means |
|---|---|
| **Creation Date** | The domain's age — older domains often have better SEO and reputation |
| **Updated Date** | The last time the record changed (not necessarily the website content) |
| **Expiry Date** | When the registration lapses — **critical** for SSL and email |

> **Warning:** An **expired domain** cannot renew its SSL certificate and may stop resolving. Check the expiry date when a site shows unexplained outages. See [Check SSL Certificate](Check-SSL-Certificate) and [DNS Manager](DNS-Manager).

### Name Servers

The nameservers listed tell you **where the DNS is managed**:

| Nameserver pattern | DNS managed by |
|---|---|
| `ns1.yourhost.com`, `ns2.yourhost.com` | Your hosting provider |
| `*.ns.cloudflare.com` | Cloudflare |
| `ns1.yourregistrar.com` | The registrar's default DNS |
| `*.awsdns-*.com` | Amazon Route 53 |

> **Tip:** If a customer's DNS is not pointing to your server, their site will not resolve to GoAdmio — regardless of what is configured in [DNS Manager](DNS-Manager).

---

## When to Use Whois

| Scenario | Why Whois helps |
|---|---|
| **A customer's site is not resolving** | Check the domain's status and nameservers — the problem may be at the registrar, not on your server |
| **You need to contact a domain owner** | Find the registrar or privacy service email |
| **You are investigating abuse** | Identify the registrar and registrant country (if public) |
| **You are checking domain age** | Older domains are often more trustworthy for email and SEO |
| **A customer asks about renewal** | Confirm the expiry date and registrar |
| **You are auditing a domain portfolio** | Verify registrars and expiry dates across domains |

> **Note:** Whois is **not** a replacement for a DNS lookup tool. To check where a domain currently points, use [Track DNS](Track-DNS) or `dig`. Whois tells you who owns the domain and where its DNS is delegated; DNS lookup tells you the actual records.

---

## Via CLI

You can also query Whois from the shell:

```bash
# Basic whois lookup
whois example.com

# Query a specific whois server
whois -h whois.verisign-grs.com example.com

# Extract specific fields
whois example.com | grep -iE "registrar:|creation date:|expiry date:|name server:"