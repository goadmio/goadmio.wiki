# Add/Modify Packages

This page explains how to create and edit **hosting packages** in GoAdmio. A package (also called a *plan*) defines the resource limits applied to a hosting account — disk space, bandwidth, inodes, and the number of email accounts, databases, subdomains, and related features an account may create.

Location: **Admin Panel → Accounts & Plans → Add/Modify Packages**

---

## Overview

A **package** is a reusable set of limits and quotas. When you create or modify a hosting account, you assign it a package; the account then inherits those limits.

Packages let you:

- Standardize resource limits across many accounts
- Offer tiered plans (e.g., Starter, Business, Enterprise)
- Enforce limits on email accounts, databases, subdomains, and more
- Mark individual limits as **Unlimited** where appropriate

> **Note:** Packages are an **Admin Panel** feature. Account owners cannot create or edit packages from the User Panel.

---

## Package Fields

The Add/Modify Packages form contains the following fields. Each numeric field has an **Unlimited** checkbox — tick it to remove the limit for that resource.

| Field | Description | Default |
|---|---|---|
| **Package Name** | A unique, descriptive name for the package (e.g., `Starter`, `Business`). Required. | — |
| **Disk Space** | Maximum disk space the account may use, in **MB**. | Unlimited |
| **Monthly Bandwidth** | Maximum monthly transfer, in **MB**. | Unlimited |
| **Inode Limit** | Maximum number of files (inodes) the account may create. | Unlimited |
| **Max FTP Accounts** | Maximum FTP accounts the account owner may create. | Unlimited |
| **Max Email Accounts** | Maximum email accounts the account owner may create. | Unlimited |
| **Max Databases** | Maximum MySQL databases the account owner may create. | Unlimited |
| **Max Sub Domains** | Maximum subdomains the account owner may create. | Unlimited |
| **Max Parked Domains** | Maximum parked (alias) domains. | `0` |
| **Max Addon Domains** | Maximum addon domains. | `0` |

> **Tip:** Set `0` to disallow a feature entirely, or tick **Unlimited** to remove the cap. A value of `0` is *not* the same as Unlimited.

---

## Create a New Package

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Accounts & Plans → Add/Modify Packages**.
3. Enter a **Package Name**.
4. For each resource, either:
   - Enter a numeric limit (in MB for disk/bandwidth, in files for inodes, in count for the rest), **or**
   - Tick **Unlimited** to remove the limit.
5. Review the values, then click **Save** / **Create**.

The new package is now available when creating or modifying accounts — see [Create New Account](Create-New-Account) and [Modify Account](Modify-Account).

---

## Modify an Existing Package

1. Navigate to **Accounts & Plans → Add/Modify Packages**.
2. Select the package you want to change.
3. Update any field — name, limits, or Unlimited checkboxes.
4. Click **Save**.

> **Warning:** Changing a package affects **every account assigned to it**. If you lower a limit below an account's current usage, that account may immediately appear over quota. See [Show Accounts Over Quota](Accounts-Over-Quota) before tightening limits.

---

## Field Notes

### Disk Space & Monthly Bandwidth
Both are measured in **MB**. Enter `1024` for 1 GB, `5120` for 5 GB, etc. Tick **Unlimited** to remove the cap.

### Inode Limit
The inode limit caps the **number of files** (not their size). This is useful for preventing a single account from exhausting the server's inode table with millions of small files. Tick **Unlimited** to remove the cap.

### Parked vs. Addon Domains
- **Parked (alias) domains** point to the primary site — they don't get their own document root.
- **Addon domains** are separate domains with their own document root.

Both default to `0` in a new package, meaning the feature is **disabled** until you raise the limit. See [Domain Aliases](Domain-Aliases) and [Addon Domains](Addon-Domains) for the difference.

> **Note:** On the default package form, `Max Parked Domains` and `Max Addon Domains` are shown as `0`. Set a positive number to allow them, or tick **Unlimited** to remove the cap.

---

## Related

- [Create New Account](Create-New-Account)
- [Modify Account](Modify-Account)
- [List Accounts](List-Accounts)
- [Show Accounts Over Quota](Accounts-Over-Quota)
- [Initial Quota Setup](Initial-Quota-Setup)
- [Addon Domains](Addon-Domains)
- [Domain Aliases](Domain-Aliases)
- [Command Reference](Command-Reference)

---

*Need to script package creation? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*