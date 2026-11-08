# Modify Account

This page explains how to modify an existing hosting account in GoAdmio. From the account list you can open any account and adjust its **package**, **primary domain**, **username**, and **per-account resource limits**.

Location: **Admin Panel → Accounts & Plans → Modify Account**

---

## Overview

**Modify Account** lets an administrator change the settings of an existing hosting account without terminating or recreating it. You can:

- Change the **package** assigned to the account (or use a **Custom** package)
- Change the **primary domain**
- Change the **username**
- Override individual **resource limits** (disk space, bandwidth, inodes, and feature caps)

> **Note:** Changes take effect immediately. Lowering a limit below current usage can push the account over quota — see [Show Accounts Over Quota](Accounts-Over-Quota).

---

## Account List

The Modify Account screen opens with a searchable list of all accounts on the server.

| Column | Description |
|---|---|
| **Domain** | The account's primary domain. |
| **Username** | The account's system username. |
| **Disk Usage** | Current disk usage / limit (e.g., `31.07 MB / Unlimited`). |
| **Bandwidth Usage** | Current bandwidth usage / limit (e.g., `12.55 MB / Unlimited`). |
| **Created Date** | When the account was created. |
| **Modify** | Opens the account's settings for editing. |

Use the **Search** box to filter the list by domain or username.

**Example rows:**

| Domain | Username | Disk Usage | Bandwidth Usage | Created Date |
|---|---|---|---|---|
| `bedorandsheroq.net` | `bedorandsheroq.net` | 31.07 MB / Unlimited | 12.55 MB / Unlimited | Mon 29 May 2023 6:37 am |
| `download.goadmio.com` | `download.goadmio.com` | 585.94 MB / Unlimited | 5 MB / Unlimited | Thu 22 Oct 2026 2:10 am |
| `download.gopanel.org` | `download.gopanel.org` | 570.36 MB / Unlimited | 1.25 MB / Unlimited | Fri 31 Jul 2026 5:50 pm |

Click **Modify** next to a domain to open its settings.

---

## Modify Account Form

After clicking **Modify**, the account's settings are shown. The fields are:

| Field | Description |
|---|---|
| **Package** | The package assigned to the account. Select **Custom** to set individual limits. |
| **Primary Domain** | The account's main domain. Click **Change Primary Domain** to edit. |
| **Username** | The account's system username. Click **Change Username** to edit. |
| **Disk Space** | Disk space limit in MB, or **Unlimited**. |
| **Bandwidth Limit** | Monthly bandwidth limit in MB, or **Unlimited**. |
| **Inode Limit** | Maximum number of files (inodes), or **Unlimited**. |
| **Max FTP Accounts** | Maximum FTP accounts, or **Unlimited**. |
| **Max Email Accounts** | Maximum email accounts, or **Unlimited**. |
| **Max SQL Databases** | Maximum MySQL databases, or **Unlimited**. |
| **Max Sub Domains** | Maximum subdomains, or **Unlimited**. |
| **Max Alias Domains** | Maximum alias (parked) domains. Default `0`. |
| **Max Addon Domains** | Maximum addon domains. Default `0`. |

Each numeric field has an **Unlimited** checkbox — tick it to remove the cap for that resource.

---

## Change the Package

1. Open the account via **Modify Account**.
2. Select a different **Package** from the dropdown.
3. Click **Save**.

Selecting a package applies that package's limits to the account. To set limits individually, choose **Custom** and edit the fields directly.

> **Tip:** Use **Custom** only when an account genuinely needs different limits from every standard package. Otherwise, edit the package so the change applies consistently — see [Add/Modify Packages](Add-Modify-Packages).

---

## Change Primary Domain

1. In the account settings, click **Change Primary Domain**.
2. Enter the new primary domain.
3. Confirm the change.

> **Warning:** Changing the primary domain affects DNS, email, and the document root mapping. Review [Change Primary Domain](Change-Primary-Domain) before proceeding.

---

## Change Username

1. In the account settings, click **Change Username**.
2. Enter the new username.
3. Confirm the change.

> **Warning:** The username is used for the system account, home directory, and many file paths. Review [Username Modification](Username-Modification) before proceeding.

---

## Adjust Resource Limits

To change limits for a single account:

1. Open the account via **Modify Account**.
2. Set **Package** to **Custom** (or keep the assigned package and override individual fields, if your version allows it).
3. Edit any of the limit fields — **Disk Space**, **Bandwidth Limit**, **Inode Limit**, **Max FTP Accounts**, **Max Email Accounts**, **Max SQL Databases**, **Max Sub Domains**, **Max Alias Domains**, **Max Addon Domains**.
4. Tick **Unlimited** where a resource should have no cap.
5. Click **Save**.

> **Note:** A value of `0` disables the feature entirely (e.g., `Max Addon Domains = 0` means no addon domains). `0` is **not** the same as **Unlimited**.

---

## Field Notes

### Disk Space & Bandwidth
Measured in **MB**. Enter `1024` for 1 GB, `5120` for 5 GB, etc. Tick **Unlimited** to remove the cap.

### Inode Limit
Caps the **number of files** (not their size). Useful for preventing a single account from exhausting the server's inode table. Tick **Unlimited** to remove the cap.

### Alias vs. Addon Domains
- **Alias (parked) domains** point to the primary site and don't get their own document root.
- **Addon domains** are separate domains with their own document root.

Both default to `0` (disabled) until you raise the limit or tick **Unlimited**. See [Domain Aliases](Domain-Aliases) and [Addon Domains](Addon-Domains).

---

## Related

- [Add/Modify Packages](Add-Modify-Packages)
- [Create New Account](Create-New-Account)
- [List Accounts](List-Accounts)
- [Change Primary Domain](Change-Primary-Domain)
- [Username Modification](Username-Modification)
- [Suspend Account](Suspend-Account)
- [Show Accounts Over Quota](Accounts-Over-Quota)
- [Command Reference](Command-Reference)