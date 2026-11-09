# Show Accounts Over Quota

This page lists every hosting account on the server that has exceeded its assigned **disk space** or **monthly bandwidth** quota. Use it to quickly identify which accounts need attention — either to raise their limits or to help the customer reduce usage.

Location: **Admin Panel → Metrics → Show Accounts Over Quota**

---

## Overview

The **Show Accounts Over Quota** page provides a focused view of accounts that are currently over their resource limits. Unlike the general account list, this page filters to show only the accounts that have crossed their quota thresholds.

Over-quota accounts can cause:

- **Upload failures** — the account cannot write new files when disk space is exhausted.
- **Website errors** — scripts may fail if they cannot write to disk (e.g., cache, uploads, logs).
- **Email delivery problems** — a full mailbox cannot receive new messages.
- **Throttled bandwidth** — if bandwidth is capped, the site may be slow or unavailable.

> **Note:** This page shows accounts that are **currently** over quota. Accounts that are close to their limit but not yet over will not appear here. Use [List Accounts](List-Accounts) or [View Bandwidth Usage](View-Bandwidth-Usage) for a broader view.

---

## What the Page Shows

The table lists over-quota accounts with the following columns:

| Column | Description |
|---|---|
| **Domain** | The account's primary domain. |
| **Disk Usage** | Current disk usage / limit (e.g., `31.07 MB / 0 B` or `13.37 GB / Unlimited`). |
| **Bandwidth Usage** | Current bandwidth usage / limit. |
| **Created Date** | When the account was created. |
| **Action** | (Reserved for future actions — currently empty in this view.) |

**Example rows (when accounts are over quota):**

| Domain | Disk Usage | Bandwidth Usage | Created Date |
|---|---|---|---|
| `example.com` | 5.2 GB / 5 GB | 12.55 MB / Unlimited | Mon 29 May 2023 6:37 am |
| `another.com` | 800 MB / Unlimited | 110 GB / 100 GB | Thu 22 Oct 2026 2:10 am |

> **Note:** The **Disk Usage** and **Bandwidth Usage** values show `used / limit`. When the used value exceeds the limit, the account is over quota. A limit of `Unlimited` means no cap is set for that resource.

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a domain name.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## What to Do for Over-Quota Accounts

When you identify an over-quota account, you have several options:

| Action | How |
|---|---|
| **Raise the account's limits** | Use [Modify Account](Modify-Account) to increase disk space or bandwidth for that account. |
| **Raise the package limits** | If many accounts on the same package are over quota, edit the package — see [Add/Modify Packages](Add-Modify-Packages). |
| **Help the customer clean up** | Suggest removing old backups, unused files, or large logs. See [File Manager](File-Manager). |
| **Upgrade the account** | Move the account to a package with higher limits. |
| **Suspend the account** | If the account is over quota due to abuse, suspend it — see [Suspend Account](Suspend-Account). |

> **Tip:** Raising limits via **Modify Account** affects only that account. Raising limits via **Add/Modify Packages** affects every account using that package — use with care.

---

## Pagination

The footer shows the current page and total:
