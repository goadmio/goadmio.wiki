# Add/Modify Packages

This page creates and manages **hosting packages** — the resource templates that define what a hosting account is allowed to use. A package sets **disk space**, **bandwidth**, **inode limits**, **per-feature caps** (mailboxes, databases, subdomains), and — uniquely — **which User Panel features** the account can access.

Location: **Admin Panel → Accounts & Plans → Add/Modify Packages**

---

## Overview

A **package** is the blueprint for a hosting account. When you create an account (see [Create Account](Create-Account)) or modify one (see [Modify Account](Modify-Account)), you assign it a package. The package determines:

- **How much of each resource** the account can use — disk, bandwidth, inodes.
- **How many of each object** the account can create — FTP accounts, mailboxes, databases, subdomains, parked domains, addon domains.
- **Which User Panel features** appear for the account owner — a package can hide entire sections (Bulk Email, Domain API, DNS Tools, etc.) from accounts that don't need them.

Packages are the single most powerful control in the panel: changing a package **retroactively affects every account assigned to it**. Use this page carefully.

> **Important:** Changing a package's limits or feature checkboxes affects **every account using that package** — not just future accounts. To change a single account without affecting its neighbours, use [Modify Account](Modify-Account) instead.

---

## What the Page Shows

### Header

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Accounts & Plans » Add/Modify Packages` |
| **Title** | **Add/Modify Packages** with the package icon |
| **Help link** | `?` opens `https://www.goadmio.com/docs/Add-Modify-Packages` |

### Add Package form — Resource limits

| Field | Type | Default | Unit | Notes |
|---|---|---|---|---|
| **Package Name** | Text | — | — | Max **100** characters — the label shown when assigning the package |
| **Disk Space** | Text | *(empty = Unlimited)* | **MB** | The account's total storage allowance |
| **Monthly Bandwidth** | Text | *(empty = Unlimited)* | **MB** | The account's monthly transfer allowance |
| **Inode Limit** | Text | *(empty = Unlimited)* | **Files** | Maximum number of files and directories — protects against inode exhaustion |
| **Max FTP Accounts** | Text | *(empty = Unlimited)* | — | How many FTP users the account can create |
| **Max Email Accounts** | Text | *(empty = Unlimited)* | — | How many mailboxes the account can create |
| **Max Databases** | Text | *(empty = Unlimited)* | — | How many MySQL databases the account can create |
| **Max Sub Domains** | Text | *(empty = Unlimited)* | — | How many subdomains the account can create |
| **Max Parked Domains** | Text | **`0`** | — | How many domain aliases the account can create — **defaults to 0**, not unlimited |
| **Max Addon Domains** | Text | **`0`** | — | How many addon domains the account can create — **defaults to 0**, not unlimited |

> **Note:** The three resource fields (**Disk Space**, **Monthly Bandwidth**, **Inode Limit**) and the first four count fields are **empty by default** — an empty value means **Unlimited**. Only **Max Parked Domains** and **Max Addon Domains** are pre-filled with **`0`** — an explicit "not allowed" default.

> **Warning:** Leaving **Disk Space** empty does **not** mean "use the server default" — it means **truly unlimited**. On a shared server with finite disk, that is rarely what you want. Set a finite value for every package.

### Add Package form — Feature checkboxes

Below the resource fields, the form groups **User Panel feature checkboxes** by section. Every checkbox is **checked by default** — unchecking a box **hides** that feature from the User Panel for every account on this package.

