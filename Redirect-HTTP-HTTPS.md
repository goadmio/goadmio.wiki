# Redirect HTTP to HTTPS

This page lists every domain on the server and lets you force **HTTP → HTTPS** redirection per domain. When enabled, any visitor who requests the site over plain HTTP is automatically redirected to the HTTPS version.

Location: **Admin Panel → Security → Redirect HTTP to HTTPS**  
Location (User Panel): **Security → Redirect HTTP to HTTPS**

---

## Overview

**Redirect HTTP to HTTPS** ensures that all traffic to a domain is served over a secure connection. When the redirect is enabled for a domain:

- Visitors who open `http://example.com` are automatically sent to `https://example.com`.
- Search engines index only the secure version of the site.
- Mixed-content warnings are avoided.
- Cookies and credentials are never sent over plain HTTP.

> **Important:** The redirect only works if the domain has a **valid SSL certificate** installed. See [Install Free SSL Certificate](Install-Free-SSL) or [Check SSL Certificate](Check-SSL-Certificate) first.

---

## What the Page Shows

The table lists every domain with:

| Column | Description |
|---|---|
| **Domain** | The domain name. Clicking it opens the live HTTPS site in a new tab. Click the header to sort alphabetically. |
| **Redirect toggle** | A checkbox toggle. **Checked** = HTTP is redirected to HTTPS. **Unchecked** = HTTP is served normally (no redirect). |

**Example rows:**

| Domain | Redirect |
|---|---|
| `bedorandsheroq.net` | ☐ |
| `download.goadmio.com` | ☐ |
| `emamazoz.com` | ☐ |
| `gateway.com.eg` | ☐ |

The footer shows how many records exist, e.g., *"Showing 16 of 16 records."*

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a domain name.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Enable HTTP → HTTPS Redirect

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Security → Redirect HTTP to HTTPS**.
3. Locate the domain in the list (use **Search** if needed).
4. In the **Redirect** column, click the toggle to turn it **on**.

The change is applied immediately. The domain's web configuration is updated so that HTTP requests are redirected to HTTPS.

> **Note:** The toggle saves via AJAX — there is no Save button. The redirect takes effect as soon as the toggle is clicked.

---

## Disable HTTP → HTTPS Redirect

1. Open **Security → Redirect HTTP to HTTPS**.
2. Locate the domain.
3. In the **Redirect** column, click the toggle to turn it **off**.

HTTP requests to the domain are served normally again.

> **Tip:** Disable the redirect temporarily if you need to debug an SSL issue — for example, while reissuing a certificate.

---

## Prerequisites

Before enabling the redirect for a domain:

1. **A valid SSL certificate is installed** — see [Check SSL Certificate](Check-SSL-Certificate). Without a valid certificate, the redirect breaks the site with an SSL error.
2. **The domain resolves to the server** — see [DNS Manager](DNS-Manager).
3. **The web server is running** — see [Service Status](Service-Status).

> **Warning:** If you enable the redirect for a domain that has **no certificate** or an **expired certificate**, visitors will see a browser security warning and may not be able to reach the site at all. Always verify the certificate first.

---

## How It Works

When the redirect is enabled for a domain, GoAdmio updates the domain's web server configuration to include a redirect rule — typically in the domain's `.htaccess` file or virtual host configuration:
