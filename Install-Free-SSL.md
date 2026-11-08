# Install Free SSL Certificate

This page explains how to install a **free SSL certificate** in GoAdmio using **Let's Encrypt**. You can issue a certificate for a **single domain** or for **all domains** on the server in one operation.

Location: **Admin Panel → Security → Install Free SSL Certificate**  
Location (User Panel): **Security → Install Free SSL Certificate**

---

## Overview

GoAdmio uses **Let's Encrypt** to issue free, trusted SSL/TLS certificates. Once installed, a certificate enables **HTTPS** for the domain and is trusted by all modern browsers — no paid certificate required.

You can install a certificate:

- **Per domain** — issue and install for one domain at a time
- **For all domains** — issue and install for every domain on the server in one run

> **Note:** Let's Encrypt certificates are valid for **90 days** and renew automatically where auto-renewal is enabled. See [Check SSL Certificate](Check-SSL-Certificate) to verify status.

---

## Prerequisites

Before installing a certificate:

1. The **domain resolves to the server** — an `A`/`AAAA` record must point at this server. See [DNS Manager](DNS-Manager).
2. **Port 80 (HTTP) is reachable** — Let's Encrypt validates domain ownership over HTTP by default.
3. The **web server is running** — see [Service Status](Service-Status).
4. No **conflicting redirect** blocks the validation path (e.g., a forced HTTPS redirect before a cert exists).

> **Tip:** If validation fails, check DNS first (`/go/checkssl`, [Track DNS](Track-DNS)) before retrying. A domain that doesn't resolve to this server cannot be validated.

---

## Install for a Single Domain

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Security → Install Free SSL Certificate**.
3. In **Domain**, enter or select the domain — e.g., `bedorandsheroq.net`.
4. In **Type**, select **Let's Encrypt**.
5. Click **Install** / **Issue**.

GoAdmio requests the certificate, validates the domain, and installs it. On success, the site is served over HTTPS.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Security → Install Free SSL Certificate**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## Install for All Domains

To issue and install certificates for **every domain** on the server:

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Security → Install Free SSL Certificate**.
3. Choose the **All Domains** option (or run the bulk install action).
4. In **Type**, select **Let's Encrypt**.
5. Confirm and start the installation.

> **Warning:** Bulk issuance sends many validation requests at once. If DNS or the resolver is slow, some domains may fail validation — re-run for the failed ones, or reset the resolver first (see [Resolver Configuration](Resolver-Configuration)).

---

## Form Fields

| Field | Description |
|---|---|
| **Domain** | The domain to issue the certificate for (e.g., `bedorandsheroq.net`). |
| **Type** | The certificate authority / type. Select **Let's Encrypt** for a free certificate. |

> **Tip:** If your GoAdmio version offers additional types (e.g., a paid/imported certificate), those are handled on the [Install Paid SSL Certificate](Install-Paid-SSL) page. This page covers **Let's Encrypt** only.

---

## After Installation

- **Verify the certificate** — see [Check SSL Certificate](Check-SSL-Certificate) (`/go/checkssl`).
- **Force HTTPS** — redirect all HTTP traffic to HTTPS. See [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS).
- **Check the site** — open `https://yourdomain.com` and confirm the padlock and a valid certificate.
- **Wildcard / subdomains** — issue separately for subdomains or addon domains as needed. See [Create Subdomain](Create-Subdomain) and [Addon Domains](Addon-Domains).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Validation fails | DNS not pointing to this server | Check [DNS Manager](DNS-Manager) / [Track DNS](Track-DNS) |
| Validation fails | Port 80 blocked or redirecting | Allow HTTP validation; temporarily disable forced HTTPS |
| Slow / intermittent failures | DNS resolver slow or rate-limited | Reset resolver — see [Resolver Configuration](Resolver-Configuration) |
| Certificate not active after install | Web server not reloaded | Rebuild config — see [Rebuild Web Config](Rebuild-Config) |

> **Tip:** Let's Encrypt rate-limits repeated failed requests. Fix the underlying DNS/HTTP issue before retrying, rather than re-running repeatedly.

---

## Related

- [Check SSL Certificate](Check-SSL-Certificate)
- [Install Paid SSL Certificate](Install-Paid-SSL)
- [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS)
- [DNS Manager](DNS-Manager)
- [Resolver Configuration](Resolver-Configuration)
- [Rebuild Web Config](Rebuild-Config)
- [Command Reference](Command-Reference)

---

*Need to script SSL installation? See the [Command Reference](Command-Reference) — `/go/ssl` for install and `/go/checkssl` for status.*