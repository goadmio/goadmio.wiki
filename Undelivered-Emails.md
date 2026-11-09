# Undelivered Emails

This page explains the **Undelivered Emails** screen in GoAdmio. It lists every message that the mail server could not deliver (bounces, invalid recipients, rejected addresses) so you can review them, clean them up, and export them.

Location: **Admin Panel → Email → Undelivered Emails**  
Location (User Panel): **Email → Undelivered Emails**

---

## Overview

The **Undelivered Emails** page is a log of messages that failed to deliver. Common reasons a message ends up here:

- The recipient address **does not exist** on the destination server
- The recipient's mailbox is **full** or over quota
- The destination server **rejected** the message (spam, policy, relay denied)
- A **typo** in the recipient address
- The recipient's domain **does not accept mail** (no MX, misconfigured DNS)

Use this page to:

- **Review** undelivered mail to find broken addresses
- **Delete** individual entries or the whole list
- **Export** the list as CSV for analysis or cleanup
- **Identify** invalid addresses that should be removed from your mailing list

> **Tip:** If a campaign sent to a list with invalid addresses, export the undelivered entries, clean your source list, then re-send to the valid addresses only.

---

## What the Page Shows

The table lists each undelivered message:

| Column | Description |
|---|---|
| **Domain** | The domain the message was sent to (e.g., `sis-hurghada.com`). Click to sort. |
| **Invalid Email** | The recipient address that failed — may be blank if the server could not determine it (e.g., a bounce with no recipient). Click to sort. |
| **Created Date** | When the entry was recorded (e.g., `2026-02-08`). Click to sort. |
| **Delete** | Removes that single entry from the list. |

**Example rows:**

| Domain | Invalid Email | Created Date |
|---|---|---|
| `sis-hurghada.com` | *(blank)* | 2026-02-08 |
| `sis-hurghada.com` | *(blank)* | 2026-02-07 |
| `sis-hurghada.com` | *(blank)* | 2026-02-06 |

> **Note:** An **Invalid Email** that appears blank usually means the bounce did not include a usable recipient address — for example, a delivery status notification sent back by the remote server without the original recipient. The **Domain** column still identifies which domain the failed message belonged to.

> **Tip:** Hover over the **Domain** cell to see the original `To:` header (the tooltip shows `To: ...` when available).

---

## Delete Undelivered Emails

### Delete a single entry

1. Locate the entry in the list.
2. Click **Delete** on the right of the row.
3. The entry is removed immediately.

### Delete all undelivered emails

1. Click **Delete undeliverable emails** at the top of the page.
2. Confirm if prompted.

> **Warning:** **Delete undeliverable emails** clears the **entire list** — every entry on every page. There is no undo. Export the list first if you might need it (see **Export as CSV** below).

---

## Export as CSV

Click **Export as CSV** at the top of the page to download the full list as a CSV file.

Use the export to:

- Analyze bounce patterns in a spreadsheet
- Clean a mailing list by removing invalid addresses
- Share the data with a customer for list hygiene
- Audit where failures are coming from

> **Tip:** The export includes **all records**, not just the current page. It is the safest way to preserve the data before deleting.

---

## Search and Sort

### Search

Use the **Search** box at the top of the list:

1. Type part of a domain or email address.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

### Sort

Click a column header to sort:

| Header | Sorts by |
|---|---|
| **Domain** | Domain name |
| **Invalid Email** | Recipient address |
| **Created Date** | When the entry was recorded |
