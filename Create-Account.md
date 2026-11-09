# Create Account

This page explains how to create a new hosting account in GoAdmio. When you create an account, you define its **domain**, **username**, **password**, **expiry**, **PHP version**, **package/resource limits**, and optional **skeleton files** and **SSL** settings.

Location: **Admin Panel → Accounts & Plans → Create Account**

---

## Overview

Creating an account provisions a new hosting environment: a system user, home directory, document root, DNS records (where applicable), email, databases, and FTP — all bounded by the limits you set.

You can:

- Assign a **package** to apply standard limits, or
- Override individual resource limits per account
- Choose the **PHP version** for the account
- Set an **expiry date**
- Optionally copy **skeleton files** to the home directory
- Optionally **install SSL** and **redirect HTTP to HTTPS**

> **Note:** Account creation is an **Admin Panel** action. Account owners cannot create new accounts from the User Panel. For reseller-level account creation, see [Create Reseller Account](Create-Reseller-Account).

---

## Before You Begin

Make sure you have:

1. A **domain** that will serve as the account's primary domain.
2. A **username** (system username) — must be valid and not already in use.
3. A **password** for the account (or generate one).
4. An **email address** for the account owner.
5. A **package** selected (or custom limits ready).
6. DNS pointed appropriately if the domain should resolve immediately — see [DNS Manager](DNS-Manager).

---

## Domain Information

| Field | Description |
|---|---|
| **Domain** | The primary domain for the account (e.g., `example.com`). Required. Must be a valid domain name. |
| **Username** | The system username for the account. Auto-generated from the domain when you leave the Domain field; you can edit it. Max 32 characters. Required. |
| **Password** | The account's password. Use **Generate Password** to create a strong one. Required. |
| **Email** | Contact email for the account owner. Used for notifications and password recovery. Optional but recommended. |
| **Expires On** | The date the account expires (format `MM/DD/YYYY`, e.g., `09/11/2027`). Required. |
| **PHP Version** | The PHP version assigned to the account. Options: **PHP 7.4**, **PHP 8.5** (default), or **Install Another Version**. |

### Username

The **Username** is auto-generated from the **Domain** when you leave the field. You can edit it afterward. It must be a valid system username — lowercase, no spaces, and not already in use on the server.

### Password

Use **Generate Password** to create a strong random password. Store it securely — the account owner will need it for the User Panel, FTP, and email.

### Email

The contact address for the account owner. Optional, but strongly recommended — it is used for expiry notices, password recovery, and admin alerts.

### Expires On

The account expiry date in `MM/DD/YYYY` format. Ensure your server's date/locale settings match your intended format — see [Server Time](Server-Time).

### PHP Version

- **PHP 7.4** — legacy version; use only if the site requires it.
- **PHP 8.5** — current version; selected by default. Recommended for new accounts.
- **Install Another Version** — opens the [PHP Manager](PHP-Manager) to install an additional PHP version if the required one is not yet available.

> **Tip:** You can change the PHP version later per account or per domain. See [MultiPHP Manager](MultiPHP-Manager).

---

## Package Information

The **Package Name** dropdown selects the package that defines the account's limits. Choosing a package fills in the limit fields below automatically.

| Field | Description |
|---|---|
| **Package Name** | The package to apply (e.g., `Default Package`, or a custom package such as `10GB`). |
| **Disk Space** | Disk space limit in **MB**. |
| **Bandwidth Limit** | Monthly bandwidth limit in **MB**. |
| **Inode Limit** | Maximum number of files (**inodes**). |
| **Max FTP Accounts** | Maximum FTP accounts. |
| **Max Email Accounts** | Maximum email accounts. |
| **Max SQL Databases** | Maximum MySQL databases. |
| **Max Sub Domains** | Maximum subdomains. |
| **Max Alias Domains** | Maximum alias (parked) domains. |
| **Max Addon Domains** | Maximum addon domains. |

**Example default values:**

| Field | Example Value |
|---|---|
| Package Name | `Default Package` |
| Disk Space | `0` MB |
| Bandwidth Limit | `0` MB |
| Inode Limit | `0` Files |
| Max FTP Accounts | `100` |
| Max Email Accounts | `100` |
| Max SQL Databases | `100` |
| Max Sub Domains | `100` |
| Max Alias Domains | `1` |
| Max Addon Domains | `0` |

> **Important:** In the example above, **Disk Space**, **Bandwidth**, and **Inode Limit** are `0`. Depending on your GoAdmio version and package settings, `0` may mean *unlimited* or *no allowance*. Verify against the selected package before creating the account — see [Add/Modify Packages](Add-Modify-Packages).

---

## Options

| Option | Default | What it does |
|---|---|---|
| **Copy Skeleton Files to Home** | ⬜ Off | Copies the account's **skeleton directory** contents into the new home directory. Useful for deploying a standard set of starter files. See [Skeleton Directory](Skeleton-Directory). |
| **Install SSL Certificate** | ✅ On | Issues and installs a free SSL certificate for the domain (typically Let's Encrypt). See [Install Free SSL Certificate](Install-Free-SSL). |
| **Redirect HTTP to HTTPS** | ✅ On | Forces all HTTP traffic to HTTPS once the certificate is installed. See [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS). |

> **Tip:** Leave **Install SSL Certificate** and **Redirect HTTP to HTTPS** on for new sites — they give you HTTPS out of the box. Turn them off if DNS is not yet pointed at the server (SSL issuance will fail) or if you plan to install a paid certificate instead.

> **Warning:** **Redirect HTTP to HTTPS** only works once a valid certificate is installed. If SSL issuance fails, the redirect may break the site with an SSL error until the certificate is fixed.

---

## Create the Account

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Accounts & Plans → Create Account**.
3. Fill in the **Domain Information**:
   - Enter the **Domain**.
   - Confirm or edit the auto-generated **Username**.
   - Enter a **Password** or click **Generate Password**.
   - Enter the **Email** address.
   - Set **Expires On**.
   - Select a **PHP Version**.
4. Fill in the **Package Information**:
   - Select a **Package Name**, or adjust limits manually.
5. Tick or untick the **options** (**Copy Skeleton Files**, **Install SSL Certificate**, **Redirect HTTP to HTTPS**).
6. Review all values.
7. Click **Create**.

The account is provisioned and appears in [List Accounts](List-Accounts). You can then modify it via [Modify Account](Modify-Account) or hand credentials to the account owner for the **User Panel**.

---

## After Creation

- **DNS:** Point the domain to the server. See [DNS Manager](DNS-Manager) and [Nameservers](Nameservers).
- **SSL:** If SSL was not installed at creation, install it now. See [Install Free SSL Certificate](Install-Free-SSL).
- **Email:** Set up email accounts. See [Email Accounts](Email-Accounts).
- **PHP:** Adjust the PHP version if needed. See [MultiPHP Manager](MultiPHP-Manager).

---

## Related

- [Add/Modify Packages](Add-Modify-Packages)
- [Modify Account](Modify-Account)
- [List Accounts](List-Accounts)
- [Suspend Account](Suspend-Account)
- [Terminate Accounts](Terminate-Accounts)
- [Change Primary Domain](Change-Primary-Domain)
- [MultiPHP Manager](MultiPHP-Manager)
- [PHP Manager](PHP-Manager)
- [Skeleton Directory](Skeleton-Directory)
- [Install Free SSL Certificate](Install-Free-SSL)
- [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS)
- [DNS Manager](DNS-Manager)
- [Command Reference](Command-Reference)

---

*Need to script account creation? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*