| Section | Features included |
|---|---|
| **Email** | Email Accounts, Default Address, Forwarders, Autoresponders, Custom SMTP Relay, Undelivered Emails, Email Tracking, Email Contacts, IP Spam Filter, SPF / DKIM, Auto-Delete Old Messages |
| **Bulk Email** | Senders, Audiences, Recipients, Compose |
| **Files & FTP** | File Manager, FTP Accounts, Directory Privacy, FTP Logs |
| **Databases** | MySQL Databases, phpMyAdmin, Adminer, Repair MySQL Database, SQLite, Mobile API |
| **Backup** | Backup Wizard |
| **Accounts & Plans** | Password Modification, Fix Permissions, MultiPHP Manager |
| **Domains** | Create Subdomain, Addon Domains, Domain Aliases, Change Document Root, Website Time, Contact Information, DNS Manager, Cache Website |
| **Metrics** | Bandwidth Usage |
| **Domain API** | Cloudflare Proxy |
| **Security** | IP Blocker, Install Free SSL Certificate, Check SSL Certificate, Install Paid SSL Certificate, PHP Encryption, Two-factor Authentication, Change WordPress Password |
| **DNS Tools** | Whois, Track DNS, Nameserver Lookup, CNAME Lookup, MX Lookup, TXT Lookup, Ping |
| **Scripts** | WordPress, Joomla, Drupal, phpBB, myBB, MediaWiki, LiteCart, osCommerce, Zen Cart, Open Cart, Piwigo, Espo CRM, osTicket, More Scripts |
| **Add** button | Submits the form — creates the package |

> **Note:** The checkboxes control the **User Panel** only. The **Admin Panel** always shows every feature regardless of package. Packages are about what the *customer* sees, not what the *administrator* sees.

### The package list (table)

| Column | Sortable | Description |
|---|---|---|
| **#** | — | Row number |
| **Name** | Yes | The package name |
| **Disk Space** | Yes | The package's disk allowance (in MB) |
| **(Action)** | — | Reserved — Edit and Delete actions appear here once packages exist |

### Empty state

When no packages exist yet, the footer shows:

```
Showing 0 of  records.
```

> **Note:** The footer string is malformed — it shows `Showing 0 of  records.` (missing the total). This is a minor cosmetic bug in the panel — the count still renders once packages exist.

---

## How to Add a Package

1. Open **Admin Panel → Accounts & Plans → Add/Modify Packages**.
2. **Package Name** — enter a short, distinct name (e.g. `Starter`, `Business`, `Enterprise`).
3. **Disk Space** — enter the allowance in **MB**. Do **not** leave blank unless you mean truly unlimited.
4. **Monthly Bandwidth** — enter the allowance in **MB**.
5. **Inode Limit** — enter the maximum file count. Typical values: `100000` for small sites, `500000` for larger ones.
6. **Max FTP / Email / Database / Subdomain** — enter the per-object caps, or leave blank for unlimited.
7. **Max Parked Domains** / **Max Addon Domains** — enter the caps. Defaults to `0` — change if the package should allow them.
8. **Feature checkboxes** — leave every box checked for a **full-featured** package. Uncheck any feature the package should **not** expose in the User Panel.
9. Click **Add**.
10. The package appears in the table below.

> **Tip:** Start from a "full-featured" package and **uncheck** what you don't want. That guarantees nothing is accidentally hidden and gives you a clean audit trail of what each package removes.

---

## How to Edit a Package

Click **Edit** in the package's row (once packages exist) to open it in the form. Every field and checkbox is editable — changes apply **immediately** to every account using the package.

> **Warning:** Editing a package is a **broad, immediate** change:
>
> - Lowering **Disk Space** on a package immediately puts every account on that package "over quota" if they exceed the new limit — see [Show Accounts Over Quota](Show-Accounts-Over-Quota).
> - Raising a limit affects every account at once — useful for a fleet-wide bump, dangerous if you meant to raise one account.
> - Unchecking a **feature checkbox** hides that feature from every account on the package **on their next page load** — no confirmation, no grace period.
>
> For a single-account change, use [Modify Account](Modify-Account) instead.

---

## Feature Checkboxes — What They Control

The checkboxes mirror the **User Panel** sections exactly. Every checkbox controls **one page** in the User Panel.

### What happens when a feature is unchecked

