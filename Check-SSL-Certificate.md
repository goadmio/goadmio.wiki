# Check SSL Certificate

This page lists every domain on the server with its **SSL certificate expiry date** and provides a **Renew** action to reissue the certificate before it expires.

Location: **Admin Panel → Security → Check SSL Certificate**  
Location (User Panel): **Security → Check SSL Certificate**

---

## Overview

**Check SSL Certificate** shows the current status of the SSL certificate for each domain. For each domain, the page displays:

- The **domain name** (linked to the live HTTPS site)
- The certificate's **expiry date**, with the number of days remaining (or the number of days since expiry if negative)
- A **Renew** action to reissue the certificate (where applicable)

Use this page to:

- Monitor SSL certificate expiry across all domains
- Renew certificates before they lapse
- Spot domains with **no certificate** (shown as `-`) or **expired certificates** (negative days)

> **Tip:** Let's Encrypt certificates expire after 90 days. Renewing a few days before expiry avoids downtime and browser warnings.

---

## What the Page Shows

The table lists each domain with:

| Column | Description |
|---|---|
| **Domain** | The domain name. Clicking it opens the live HTTPS site in a new tab. Click the header to sort alphabetically. |
| **Expiry Date** | The certificate's expiration date, followed by the number of days remaining — e.g., `Wed 23 Dec 2026 (44 Days)`. A negative value means the certificate has **already expired** — e.g., `Thu 29 Oct 2026 (-12 Days)`. A dash (`-`) means **no certificate** is installed or detected. Click the header to sort by expiry. |
| **Action** | A **Renew** link to reissue the certificate for that domain, where available. Some domains do not show a Renew link. |

**Example rows:**

| Domain | Expiry Date | Action |
|---|---|---|
| `bedorandsheroq.net` | Wed 23 Dec 2026 (44 Days) | Renew |
| `gateway.com.eg` | Mon 25 Jan 2027 (77 Days) | Renew |
| `smtp.gopanel.org` | Thu 29 Oct 2026 (-12 Days) | Renew |
| `smtp.com` | — | *(no action)* |
| `vbzoom.com` | — | *(no action)* |
| `w75.net` | Fri 29 Jan 2027 (81 Days) | *(no action)* |

> **Note:** The **Expiry Date** shows both the exact date and the number of days remaining. A **negative number** (e.g., `-12 Days`) means the certificate has expired and the site is currently serving an invalid certificate.

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a domain name.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Sort

Click a column header to sort:

| Header | Sorts by |
|---|---|
| **Domain** | Domain name (alphabetical) |
| **Expiry Date** | Certificate expiry date (ascending — soonest to expire first) |

---

## Renew a Certificate

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Security → Check SSL Certificate**.
3. Locate the domain in the list.
4. Click **Renew** on the right of the row.

GoAdmio reissues the certificate for that domain (typically via Let's Encrypt). When the renewal completes, the **Expiry Date** column updates with the new date.

> **Tip:** Renew certificates **before** they expire. Let's Encrypt certificates are valid for 90 days, so renewing at around 30 days remaining is safe.

> **Note:** Some domains do **not** show a Renew link — for example, domains with no certificate installed, or domains whose certificate is managed outside GoAdmio. To install a certificate for those domains, use [Install Free SSL Certificate](Install-Free-SSL) or [Install Paid SSL Certificate](Install-Paid-SSL).

---

## What the Expiry Values Mean

| Value | Meaning |
|---|---|
| **Positive days** (e.g., `(44 Days)`) | Certificate is valid for that many more days. |
| **Negative days** (e.g., `(-12 Days)`) | Certificate has **expired** that many days ago. The site is serving an invalid certificate — renew immediately. |
| **`-` (dash)** | No certificate is installed or detected for that domain. |

> **Warning:** An expired certificate causes browsers to show a security warning and may block visitors. If any domain shows negative days, renew it as soon as possible.

---

## Why Some Domains Have No Renew Link

A domain may not show a **Renew** action when:

- **No certificate is installed** — use [Install Free SSL Certificate](Install-Free-SSL) to install one.
- **The certificate is managed manually** — renew it through the provider or the server shell.
- **The domain is not served by GoAdmio's web server** — for example, a domain used only for mail.

> **Tip:** If you want automatic renewal for a domain, use Let's Encrypt via [Install Free SSL Certificate](Install-Free-SSL). GoAdmio can auto-renew Let's Encrypt certificates before they expire.

---

## Related

- [Install Free SSL Certificate](Install-Free-SSL) — issue a Let's Encrypt certificate
- [Install Paid SSL Certificate](Install-Paid-SSL) — install a purchased certificate
- [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS) — force HTTPS for a domain
- [DNS Manager](DNS-Manager) — DNS records for the domain
- [Service Status](Service-Status) — confirm the web server is running
- [Command Reference](Command-Reference)

---

*Need to script certificate checks? See the [Command Reference](Command-Reference) — `/go/checkssl` checks the SSL status of domains.*