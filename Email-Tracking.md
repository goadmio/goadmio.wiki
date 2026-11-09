# Email Tracking

This page explains the **Email Tracking** screen in GoAdmio. It logs every message processed by the mail system — inbound and outbound — with its delivery status, so you can trace whether a message was delivered successfully or failed.

Location: **Admin Panel → Email → Email Tracking**  
Location (User Panel): **Email → Email Tracking**

---

## Overview

**Email Tracking** provides a searchable, sortable log of email activity on the server. Each entry records:

- The **domain** the message belongs to
- The **sender** address
- The **recipient** address
- The **subject** (may be MIME‑encoded)
- The **delivery status** (`Success` or `Failed`)
- The **folder** where the message was filed (typically `Inbox`)
- The **date and time** of the event

Use this page to:

- Confirm that a specific message was delivered or rejected
- Investigate delivery failures
- Trace email flow for a domain
- Audit email activity over time

> **Tip:** The log can grow large on busy servers. Use the **Search** box and sorting to narrow results.

---

## What the Page Shows

The table lists tracked messages with the following columns:

| Column | Description |
|---|---|
| **Domain** | The domain associated with the message. Clicking the domain opens a per‑domain HTTP log view. Click header to sort. |
| **From** | The sender address (may be a display name or encoded). Click header to sort. |
| **To** | The recipient address (may be encoded). Click header to sort. |
| **Subject** | The message subject (may be MIME‑encoded). Click header to sort. |
| **Status** | Delivery result: **Success** or **Failed**. Click header to sort. |
| **Folder** | The folder the message was filed in (e.g., `Inbox`). Click header to sort. |
| **Date** | When the event was recorded. Click header to sort. |

**Example rows:**

| Domain | From | To | Subject | Status | Folder | Date |
|---|---|---|---|---|---|---|
| `refaatprinters.net` | `nalhajri@techsup.co` | `=?utf-8?b?...?=` | `Subject: =?utf-8?b?...?=` | Success | Inbox | Sun 17 Nov 2024 4:17 am |
| `gateway.com.eg` | `airline-cargo@qq.com` | `sales@gateway.com.eg` | `Subject: =?utf-8?B?...?=` | Success | Inbox | Sun 17 Nov 2024 2:13 am |
| `refaatprinters.net` | `MAILER-DAEMON@...` | `info@geekpanel.net` | `Subject: Undelivered Mail Returned to Sender` | Failed | Inbox | Fri 15 Nov 2024 8:57 am |

> **Note:** Subjects and addresses may appear **MIME‑encoded** (e.g., `=?utf-8?b?...?=`). This is normal — the original text is encoded for transport. The tooltip (hover) often shows the raw value.

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a domain, sender, recipient, or subject.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

> **Tip:** Search for a specific recipient address to see all messages sent to that address, or a domain to see all activity for that domain.

---

## Sort

Click any column header to sort the table by that column.

| Header | Sorts by |
|---|---|
| **Domain** | Domain name |
| **From** | Sender address |
| **To** | Recipient address |
| **Subject** | Subject text |
| **Status** | Delivery result |
| **Folder** | Folder name |
| **Date** | Timestamp |
