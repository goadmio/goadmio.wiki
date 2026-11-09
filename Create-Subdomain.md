# Create Subdomain

This page explains how to create a **subdomain** in GoAdmio. Subdomains let a hosting account serve a separate website or application under a prefix of an existing domain — for example, `blog.example.com` or `shop.example.com`.

Location: **Admin Panel → Domains → Create Subdomain**  
Location (User Panel): **Domains → Create Subdomain**

---

## Overview

A **subdomain** is a domain prefix under an existing domain. If the primary domain is `example.com`, a subdomain might be:

- `blog.example.com`
- `shop.example.com`
- `staging.example.com`
- `client1.example.com`

Each subdomain can have its **own document root** and its own files. This makes subdomains a lightweight way to host multiple sites under one account without creating separate hosting accounts.

> **Note:** A subdomain is not the same as an **addon domain**. A subdomain lives under the account's primary domain; an addon domain is a completely separate domain added to the account. See [Addon Domains](Addon-Domains) for that.

---

## Subdomain vs. Addon Domain vs. Alias

| Feature | Subdomain | Addon Domain | Domain Alias |
|---|---|---|---|
| **Example** | `blog.example.com` | `otherdomain.com` | `alias.com` → `example.com` |
| **Own document root** | ✅ Yes | ✅ Yes | ❌ No (serves the primary site) |
| **Own email** | ⚠️ Sometimes | ✅ Yes | ❌ No |
| **Own DNS zone** | ❌ Part of the primary zone | ✅ Yes | ❌ Points to primary |
| **Typical use** | Sections of a site, staging, sub-apps | Hosting a second domain | Branding, alternate domains |

---

## Prerequisites

Before creating a subdomain:

1. The **primary domain** exists on the account and is active.
2. **DNS is configured** — either an `A` record for `*.example.com` (wildcard) or a specific `A` record for the subdomain. See [DNS Manager](DNS-Manager).
3. The account is **not suspended** (see [Suspend Account](Suspend-Account)).
4. You have **disk space** available for the subdomain's content.

> **Tip:** If a wildcard `*.example.com` A record already exists, most subdomains will work without any DNS change.

---

## Create a Subdomain

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Domains → Create Subdomain**.
3. In **Subdomain**, enter the **prefix** (e.g., `blog`) — only lowercase letters, numbers, and hyphens are allowed.
4. Select the **domain** from the dropdown next to the prefix (e.g., `bedorandsheroq.net`). The full subdomain will be `blog.bedorandsheroq.net`.
5. In **Document Root**, enter the folder name **after** `/www/`. The prefix you typed is copied here automatically; edit it if needed. Example: `blog` → `/www/blog`.
6. Optionally enter a **Redirect Url** (e.g., to forward the subdomain elsewhere).
7. Click **Create**.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Domains → Create Subdomain**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Subdomain** | The subdomain prefix (e.g., `blog`), followed by a dot and the **Domain** dropdown. | Lowercase letters, numbers, and hyphens only. Required. |
| **Domain** | The existing domain under which the subdomain is created. | Populated from the account's domains. |
| **Document Root** | The directory for the subdomain, shown as `/www/` + your input. | Auto-filled from the prefix; editable. Lowercase letters, numbers, and hyphens only. Required. |
| **Redirect Url (Optional)** | A URL to redirect the subdomain to. | Prefixed with `http://` by default. Leave as-is for no redirect. |

> **Tip:** The **Document Root** field is prefilled with the same value as the **Subdomain** prefix as you type — e.g., typing `blog` sets the document root to `/www/blog`. Change it if you want a different folder name.

---

## Existing Subdomains

Below the form, the page lists existing subdomains on the account:

| Column | Description |
|---|---|
| **Subdomain** | The subdomain name (e.g., `blog.example.com`). |
| **Owner** | The account that owns the subdomain. |
| **Created Date** | When the subdomain was created. |

The footer shows how many records exist, e.g., *"Showing 0 of 0 records."*

> **Note:** New subdomains appear in this list after creation. To remove or modify an existing subdomain, use the relevant action (or the corresponding page if available in your version).

---

## After Creating

- **DNS:** Confirm the subdomain resolves. See [DNS Manager](DNS-Manager).
- **SSL:** Install a certificate if you need HTTPS on the subdomain. See [Install Free SSL Certificate](Install-Free-SSL).
- **Files:** Upload the site's files to the document root (e.g., `/www/blog`). See [File Manager](File-Manager).
- **PHP:** Set the PHP version for the subdomain if needed. See [MultiPHP Manager](MultiPHP-Manager).

---

## Via CLI

GoAdmio provides command-line tools for subdomain management. See [Command Reference](Command-Reference) for the current command list.

---

## Related

- [Addon Domains](Addon-Domains)
- [Domain Aliases](Domain-Aliases)
- [DNS Manager](DNS-Manager)
- [Change Document Root](Change-Document-Root)
- [Install Free SSL Certificate](Install-Free-SSL)
- [File Manager](File-Manager)
- [MultiPHP Manager](MultiPHP-Manager)
- [Command Reference](Command-Reference)

---

*Need to script subdomain creation? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*