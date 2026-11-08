# Addon Domains

This page explains how to add an **addon domain** to a hosting account in GoAdmio. An addon domain is a separate, fully functional domain hosted under the same account — with its own document root, files, email, and (optionally) SSL — without creating a new hosting account.

Location: **Admin Panel → Domains → Addon Domains**  
Location (User Panel): **Domains → Addon Domains**

---

## Overview

An **addon domain** lets one hosting account serve multiple distinct domains. For example, an account whose primary domain is `example.com` could also host `myothersite.com` as an addon domain.

Each addon domain typically gets:

- Its **own document root** (separate directory)
- Its **own files** and applications
- Its **own email** (where enabled)
- Its **own SSL certificate** (where enabled)

This makes addon domains a convenient way to host several unrelated sites under one account.

> **Note:** An addon domain is **not** the same as a **subdomain** or a **domain alias**. See the comparison below.

---

## Addon Domain vs. Subdomain vs. Alias

| Feature | Subdomain | Addon Domain | Domain Alias |
|---|---|---|---|
| **Example** | `blog.example.com` | `otherdomain.com` | `alias.com` → `example.com` |
| **Own document root** | ✅ Yes | ✅ Yes | ❌ No (serves the primary site) |
| **Own email** | ⚠️ Sometimes | ✅ Yes | ❌ No |
| **Own DNS zone** | ❌ Part of the primary zone | ✅ Yes | ❌ Points to primary |
| **Typical use** | Sections of a site, staging, sub-apps | Hosting a second domain | Branding, alternate domains |

---

## Prerequisites

Before adding an addon domain:

1. The **primary account** exists and is active.
2. The **addon domain's DNS** points to the server — either via the account's nameservers or an `A` record. See [DNS Manager](DNS-Manager) and [Nameservers](Nameservers).
3. The **account is not suspended** — see [Suspend Account](Suspend-Account).
4. The account's package allows addon domains (**Max Addon Domains** > `0`). See [Add/Modify Packages](Add-Modify-Packages).
5. You have **disk space** available for the addon domain's content.

> **Tip:** If **Max Addon Domains** is `0` on the account's package, the Addon Domains form will reject the request. Raise the limit first.

---

## Add an Addon Domain

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Domains → Addon Domains**.
3. Select the **account** (primary domain) under which the addon domain will be created — for example, `bedorandsheroq.net`.
4. Enter the **addon domain** you want to host (e.g., `myothersite.com`).
5. Optionally enter a **Password** for the addon domain's associated system user or email (see *Password field* below).
6. Choose the **document root** for the addon domain (default or custom).
7. Optionally configure **SSL**, **PHP version**, and **email**.
8. Click **Add** / **Create**.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Domains → Addon Domains**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## Form Fields

| Field | Description |
|---|---|
| **Account / Primary Domain** | The account under which the addon domain is being added (e.g., `bedorandsheroq.net`). |
| **Addon Domain** | The new domain to host (e.g., `myothersite.com`). |
| **Password (Optional)** | An optional password associated with the addon domain's system user or email account. Leave blank to auto-generate or skip. |

### Password field

The **Password (Optional)** field lets you set a password for the user or email tied to the addon domain. If left blank, GoAdmio may generate one automatically or leave it unset, depending on your version.

> **Tip:** If you plan to give the addon domain its own FTP or email access, set a password here. Otherwise, you can leave it blank and configure access later — see [FTP Accounts](FTP-Accounts) and [Email Accounts](Email-Accounts).

---

## What Happens on Creation

When the addon domain is added, GoAdmio typically:

- Creates a **document root** directory for the addon domain
- Adds a **DNS zone** (where DNS is managed locally)
- Configures the **web server** vhost for the new domain
- Optionally provisions **email** and **SSL** (if configured)
- Increments the account's **addon domain count**

Verify the result by visiting the domain after DNS propagation, or check [DNS Manager](DNS-Manager) and [Apache Configuration](Apache-Configuration).

---

## After Adding

- **DNS:** Confirm the addon domain resolves to the server. See [DNS Manager](DNS-Manager).
- **SSL:** Install a certificate for the addon domain. See [Install Free SSL Certificate](Install-Free-SSL).
- **Email:** Create mailboxes for the addon domain. See [Email Accounts](Email-Accounts).
- **PHP:** Set the PHP version for the addon domain. See [MultiPHP Manager](MultiPHP-Manager).
- **Document root:** Adjust if needed. See [Change Document Root](Change-Document-Root).

---

## Related

- [Create Subdomain](Create-Subdomain)
- [Domain Aliases](Domain-Aliases)
- [DNS Manager](DNS-Manager)
- [Change Document Root](Change-Document-Root)
- [Install Free SSL Certificate](Install-Free-SSL)
- [Email Accounts](Email-Accounts)
- [Add/Modify Packages](Add-Modify-Packages)
- [Command Reference](Command-Reference)

---

*Need to script addon domain creation? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*