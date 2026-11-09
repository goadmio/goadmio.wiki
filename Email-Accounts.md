# Email Accounts

This page explains the **Email Accounts** screen in GoAdmio. It lets you create, manage, and troubleshoot mailbox accounts for every domain on the account/server — create new mailboxes, change passwords, suspend mailboxes, view send statistics, open webmail, and more.

Location: **Admin Panel → Email → Email Accounts**  
Location (User Panel): **Email → Email Accounts**

---

## Overview

The **Email Accounts** page is the central place for managing mailboxes. From here you can:

- **Create** new email accounts (e.g., `info@example.com`)
- **Search** and **sort** the mailbox list
- See **send activity** (sent today / this week) and **creation date**
- Toggle **Admin** and **Status** (suspend/unsuspend) per mailbox
- **Change password**, **delete**, or **restore from snapshot**
- Open **webmail** (Roundcube or SnappyMail) directly
- Run **bulk actions** such as troubleshooting, showing passwords, creating snapshots, or sending IMAP configuration

> **Tip:** To access webmail directly, navigate to `https://<your-server>:2025` (the page shows the pattern `https://goadmio.com:2025`). See [Webmail Access](#webmail-access) below.

---

## Create an Email Account

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Email → Email Accounts**.
3. In the **Email** field:
   - Enter the **local part** (e.g., `info`) — only letters, numbers, dot (`.`), and underscore (`_`) are allowed.
   - Select the **Domain** from the dropdown (e.g., `example.com`).
   - The full address becomes `info@example.com`.
4. In **Password**:
   - Enter a password, **or** click **Generate Password**.
   - The password must contain at least **8 characters**, including **one number**, **one uppercase letter**, and **one lowercase letter**.
5. Click **Create**.

The mailbox is created and appears in the list below.

> **Note:** The number of mailboxes you can create depends on the account's **Max Email Accounts** limit — see [Add/Modify Packages](Add-Modify-Packages) and [Modify Account](Modify-Account).

---

## Bulk Actions

The **Bulk Actions** dropdown (top-right) provides account-wide operations:

| Action | What it does |
|---|---|
| **Troubleshoot Problems** | Opens the troubleshooting view to diagnose mail delivery issues for a domain. |
| **Show Email Passwords** | Lists the stored passwords for mailboxes (use with care — sensitive data). |
| **Create Snapshot** | Creates a **full backup of the mail service** — not just configuration, but **all email messages, mailboxes, folders, contacts, and every other item related to email**. Use this before bulk changes or deletions so you can restore everything if needed. |
| **Send IMAP Configuration to All Users** | Emails IMAP/SMTP client settings to every mailbox owner, so they can configure Outlook, Thunderbird, or a phone. |

> **Warning:** **Show Email Passwords** reveals mailbox passwords. Use it only when necessary and never share the output.

> **Tip:** **Create Snapshot** is the mail-side equivalent of a full backup. It captures **everything related to email** — every mailbox, every message, every folder, contacts, and the mail configuration. It is your safety net before deleting mailboxes, changing mail settings, or performing bulk operations.

---

## Search and Sort

### Search
Use the **Search** box at the top of the list:
1. Type part of an email address.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

### Sort
Click any column header to sort:

| Header | Sorts by |
|---|---|
| **Email** | Email address |
| **Sent Today** | Messages sent today (descending by default) |
| **Sent This Week** | Messages sent this week (descending by default) |
| **Created Date** | Mailbox creation date |
| **Admin** | Admin flag |
| **Status** | Suspended / active status |

---

## What the List Shows

| Column | Description |
|---|---|
| **Email** | The mailbox address. Clicking it opens **Roundcube** webmail for that mailbox in a new tab. |
| **Sent Today** | Number of messages sent from this mailbox today. |
| **Sent This Week** | Number of messages sent from this mailbox this week. |
| **Created Date** | When the mailbox was created. |
| **Admin** | A toggle. When enabled, the mailbox is granted **email admin rights** — it can create, delete, and edit email accounts from its own email access area (webmail), **without** needing to log in to the GoAdmio Panel. |
| **Status** | A toggle. **Checked** = active; **unchecked** = **suspended** (cannot log in or receive mail). |
| **Action** | Dropdown with per-mailbox actions (see below). |
| **Webmail** | Dropdown to open the mailbox in **Roundcube** or **SnappyMail**. |

**Example rows:**

| Email | Sent Today | Sent This Week | Created Date | Admin | Status |
|---|---|---|---|---|---|
| `123@sis-hurghada.com` | 0 | 0 | Thu 9 Jan 2025 7:08 pm | ☐ | ✅ |
| `aaa@mls.eg` | 0 | 0 | Mon 28 Sep 2026 2:03 am | ☐ | ☐ |
| `accounting@refaatprinters.net` | 0 | 0 | Sun 1 Aug 2021 11:35 am | ☐ | ✅ |
| `cpanel@gateway.com.eg` | 0 | 0 | Mon 11 May 2026 2:31 pm | ☐ | ✅ |

> **Note:** The **Status** toggle is **checked** when the mailbox is **active** and **unchecked** when **suspended**. Clicking the toggle suspends or unsuspends the mailbox — see [Suspend / Unsuspend a Mailbox](#suspend--unsuspend-a-mailbox).

---

## Per-Mailbox Actions

The **Action** dropdown for each mailbox offers:

| Action | What it does |
|---|---|
| **Configuration Settings** | View or edit the mailbox's IMAP/SMTP settings (server, ports, SSL). |
| **Change Password** | Set a new password for the mailbox. |
| **Delete** | Delete the mailbox (removes the account and its messages). |
| **Contacts** | Open the mailbox's address book — see [Contacts](Contacts). |
| **Restore Snapshot** | Restore the mailbox from a previously created snapshot — including its **messages, folders, contacts, and settings**. |
| **Troubleshoot Problems** | Diagnose delivery/login issues for this mailbox. |

> **Warning:** **Delete** is destructive — the mailbox and its stored messages are removed. Create a snapshot first if you may need to restore it (see **Create Snapshot** in Bulk Actions).

---

## Webmail Access

The **Webmail** dropdown opens the mailbox in a webmail client, in a new tab:

| Client | Notes |
|---|---|
| **Roundcube** | Full-featured webmail. Also opens by clicking the email address in the list. |
| **SnappyMail** | Lightweight, fast webmail alternative. |

> **Tip:** To access webmail directly without going through the panel, navigate to `https://<your-server>:2025` and log in with the full email address (lowercase) and password.

---

## Admin and Status Toggles

### Admin

When **Admin** is enabled for a mailbox, that mailbox is granted **email admin rights**. This means the mailbox owner can:

- **Create** new email accounts
- **Delete** email accounts
- **Edit** email accounts (e.g., change passwords, quotas, settings)

…all from the **email access area (webmail)** — **without** needing to log in to the GoAdmio Panel at all.

> **Tip:** Use the **Admin** toggle to delegate email management to a customer or team member — for example, letting a client's IT contact manage their own domain's mailboxes without giving them panel access.
>
> **Warning:** An **Admin** mailbox has significant control over the domain's email. Enable it only for trusted mailbox owners, and make sure the mailbox itself is secured with a strong password (and ideally 2FA where supported).

### Status (Suspend / Unsuspend)

- **Checked** = active mailbox.
- **Unchecked** = **suspended** mailbox. A suspended mailbox cannot log in and does not receive mail until it is unsuspended.

### Suspend / Unsuspend a Mailbox
1. Locate the mailbox in the list.
2. In the **Status** column, click the toggle:
   - **Checked → Unchecked** suspends the mailbox.
   - **Unchecked → Checked** unsuspends it.
3. The change is applied immediately.

> **Tip:** Suspending a mailbox is useful when an account is over quota, when a user leaves, or when a mailbox is compromised. It preserves the messages while blocking access.

---

## After Creating

- **Configure the client:** Send the IMAP/SMTP settings to the mailbox owner, or use **Send IMAP Configuration to All Users** from Bulk Actions. See [IMAP Configuration](IMAP-Configuration).
- **Webmail:** The owner can log in at `https://<your-server>:2025`.
- **SPF / DKIM:** Ensure the domain's mail authentication records are correct so outgoing mail is delivered. See [SPF / DKIM](SPF-DKIM).
- **Quota:** Keep an eye on disk usage — a full mailbox cannot receive new mail. See [Initial Quota Setup](Initial-Quota-Setup).

---

## Related

- [Default Address](Default-Address) — catch-all for unrouted mail
- [Forwarders](Forwarders) — forward mail to another address
- [Autoresponders](Autoresponders) — automatic replies
- [Undelivered Emails](Undelivered-Emails) — inspect and clean bounced mail
- [Email Tracking](Email-Tracking) — track message delivery
- [Contacts](Contacts) — mailbox address books
- [IMAP Configuration](IMAP-Configuration) — client settings
- [SPF / DKIM](SPF-DKIM) — mail authentication
- [IP Spam Filter](IP-Spam-Filter) — spam blocking
- [Add/Modify Packages](Add-Modify-Packages) — **Max Email Accounts** limit
- [Command Reference](Command-Reference)

---

*Need to script mailbox management? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*