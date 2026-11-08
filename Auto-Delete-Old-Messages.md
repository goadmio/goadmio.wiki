# Auto-Delete Old Messages

This page explains the **Auto-Delete Old Messages** feature in GoAdmio. It automatically deletes email messages older than a per-domain time-to-live (TTL), helping control mailbox growth and disk usage across the server.

Location: **Admin Panel → Email → Auto-Delete Old Messages**

---

## Overview

Mailboxes grow over time — newsletters, notifications, and old correspondence accumulate on disk. On a busy server, this can consume significant storage and slow down backups, IMAP indexing, and Dovecot performance.

The **Auto-Delete Old Messages** page lets you set a **TTL (Time To Live) in days** per domain. Messages older than the TTL are deleted automatically by a scheduled cleanup job.

Key behavior:

- **Per-domain setting** — each domain has its own TTL, independent of others
- **Disabled by default** — the default TTL is `0`, which means **auto-delete is off** for that domain
- **`0` = disabled** — no messages are deleted automatically while the value is `0`
- **Positive value** = messages older than that many days are deleted

> **Warning:** Auto-delete is **irreversible**. Once a message is deleted by this feature, it cannot be recovered unless it exists in a backup or snapshot. Enable it only with the customer's knowledge, and only with a TTL long enough to preserve legitimate mail.

---

## What the Page Shows

| Column | Description |
|---|---|
| **Domain** | The domain whose auto-delete setting is being configured |
| **Email TTL (Days)** | The retention period in days. `0` = disabled |
| **Search** | Filter the list by domain name |
| **Footer** | **Showing 16 of 16 records** — total domains and current filter count |

The list shows **every domain on the server**, whether or not auto-delete is enabled.

---

## TTL Values Explained

| TTL (Days) | Behavior |
|---|---|
| `0` | **Disabled** — no automatic deletion. Messages are kept indefinitely. |
| `7` | Delete messages older than 7 days |
| `30` | Delete messages older than 30 days |
| `90` | Delete messages older than 90 days |
| `180` | Delete messages older than 180 days (≈ 6 months) |
| `365` | Delete messages older than 1 year |
| `730` | Delete messages older than 2 years |

> **Tip:** A value of `180` (6 months) is a common balance for general hosting — it keeps recent mail while preventing unbounded growth. For compliance or archiving requirements, use a longer TTL or leave it disabled.

---

## How to Configure Auto-Delete

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Email → Auto-Delete Old Messages**.
3. Locate the domain (use **Search** to filter).
4. Enter the desired **TTL in days** in the domain's row:
   - `0` to disable
   - A positive integer (e.g., `180`) to enable deletion of older messages
5. Click **Save**.

The change takes effect on the next scheduled cleanup run.

> **Note:** The cleanup job runs on a schedule (typically daily). Messages are deleted when the job runs, not instantly at the moment you save the TTL. If you need immediate deletion, run the cleanup manually (see below) or use the file manager / CLI.

---

## How the Deletion Works

When auto-delete runs for a domain:

1. GoAdmio scans each mailbox in the domain.
2. It identifies messages whose **received date** (or internal date) is older than the TTL.
3. It deletes those messages from the mailbox (from Dovecot's mail store).
4. Deleted messages are **not** moved to a trash folder by default — they are removed from the mailbox store.

> **Warning:** Deleted messages are **not recoverable** through IMAP. If a user relied on those messages, they are gone. Back up mailboxes before enabling auto-delete on an active domain.

> **Note:** The exact deletion mechanism depends on the Dovecot configuration and the GoAdmio version. In most setups, messages are removed from the Maildir/IMAP store directly.

---

## Recommended TTL Values

| Domain type | Recommended TTL | Why |
|---|---|---|
| **General hosting / business mail** | `180` – `365` | Preserves recent and medium-term correspondence |
| **High-volume transactional** (notifications, alerts) | `30` – `90` | Transactional mail is rarely re-read after a month |
| **Newsletter / mailing list inboxes** | `30` | Old newsletters have little value |
| **Compliance / legal mail** | Leave `0` (disabled) | Regulatory retention requirements vary — do not auto-delete |
| **Personal mailboxes** | `365` – `730` | Users often search old mail |
| **Archive-only mailboxes** | `0` (disabled) | Archives should not be pruned |
| **Small disk servers** | `90` | Aggressive retention frees space |

> **Tip:** If you are unsure, leave `0` (disabled) until the customer explicitly asks for retention limits. Auto-delete is a **hosting policy decision**, not a technical default.

---

## What About Trash, Spam, and Junk?

In most mail servers, **Trash**, **Spam**, and **Junk** folders have their own short retention — often 7–30 days — independent of this feature. GoAdmio's Auto-Delete feature typically targets the **inbox and user folders**, not system folders that already have retention.

> **Note:** Verify behavior in your GoAdmio version. Some implementations apply the TTL to all folders, others only to non-system folders. Test on a staging mailbox before enabling on production.

---

## Manual Deletion vs. Auto-Delete

| Method | Scope | Reversible |
|---|---|---|
| **Auto-Delete Old Messages** (this page) | Per domain, all mailboxes, based on age | ❌ No |
| **Delete messages in webmail** | One mailbox, manually selected | ⚠️ Trash may allow undo |
| **File Manager / Dovecot CLI** | Per mailbox, filesystem-level | ❌ No (unless backed up) |
| **Restore from backup** | Whole mailbox or account | ✅ Yes |

> **Tip:** For one-off cleanup, manual deletion is safer. Use auto-delete for ongoing policy enforcement.

---

## After Configuring

| Task | Why |
|---|---|
| **Notify the customer** | Retention changes affect their data |
| **Confirm the customer accepts the TTL** | Especially for business and compliance accounts |
| **Check disk usage after the next cleanup** | See [Server Information](Server-Information) |
| **Monitor the cleanup** | Check `/var/log/maillog` or GoAdmio logs for deletion events |
| **Verify the TTL was saved** | Reload the page; confirm the value is shown |
| **Keep backups** | Auto-delete is irreversible — backups are the only recovery path |
| **Review per-domain TTLs periodically** | Retention needs change; stale TTLs may delete too much or too little |

---

## Verifying the Setting

### Check the panel

Reload **Email → Auto-Delete Old Messages** and confirm the TTL value persists for the domain.

### Check the mail store

Use SSH to inspect a mailbox and see the oldest message date:

```bash
# Example for a Maildir-based mailbox
find /home/<user>/mail/<domain>/<mailbox>/cur -type f -printf '%TY-%Tm-%Td %p\n' | sort | head -5