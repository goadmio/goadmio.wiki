# Show Accounts Over Quota

This page lists every hosting account on the server that has **exceeded its assigned disk space or monthly bandwidth quota**. It is a read-only metrics view — use it to quickly find the accounts that need attention, then act on them from the account management pages.

Location: **Admin Panel → Metrics → Show Accounts Over Quota**

---

## Overview

The **Show Accounts Over Quota** page filters the account list down to only those that have **crossed a quota threshold**. Accounts that are close to their limit but not yet over it do **not** appear here — use [List Accounts](List-Accounts) or [View Bandwidth Usage](View-Bandwidth-Usage) for the broader picture.

Over-quota accounts can cause:

- **Upload failures** — the account cannot write new files when disk space is exhausted.
- **Website errors** — scripts fail if they cannot write to disk (cache, uploads, logs).
- **Email delivery problems** — a full mailbox cannot receive new messages.
- **Throttled bandwidth** — if bandwidth is capped, the site may be slow or unavailable.

> **Note:** This page is a **read-only view**. It does not raise limits, clean up files, or suspend accounts — those actions happen on the corresponding management pages listed under *What to Do for Over-Quota Accounts*.

---

## What the Page Shows

### Header

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Metrics » Show Accounts Over Quota` — links back to the Metrics section. |
| **Title** | **Show Accounts Over Quota** with the metrics icon. |
| **Help link** | The `?` in the title opens the official docs page at `https://www.goadmio.com/docs/Show-Accounts-Over-Quota`. |

There are **no action buttons** on this page — no refresh, no bulk suspend, no export. It is purely a filtered list.

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `over-quota.php`) |
| **Clear the field** | Restores the full list |

The search matches against the **Domain** column.

### Over-quota table

| Column | Width | Description |
|---|---|---|
| **Domain** | 30% | The account's primary domain. |
| **Disk Usage** | 15% | Current disk usage / limit (e.g. `31.07 MB / 0 B` or `13.37 GB / Unlimited`). |
| **Bandwidth Usage** | 15% | Current bandwidth usage / limit. |
| **Created Date** | 15% | When the account was created. |
| **Action** | 20% | Reserved — currently empty in this view. |

**Example rows (when accounts are over quota):**

| Domain | Disk Usage | Bandwidth Usage | Created Date |
|---|---|---|---|
| `example.com` | 5.2 GB / 5 GB | 12.55 MB / Unlimited | Mon 29 May 2023 6:37 am |
| `another.com` | 800 MB / Unlimited | 110 GB / 100 GB | Thu 22 Oct 2026 2:10 am |

> **Note:** The **Disk Usage** and **Bandwidth Usage** values show `used / limit`. When the used value **exceeds** the limit, the account is over quota. A limit of `Unlimited` means no cap is set for that resource — an account with `Unlimited` on both columns will **never** appear on this page.

### Empty state

When no accounts are over quota (or the search matches nothing), the footer shows:

```
Showing 0 of 0 records.
```

The table renders **zero rows**. No placeholder row is shown.

> **Note:** The form wrapper includes a hidden **`Action`** field — this suggests bulk actions may be available in a fuller build (e.g. select rows → apply an action). In the current markup no row checkboxes are rendered, so the Action column stays empty.

---

## Reading the Values

| What you see | What it means |
|---|---|
| `13.37 GB / Unlimited` | Disk usage shown, but there is **no disk limit** — the account is listed because it exceeded **bandwidth** (check the Bandwidth column). |
| `31.07 MB / 0 B` | Disk limit is **0 B** — effectively no allowance. The account is over quota on disk immediately. |
| `5.2 GB / 5 GB` | Disk limit is 5 GB and usage has exceeded it — the account is over quota on disk. |
| `110 GB / 100 GB` | Bandwidth limit is 100 GB and usage has exceeded it — the account is over quota on bandwidth. |
| `12.55 MB / Unlimited` | Bandwidth usage shown, but there is **no bandwidth limit** — listed because it exceeded **disk**. |

> **Tip:** To know **which** quota was exceeded, compare the used value against the limit on each row. An account can be over **disk**, over **bandwidth**, or both.

---

## What to Do for Over-Quota Accounts

This page does not act on accounts directly. Use the corresponding management page:

| Action | How |
|---|---|
| **Raise the account's limits** | Use [Modify Account](Modify-Account) to increase disk space or bandwidth for that account. |
| **Raise the package limits** | If many accounts on the same package are over quota, edit the package — see [Add/Modify Packages](Add-Modify-Packages). |
| **Help the customer clean up** | Suggest removing old backups, unused files, or large logs — see [File Manager](File-Manager). |
| **Upgrade the account** | Move the account to a package with higher limits. |
| **Suspend the account** | If the account is over quota due to abuse, suspend it — see [Suspend Account](Suspend-Account). |

