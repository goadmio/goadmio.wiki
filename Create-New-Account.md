# Create New Account

This page explains how to create a new hosting account in GoAdmio. When you create an account, you define its **domain**, **username**, **password**, **expiry**, **PHP version**, and **resource limits** (via a package or custom values).

Location: **Admin Panel → Accounts & Plans → Create New Account**

---

## Overview

Creating an account provisions a new hosting environment: a system user, home directory, document root, DNS records (where applicable), email, databases, and FTP — all bounded by the limits you set.

You can:

- Assign a **package** to apply standard limits, or
- Use a **custom** package and set individual limits
- Choose the **PHP version** for the account
- Set an **expiry date** for the account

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
| **Domain** | The primary domain for the account (e.g., `example.com`). Required. |
| **Username** | The system username for the account. Must be unique on the server. |
| **Password** | The account's password. Use **Generate Password** to create a strong one. |
| **Email** | Contact email for the account owner. Used for notifications and password recovery. |
| **Expires On** | The date the account expires. Example: `09/11/2027`. |
| **PHP Version** | The PHP version assigned to the account. Options shown: **PHP 7.4**, **PHP 8.5**, or **Install Another Version**. |

### PHP Version

- **PHP 7.4** — legacy version; use only if the site requires it.
- **PHP 8.5** — current version; recommended for new accounts.
- **Install Another Version** — install an additional PHP version if the required one is not yet available. See [PHP Manager](PHP-Manager) and [MultiPHP Manager](MultiPHP-Manager).

> **Tip:** You can change the PHP version later per account or per domain. See [MultiPHP Manager](MultiPHP-Manager).

---

## Package Information

The **Package Name** dropdown selects the package that defines the account's limits.

- Choosing a package (e.g., **Default Package**) applies that package's limits.
- Choosing **Custom** lets you set the limits manually in the fields below.

| Field | Description |
|---|---|
| **Package Name** | The package to apply (e.g., `Default Package`, or `Custom`). |
| **Disk Space** | Disk space limit in **MB**. |
| **Bandwidth Limit** | Monthly bandwidth limit in **MB**. |
| **Inode Limit** | Maximum number of files (**inodes**). |
| **Max FTP Accounts** | Maximum FTP accounts. |
| **Max Email Accounts** | Maximum email accounts. |
| **Max SQL Databases** | Maximum MySQL databases. |
| **Max Sub Domains** | Maximum subdomains. |
| **Max Alias Domains** | Maximum alias (parked) domains. |
| **Max Addon Domains** | Maximum addon domains. |

> **Note:** When a package is selected, these fields reflect the package's limits. To override them for this account only, choose **Custom** or edit the fields directly (depending on your version). A value of `0` **disables** the resource — it is not the same as **Unlimited**. Some fields may have an **Unlimited** checkbox.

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

> **Important:** In the example above, **Disk Space**, **Bandwidth**, and **Inode Limit** are `0`. Depending on your GoAdmio version, `0` may mean *unlimited* or *no allowance*. Verify against your package settings before creating the account — see [Add/Modify Packages](Add-Modify-Packages).

---

## Create the Account

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Accounts & Plans → Create New Account**.
3. Fill in the **Domain Information**:
   - Enter the **Domain**.
   - Enter or accept the **Username**.
   - Enter a **Password** or click **Generate Password**.
   - Enter the **Email** address.
   - Set **Expires On** (e.g., `09/11/2027`).
   - Select a **PHP Version** (`PHP 7.4`, `PHP 8.5`, or **Install Another Version**).
4. Fill in the **Package Information**:
   - Select a **Package Name**, or choose **Custom** and enter limits.
   - Adjust individual limits if needed.
5. Review all values.
6. Click **Create**.

The account is provisioned and appears in [List Accounts](List-Accounts). You can then modify it via [Modify Account](Modify-Account) or hand credentials to the account owner for the **User Panel**.

---

## After Creation

- **DNS:** Point the domain to the server. See [DNS Manager](DNS-Manager) and [Nameservers](Nameservers).
- **SSL:** Install a certificate for the domain. See [Install Free SSL Certificate](Install-Free-SSL).
- **Email:** Set up email accounts. See [Email Accounts](Email-Accounts).
- **PHP:** Adjust the PHP version if needed. See [MultiPHP Manager](MultiPHP-Manager).

---

## Field Notes

### Expires On
The account expiry date. The format shown is `MM/DD/YYYY` (e.g., `09/11/2027`). Ensure your server's date/locale settings match your intended format — see [Server Time](Server-Time).

### Username
Usually derived from the domain but must be a valid system username (lowercase, no spaces). If the domain contains hyphens or dots, GoAdmio may sanitize the suggested username.

### Password
Use **Generate Password** for a strong random password. Store it securely — the account owner will need it for the User Panel, FTP, and email.

### PHP Version
Available versions depend on what is installed on the server. Use **Install Another Version** if the required version is missing, then select it. See [PHP Manager](PHP-Manager).

---

## Related

- [Add/Modify Packages](Add-Modify-Packages)
- [Modify Account](Modify-Account)
- [List Accounts](List-Accounts)
- [Suspend Account](Suspend-Account)
- [Terminate Accounts](Terminate-Accounts)
- [Change Primary Domain](Change-Primary-Domain)
- [MultiPHP Manager](MultiPHP-Manager)
- [DNS Manager](DNS-Manager)
- [Install Free SSL Certificate](Install-Free-SSL)
- [Command Reference](Command-Reference)

---

*Need to script account creation? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*