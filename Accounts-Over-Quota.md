# Show Accounts Over Quota

This page explains the **Show Accounts Over Quota** screen in GoAdmio. It lists every hosting account that has exceeded its **disk quota** or **bandwidth limit**, so you can act before sites break or customers complain.

Location: **Admin Panel → Metrics → Show Accounts Over Quota**  
Location (User Panel): **Metrics → Show Accounts Over Quota** (scoped to the account)

---

## Overview

Every hosting account has resource limits defined by its **package** — typically a **disk quota** (how much storage it can use) and a **bandwidth limit** (how much data it can transfer per month). When an account exceeds these limits, the server enforces them:

- **Disk quota exceeded** → the account cannot write new files, upload media, receive email, or grow its databases. Websites may return errors or a **Disk Quota Exceeded** page (see [Web Template Editor](Web-Template-Editor)).
- **Bandwidth limit exceeded** → the account's websites typically show a **Bandwidth Limit Exceeded** page until the limit resets or is raised.

The **Show Accounts Over Quota** page surfaces these accounts in one view so you can:

- Identify accounts that need a **quota increase**
- Spot accounts that are **abusing resources**
- Find accounts that need **cleanup** (old logs, backups, unused files)
- Proactively contact customers before they hit the limit
- Verify that a package change actually applied

> **Note:** Accounts can be **over quota** (currently exceeding) or **near quota** (approaching the limit). Some versions show both; others show only over-quota accounts. Check your version's behavior.

---

## What the Page Shows

| Column / Field | Description |
|---|---|
| **Domain** | The account's primary domain |
| **Username** | The system username |
| **Disk Used** | Current disk usage |
| **Disk Limit** | The account's disk quota |
| **Disk %** | Usage as a percentage of the limit |
| **Bandwidth Used** | Current month's bandwidth usage |
| **Bandwidth Limit** | The account's bandwidth limit |
| **Bandwidth %** | Usage as a percentage of the limit |
| **Status** | `Over quota`, `Near quota`, or specific (disk/bandwidth) |
| **Package** | The account's assigned package |
| **Actions** | Modify account, view disk usage, suspend |

> **Tip:** Sort by **Disk %** or **Bandwidth %** descending to see the most critical accounts first.

---

## How to Use This Page

### Identify over-quota accounts

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Metrics → Show Accounts Over Quota**.
3. Review the list. Accounts at or above 100% are over quota.
4. Use the filters (if available) to show only **disk** or only **bandwidth** overages.

### Investigate a specific account

Click the account's domain or username to see details:

- Which directories are consuming the most space (see [Disk Usage](Disk-Usage))
- Recent email volume (mailboxes can grow quickly)
- Database sizes (see [MySQL Databases](MySQL-Databases))
- Backups stored on the account

### Take action

| Situation | Action |
|---|---|
| Legitimate growth | Raise the quota via [Modify Account](Modify-Account) or move the account to a larger package via [Add/Modify Packages](Add-Modify-Packages) |
| Abuse or runaway logs | Clean up via [File Manager](File-Manager) or SSH |
| Over-quota email | Purge old messages; see [Auto-Delete Old Messages](Auto-Delete-Old-Messages) |
| Large databases | Optimize via [Repair MySQL Database](Repair-MySQL-Database) or archive old data |
| Suspicious growth | Investigate for malware or spam; see [ClamAV Antivirus](ClamAV-Antivirus) and [Spammers](Spammers) |
| Non-payment | Suspend via [Suspend Account](Suspend-Account) |

---

## Common Causes of Over-Quota

### Disk quota exceeded

| Cause | How to check | Fix |
|---|---|---|
| **Large media uploads** | [Disk Usage](Disk-Usage) → media directories | Compress, move off-server, or raise quota |
| **Email mailboxes** | [Email Accounts](Email-Accounts) → mailbox sizes | Purge old mail; see [Auto-Delete Old Messages](Auto-Delete-Old-Messages) |
| **Database growth** | [MySQL Databases](MySQL-Databases) → sizes | Optimize tables; archive old data |
| **Backups stored on the account** | [Disk Usage](Disk-Usage) → backup directories | Move backups off-server; see [Backup Wizard](Backup-Wizard) |
| **Logs not rotated** | `/home/<user>/logs` or `access-logs` | Rotate or truncate logs; see [Apache Configuration](Apache-Configuration) for log rotation |
| **Malware or spam scripts** | Unexpected files or huge logs | Scan with [ClamAV Antivirus](ClamAV-Antivirus); investigate |
| **Temp files** | `/tmp` or app cache | Clean caches; restart PHP-FPM to clear session files |

### Bandwidth limit exceeded

| Cause | How to check | Fix |
|---|---|---|
| **High traffic** | [View Bandwidth Usage](View-Bandwidth-Usage) | Raise limit, or move to a larger package |
| **Large media downloads** | Access logs for large files | Use a CDN; see [Cloudflare Proxy](Cloudflare-Proxy) |
| **Hotlinking** | Access logs for many referrers | Enable hotlink protection via `.htaccess` or [Directory Privacy](Directory-Privacy) |
| **Bot traffic** | Access logs for repeated user agents | See [Bot Blocker](Bot-Blocker) and [Bot Manager](Bot-Manager) |
| **DDoS attack** | Sudden spike in requests | See [DDoS Attack](DDoS-Attack) and `/go/iptop` |
| **Compression disabled** | Large uncompressed assets | Enable gzip in [Apache Configuration](Apache-Configuration) |

> **Tip:** Disk quota is **enforced immediately** — writes fail when the quota is reached. Bandwidth is often enforced by the month; the limit resets at the start of the billing cycle. Communicate the reset date to customers.

---

## Raising an Account's Quota

### Via the Admin Panel

1. Open **Accounts & Plans → Modify Account**.
2. Select the account.
3. Raise the **Disk Quota** or **Bandwidth** limit, or switch the account to a larger **Package**.
4. Save.

The new limit takes effect immediately. Existing usage remains; the account can now write again.

### Via the CLI

```bash
# Change an account's disk quota (exact command depends on version)
/go/quota <username> <limit>