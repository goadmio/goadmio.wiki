# Email Contacts

This page lists the **email contacts** collected by the server — the addresses that appear in messages sent to mailboxes on hosted domains. It is a **read-only** view of the contact book that mail clients (Roundcube, Horde, and IMAP clients that use server-side contacts) populate as mail is sent and received, and it can export the entire list as an **Outlook-compatible CSV**.

Location: **Admin Panel → Email → Email Contacts**

---

## Overview

Email Contacts stores the **name and email address pairs** that mail clients accumulate when users send or receive mail. On most hosting setups these contacts live in a **server-side address book** — either Roundcube's own database, a global LDAP/MySQL directory, or the mail server's per-account contacts table — so they are available to every client the user connects with.

This page lets you:

- **Review** the contacts collected across every hosted domain.
- **Search** the contact list by name, address, or domain.
- **Sort** by name, email, domain, or creation date.
- **Export** the entire list as an **Outlook CSV** — the format Outlook, Gmail, Thunderbird, and most other clients can import.

> **Note:** This page is **read-only** — there is no "Add Contact" or "Delete Contact" form. Contacts are created by the mail clients themselves (or by a third-party address book that syncs into the panel). To remove a contact, use the mail client that created it.

---

## What the Page Shows

### Header

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Email » Email Contacts` — links back to the Email section. |
| **Title** | **Email Contacts** with the `contact.svg` icon. |
| **Help link** | The `?` in the title opens `https://www.goadmio.com/docs/Email-Contacts`. |
| **Export button** | **Export as Outlook CSV** — opens a new tab that downloads a CSV file of all contacts. See *Exporting Contacts* below. |

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `contact.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Name**, **Email**, and **Domain** — the three data columns.

### Contacts table

Every column header is a **sort link** — clicking it re-orders the table by that column.

| Column | Width | Sortable | Description |
|---|---|---|---|
| **Name** | 35% | Yes | The contact's display name (e.g. `Ahmed Ali`). |
| **Email** | 20% | Yes | The contact's email address (e.g. `ahmed@example.com`). |
| **Domain** | 20% | Yes | The hosted domain the contact belongs to — the mailbox that accumulated this contact. |
| **Created Date** | 20% | Yes | When the contact was first added to the address book. |
| *(Action)* | 5% | — | Reserved — currently empty in this view. |

The table is wrapped in a `<form name="CheckForm">` with a hidden **`Action`** field, the same pattern used on other panel pages. In the current build **no row checkboxes are rendered**, so the Action column stays empty and the form only exists as a framework for future bulk actions.

### Empty state

When no contacts exist (or the search matches nothing), the footer shows:

```
Showing 0 of 0 records.
```

The table renders **zero rows**. No placeholder row is shown.

> **Note:** The empty state is normal on a **fresh server** — contacts accumulate as mail is sent and received. On an active server, the table shows one row per contact.

---

## Where Contacts Come From

On a typical GoAdmio server, contacts are created by:

| Source | What it creates |
|---|---|
| **Roundcube address book** | Each user's personal contacts — created when they add a sender from an email |
| **Roundcube "Collect addresses"** | Automatic collection of every sender the user replies to, if the option is enabled |
| **Horde / IMP address book** | Same — a separate per-user contact store |
| **IMAP client with server-side contacts** | Thunderbird, Outlook, and mobile clients with server-sync enabled |
| **Imported CSV** | Contacts the user imported into their client — if the client syncs them to the server |

> **Note:** Contacts are **not** the same as **mailboxes**. A contact is an **address** that someone on the server corresponds with. A mailbox is a **storage location** that receives mail. See [Email Accounts](Email-Accounts) for mailbox management.

---

## Exporting Contacts

The **Export as Outlook CSV** button at the top of the page downloads the entire contact list as a CSV file formatted for Outlook. The file is generated server-side and opens in a new tab (`target="_blank"`).

| Property | Value |
|---|---|
| **Format** | Outlook CSV (`Outlook.csv` — the standard Outlook import format) |
| **Filename** | Determined by the browser — usually `contact.csv` or `Outlook.csv` |
| **Scope** | **All contacts** on the server — every domain, every user, every address book |
| **Grouping** | Flat — one row per contact, no per-user separation |
| **Filters** | None — the search box does **not** filter the export; it always exports the full list |

The CSV columns follow the Outlook standard:

```
Name, E-mail Address, Domain, Created Date
```

> **Warning:** The export includes **every contact on the server** — across **every hosted domain and every user**. If the server hosts many accounts, the export can be **large** and contain **personal contact data** that belongs to other customers. Treat the exported file as **sensitive data**:
>
> - Do not email it to untrusted recipients.
> - Do not store it in a shared location.
> - Delete it once you have imported it where it is needed.

### Importing the CSV elsewhere

The exported file is designed to import cleanly into:

| Client | Import path |
|---|---|
| **Microsoft Outlook** | File → Open & Export → Import/Export → Import from another program → Comma Separated Values |
| **Gmail** | Contacts → Import → choose the file → Import |
| **Thunderbird** | Address Book → Tools → Import → Address Books → Outlook CSV |
| **Google Workspace** | Contacts → Import → CSV |
| **Apple Contacts** | File → Import → choose the CSV |

> **Tip:** If the import fails, open the CSV in a spreadsheet and check that **`Name`** and **`E-mail Address`** are the first two columns. Outlook requires these column names to be exactly those strings.

---

## Reading the Data

The four columns carry different information about each contact:

| Column | What it tells you |
|---|---|
| **Name** | The contact's display name — what appears in the mail client's address book |
| **Email** | The contact's address — what the mail server sends mail to when the user replies |
| **Domain** | The hosted domain that accumulated this contact — the mailbox or user whose address book contains it |
| **Created Date** | When the contact was first added — useful for identifying recent additions or tracking when a specific contact was created |

> **Note:** The **Domain** column is the **hosting domain**, not the contact's own domain. A contact with address `ahmed@gmail.com` on a mailbox `info@example.com` shows **`example.com`** in the Domain column — the mailbox that knows this contact, not the contact's own provider.

---

## Why Contacts Matter

The contact book is primarily an **end-user convenience** — the mail client uses it to auto-complete addresses when writing mail. From an admin perspective, the contact list is worth reviewing for:

| Use case | Why the contacts page helps |
|---|---|
| **Investigating a compromised mailbox** | The contacts accumulated during an attack often show **unfamiliar or malicious addresses** — the attacker sent mail to recruiters, spam lists, or data-drops |
| **Auditing a shared mailbox** | A mailbox used by many people accumulates **all their contacts** — useful to verify who has been using the mailbox |
| **Migrating to a new server** | Export the CSV before migrating, then re-import into the new server's client |
| **Spam analysis** | Contacts accumulated by a **spam-catching** mailbox reveal which addresses are targeting the server |
| **Duplicate cleanup** | If the same contact appears multiple times with slightly different names, the user's client may be creating duplicates — worth investigating |

> **Warning:** Do **not** treat the contacts list as a **subscriber list** for marketing. Contacts are **personal address books**, not opted-in marketing lists. Using them for bulk email is a **spam-policy violation** and may get the server IP blacklisted — see [Spammers](Spammers) and [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits).

---

## Relationship to Other Email Pages

| Page | Relationship |
|---|---|
| **[Email Accounts](Email-Accounts)** | The mailboxes that **own** the contacts — every contact belongs to one mailbox on one domain |
| **[Forwarders](Forwarders)** | Alias rules that **redirect** mail — unrelated to the address book |
| **[Autoresponders](Autoresponders)** | Vacation replies — unrelated to the address book |
| **Email Contacts** (this page) | The **address book** accumulated by mail clients — read-only, exportable |
| **[Email Tracking](Email-Tracking)** | Track opens and clicks for **outbound** mail — a different data set |
| **[Undelivered Emails](Undelivered-Emails)** | The mail queue — unrelated to the address book |
| **[Senders](Senders)** | **From:** identities for **bulk campaigns** — separate from personal address books |

> **Important:** Email Contacts is **not** the same as **Bulk Email → Senders**. Senders are **From:** identities for campaigns; Email Contacts are **To:** addresses that a **user** corresponded with. See [Senders](Senders) and [Bulk Email](Compose) for campaign-related workflows.

---

## Best Practices

| Practice | Why |
|---|---|
| **Export before migrating the server** | The CSV is the only portable form of the contacts list — download it before any migration |
| **Store the export securely** | The CSV contains every contact across every domain — treat it like a database dump |
| **Delete the export after import** | Once the contacts are imported where they are needed, delete the CSV from the admin workstation |
| **Use the search to investigate anomalies** | Filtering by a suspicious domain can reveal a compromised mailbox's contact accumulation |
| **Do not use contacts for marketing** | Personal address books are not opted-in lists — using them for bulk email violates spam policy |
| **Review after a mailbox is closed** | When a mailbox is deleted, its contacts remain in the panel — decide whether to keep or clean them |

---

## Troubleshooting

### The export downloads an empty file

- The server has **no contacts** — the CSV will only contain the header row.
- The browser blocked the download — check the browser's download bar.
- The file downloaded but is **not readable** as CSV — check that the file extension is `.csv` and the client can open it.

### The export contains contacts from domains I do not recognize

- The export is **server-wide** — it includes every contact from every domain on the server, not just the domain you are currently viewing.
- Confirm the full list of hosted domains in [List Accounts](List-Accounts) — if any domain there is unexpected, investigate it.

### A contact appears multiple times

- The same contact was added to multiple mailboxes — the panel shows **one row per mailbox per contact**.
- If a single mailbox has **duplicates** of the same contact, the user's client created them (e.g. by adding the contact twice with different display names).
- The duplicates are harmless — every mail client handles duplicate contacts gracefully.

### A contact shows a name but no email, or vice versa

- The user's mail client created the contact with **only a display name** or **only an address**. Most clients allow either.
- The import into another client may handle these records differently — check that the receiving client supports "name-only" or "email-only" entries.

### The search does not find a contact I know exists

- The search matches **Name**, **Email**, and **Domain** — search for a substring of any of these.
- Try a shorter search term — e.g. search for `ahmed` instead of the full `Ahmed Ali`.
- The contact may have been created **after** the page was loaded — reload it.

### The Domain column does not show the contact's own domain

- The Domain column shows the **hosting domain** — the mailbox that owns this contact. The contact's own email domain is in the **Email** column.
- This is intentional — the Domain column is for grouping contacts by mailbox.

---

## Related Pages

| Page | Why |
|---|---|
| [Email Accounts](Email-Accounts) | The mailboxes that own the contacts |
| [Default Address](Default-Address) | Catch-all routing — determines where unrouted mail goes |
| [Forwarders](Forwarders) | Alias rules — unrelated to the address book |
| [Autoresponders](Autoresponders) | Vacation replies — unrelated to the address book |
| [Email Tracking](Email-Tracking) | Track opens and clicks for outbound mail |
| [Undelivered Emails](Undelivered-Emails) | The mail queue |
| [SPF / DKIM](SPF-DKIM) | Authenticate outbound mail — unrelated to the address book |
| [Senders](Senders) | **From:** identities for **bulk campaigns** |
| [Audiences](Audiences) | Target groups for **bulk campaigns** |
| [Recipients](Recipients) | Individual contacts for **bulk campaigns** |
| [Compose](Compose) | Build and send a **bulk campaign** |
| [Spammers](Spammers) | Blocklist for outbound mail |
| [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) | Throttling for outbound mail |

---

## Notes

- **Read-only page** — it lists contacts but does not create or delete them. Contacts are created by the mail clients themselves.
- **The export is server-wide** — the CSV contains every contact from every domain on the server, not just the domain you are viewing.
- **The search box does not filter the export** — it only filters the on-screen table.
- **The CSV is formatted for Outlook** — the standard `Name, E-mail Address` columns import cleanly into Outlook, Gmail, Thunderbird, Apple Contacts, and Google Workspace.
- **The Domain column is the hosting domain, not the contact's own domain** — it identifies the mailbox that owns the contact.
- **The Created Date is when the contact was first added** — useful for identifying recent additions.
- **Contacts are not mailboxes** — a contact is an address someone corresponded with; a mailbox is a storage location that receives mail.
- **Contacts are not bulk-email lists** — using them for marketing is a spam-policy violation.
- **The table columns are all sortable** — use the sort links in the header to order by Name, Email, Domain, or Created Date.
- **The empty state is normal on a fresh server** — contacts accumulate as mail is sent and received.

---

**Last updated:** 2026-11-13