> **Tip:** Raising limits via **Modify Account** affects only that account. Raising limits via **Add/Modify Packages** affects every account using that package — use with care.

---

## Refreshing the List

The page has **no refresh button**. The list is a snapshot taken when the page loaded.

| Method | When to use it |
|---|---|
| **Reload the page** (`F5` / `Ctrl+R`) | After changing an account's quota, to confirm it no longer appears |
| **Re-open the page from the sidebar** | After a batch of cleanup or limit changes |
| **Search to narrow the list** | When many accounts are over quota and you only need one |

> **Note:** The usage figures shown are **snapshots** — they are not live gauges. If an account is actively uploading files or transferring bandwidth, the actual usage may be higher than what is displayed.

---

## Relationship to Other Metrics Pages

| Page | Relationship |
|---|---|
| **Show Accounts Over Quota** (this page) | Lists **only** accounts that have **crossed** a quota threshold. |
| **[View Bandwidth Usage](View-Bandwidth-Usage)** | Shows bandwidth usage across **all** accounts — not just the over-quota ones. |
| **[List Accounts](List-Accounts)** | Shows every account with its current disk and bandwidth figures — the broader view. |

A typical workflow:

1. Open **Show Accounts Over Quota** to identify accounts that need action.
2. For each, check [Modify Account](Modify-Account) to raise limits or [File Manager](File-Manager) to help clean up.
3. Reload this page to confirm the account no longer appears.

---

## Troubleshooting

### An account is over quota but does not appear here

- The account may be **under** the threshold — the list shows only accounts that have **exceeded** a limit.
- The quota change may not have been applied yet — confirm on [Modify Account](Modify-Account).
- The page may be showing a cached snapshot — reload it.

### An account shows `Unlimited` on both columns but still appears

This should not happen — the account would only appear if one of the limits is finite and exceeded. If it does:

- Confirm the actual limits on [Modify Account](Modify-Account).
- Reload the page — the displayed value may be stale.
- Report it if it persists.

### Disk usage shows `31.07 MB / 0 B`

The disk limit is **0 B** — the account has no disk allowance. This is likely a **package misconfiguration** — see [Add/Modify Packages](Add-Modify-Packages) to set a real limit.

### The list is empty but accounts should be over quota

- Confirm the accounts have **finite** limits set — an `Unlimited` limit means the account can never appear here.
- Confirm the accounts are not **suspended** — suspended accounts may be excluded from the metric.
- Reload the page — the snapshot may be old.

### Search returns no results

- The search is **exact-match or substring** depending on the backend — try a shorter portion of the domain.
- Clear the search field and reload to restore the full list.

---

## Related Pages

| Page | Why |
|---|---|
| [View Bandwidth Usage](View-Bandwidth-Usage) | Bandwidth figures for **all** accounts, not just over-quota ones. |
| [List Accounts](List-Accounts) | The full account list with current disk and bandwidth usage. |
| [Modify Account](Modify-Account) | Raise an account's disk or bandwidth limit. |
| [Add/Modify Packages](Add-Modify-Packages) | Raise limits for every account on a package. |
| [File Manager](File-Manager) | Help a customer clean up files to bring usage back under the limit. |
| [Suspend Account](Suspend-Account) | Suspend an account that is over quota due to abuse. |
| [Fix Permissions](Fix-Permissions) | Correct ownership issues that can inflate disk usage. |
| [Disk Usage](Disk-Usage) | Overall server disk usage — useful for capacity planning. |
| [Server Information](Server-Information) | Confirm the server has adequate resources before raising quotas. |

---

## Notes

- **Read-only page** — it lists over-quota accounts but does not act on them. Use the linked management pages.
- **Only finite limits appear** — an account with `Unlimited` on both disk and bandwidth **never** appears here.
- **`used / limit` format** — the first value is current usage, the second is the limit. The account is over quota when used **exceeds** limit.
- **`Unlimited` means no cap** — the account cannot exceed an unlimited quota.
- **`31.07 MB / 0 B`** indicates a **0 B disk limit** — almost certainly a package misconfiguration.
- **The list is a snapshot** — reload the page to refresh the values. There is no refresh button.
- **Search is by domain** — use it to narrow the list to a specific account.
- **The Action column is reserved and empty** — the current build provides no per-row actions here.
- **A hidden `Action` field exists in the form wrapper** — this suggests bulk actions may be available in a future build, but none are exposed in the current markup.
- **No pagination controls are shown in the empty state** — with zero rows, the footer reads `Showing 0 of 0 records.` and no page navigation appears.

---

**Last updated:** 2026-11-13