| Checkbox state | User Panel behaviour |
|---|---|
| **Checked** | The feature appears in the User Panel — the account owner can use it |
| **Unchecked** | The feature is **hidden** from the User Panel — the account owner cannot see or use it |

An unchecked feature **does not** delete the underlying data — mailboxes, databases, files, and scripts **continue to exist**. Only the **UI** is hidden. If you re-check the box later, the feature (and its data) reappears.

> **Warning:** Hiding a feature does **not** prevent the account from using the underlying service via direct URL, API, or CLI. For real restrictions, use the **per-account limits** (Max FTP / Email / Database, etc.) or the corresponding **Admin → Security** page (e.g. [IP Blocker](IP-Blocker), [PHP Disable Functions](Disable-PHP-Functions)).

### Useful patterns

| Goal | Checkboxes to uncheck |
|---|---|
| **Simple shared host** — no bulk mail, no server scripting | Bulk Email (all), Domain API (all), DNS Tools (all) |
| **Business host** — no shell, no terminal, no DNS management | Scripts → only WordPress/Joomla, no DNS Tools |
| **Developer package** — everything | Leave all checked |
| **Reseller-managed account** — no direct DNS access | Domains → DNS Manager unchecked |
| **High-security account** — minimal attack surface | Security → only Install Free SSL Certificate + Check SSL Certificate; everything else unchecked |

---

## Limits vs. Unlimited

Each resource field can be set in one of three states:

| Value | Behaviour |
|---|---|
| **Number** (e.g. `10240`) | The account has exactly that much (MB, files, or count) |
| **Empty** | The account has **Unlimited** — no cap |
| **`0`** | The account cannot create any of that object |

> **Note:** The `0` default on **Max Parked Domains** and **Max Addon Domains** is intentional — most hosting accounts shouldn't be creating parked or addon domains. If your package should allow them, **you must change `0` to a positive number or clear the field**.

### Recommended defaults

| Field | Typical value |
|---|---|
| Disk Space | `10240` MB (10 GB) for starter — `102400` MB (100 GB) for business |
| Monthly Bandwidth | `102400` MB (100 GB) for starter — `Unlimited` for business |
| Inode Limit | `200000` for starter — `500000` for business |
| Max FTP Accounts | `10` for starter — `Unlimited` for business |
| Max Email Accounts | `100` for starter — `Unlimited` for business |
| Max Databases | `10` for starter — `Unlimited` for business |
| Max Sub Domains | `10` for starter — `Unlimited` for business |
| Max Parked Domains | `0` for starter — `10` for business |
| Max Addon Domains | `0` for starter — `10` for business |

---

## Relationship to Other Account Pages

| Page | Relationship |
|---|---|
| **[Create Account](Create-Account)** | Assigns a package at account creation |
| **[Modify Account](Modify-Account)** | Changes a **single** account's overrides — use this for one-off changes, not packages |
| **[List Accounts](List-Accounts)** | Shows which package each account is on |
| **[Web Hosting Customers](Web-Hosting-Customers)** | Customers assigned to packages |
| **[Show Accounts Over Quota](Show-Accounts-Over-Quota)** | Lists accounts that have exceeded their **package's** disk or bandwidth limit |
| **[Bandwidth Usage](Bandwidth-Usage)** | Per-domain bandwidth — the number the package's Monthly Bandwidth is compared against |

---

## Troubleshooting

### A customer says a User Panel feature is missing

1. Open [List Accounts](List-Accounts) and find the account's package.
2. Open **Add/Modify Packages**, edit that package, and check the corresponding checkbox.
3. Reload the customer's User Panel — the feature reappears immediately.

> **Note:** If the checkbox is already checked but the feature still does not appear, confirm the customer is on the correct package — see [Modify Account](Modify-Account).

### Every account on a package suddenly shows "over quota"

You lowered **Disk Space** or **Monthly Bandwidth** below the current usage of existing accounts.

- Raise the limit back, **or**
- Migrate the affected accounts to a package with a higher limit — see [Modify Account](Modify-Account).

See [Show Accounts Over Quota](Show-Accounts-Over-Quota) for the list.

### A customer cannot create a subdomain, addon domain, or parked domain

- Check **Max Sub Domains**, **Max Addon Domains**, **Max Parked Domains** on the package — they may be `0` (the default) or a low number.
- Check the customer's per-account override in [Modify Account](Modify-Account) — it may be lower than the package.

### A customer cannot send bulk email

- Check the **Bulk Email** checkboxes — Senders, Audiences, Recipients, Compose must all be checked.
- Check [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) — the per-account throttle may be blocking delivery.
- Check [Spammers](Spammers) — the sender may be blocklisted.

### The footer shows `Showing 0 of  records.`

A cosmetic bug in the panel — the total count is missing. The table itself works correctly; the count renders once packages exist. Report to the panel maintainers.

### "Two-factor Authentication" is lowercase in the package checkboxes

The panel uses lowercase **f** and **a** (`Two-factor Authentication`) on this page, while the Security section and docs use **`Two-Factor Authentication`**. Cosmetic inconsistency — the checkbox works correctly; report the casing issue to the panel maintainers.

### A package cannot be deleted

The panel does not expose a **Delete** action in this build — the Action column is currently empty. To retire a package:

- Rename it (e.g. `DEPRECATED - Starter`), **or**
- Remove all accounts from the package via [Modify Account](Modify-Account) and leave it unused.

---

## Related Pages

| Page | Why |
|---|---|
| [Create Account](Create-Account) | Assign a package at account creation |
| [Modify Account](Modify-Account) | Single-account overrides |
| [List Accounts](List-Accounts) | See which package each account uses |
| [Show Accounts Over Quota](Show-Accounts-Over-Quota) | Accounts that exceeded their package's quota |
| [Bandwidth Usage](Bandwidth-Usage) | Per-domain bandwidth against the package's limit |
| [Web Hosting Customers](Web-Hosting-Customers) | Customer assignments |
| [Email Accounts](Email-Accounts) | The mailbox quota the package's Max Email Accounts controls |
| [FTP Accounts](FTP-Accounts) | The FTP user quota the package's Max FTP Accounts controls |
| [MySQL Databases](MySQL-Databases) | The database quota the package's Max Databases controls |
| [Addon Domains](Addon-Domains) | The addon-domain quota the package's Max Addon Domains controls |
| [Domain Aliases](Domain-Aliases) | The parked-domain quota the package's Max Parked Domains controls |
| [Fix Permissions](Fix-Permissions) | Fix file ownership issues that can inflate inode usage |

---

## Notes

- **Packages are templates** — changing one changes **every** account on it. Use [Modify Account](Modify-Account) for one-off overrides.
- **Empty = Unlimited** for disk, bandwidth, inode, FTP, email, database, and subdomain fields.
- **`0` = not allowed** — the defaults for **Max Parked Domains** and **Max Addon Domains** are `0`, not unlimited.
- **Feature checkboxes control the User Panel only** — the Admin Panel always shows every page.
- **Unchecking a feature hides it from the User Panel but does not delete data** — re-checking the box brings it back.
- **Hiding a feature does not block direct access** — use per-account limits or [Security](IP-Blocker) pages for real restrictions.
- **All checkboxes are checked by default** — new packages are full-featured until you uncheck.
- **The page uses "MB" for Disk Space and Monthly Bandwidth** — not GB. Multiply by 1024 for GB values (e.g. 10 GB = `10240` MB).
- **Inode Limit protects against file-count exhaustion** — a directory with millions of tiny files can fill the disk without approaching the disk-space quota.
- **The footer string is malformed** (`Showing 0 of  records.`) — cosmetic bug; the table works correctly.
- **The panel uses lowercase "Two-factor Authentication"** on this page — cosmetic inconsistency; report to maintainers.
- **No Delete action in this build** — the Action column is empty; retire packages by renaming or removing all accounts.

---

**Last updated:** 2026-11-14