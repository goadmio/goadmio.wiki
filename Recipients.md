# Recipients

This page manages the **individual contacts** used by the Bulk Email tool. Each recipient belongs to one audience and carries a name and an email address. Unlike [Senders](Senders) and [Audiences](Audiences), this page accepts **many recipients at once** — paste a list and the server creates one record per line.

Location: **Admin Panel → Bulk Email → Recipients**

---

## Overview

A recipient is the final destination of a campaign — the actual person who receives the message. Every recipient is assigned to exactly one audience and has three attributes:

- **Domain** — the hosted domain the recipient belongs to.
- **Audience** — the named group the recipient is a member of.
- **Name** and **Email** — the contact details used when sending.

Use this page to:

- Bulk-import contacts into an audience.
- Search existing recipients by name, email, domain, or audience.
- Populate an audience before composing a campaign.

> **Note:** An audience must exist before you can add recipients to it. Create one first on [Audiences](Audiences) — the **Audience** dropdown on this page is empty until then.

---

## What the Page Shows

### Add Recipient form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Domain** | Dropdown | Must be one of the server's hosted domains | Lists every domain the panel manages (e.g. `goadmio.com`, `gbp.ae`) |
| **Audience** | Dropdown | **Required** | Populated from the audiences created on [Audiences](Audiences) for the selected domain. Placeholder is **Select Audience**. |
| **Recipients** | Textarea | Multi-line | **One recipient per line** — format `Name,Email` |
| **Add Recipient** | Button | — | Submits the form; each line becomes a separate recipient record |

**Format of the Recipients textarea:**

```
Name,Email
Ahmed Ali,ahmed@example.com
Sara Mohamed,sara@example.com
```

Each line has two comma-separated fields:

1. **Name** — the display name of the contact.
2. **Email** — the address the campaign is delivered to.

> **Tip:** The textarea is designed for **bulk entry**. Paste a list from a spreadsheet (copy two columns) or from a CSV export — each line is parsed into a recipient.

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible table rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `recipient.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Domain**, **Audience Name**, **Recipient Name**, and **Recipient Email**.

### Recipients table

| Column | Description |
|---|---|
| **Domain** | The hosted domain the recipient belongs to. |
| **Audience Name** | The audience the recipient is assigned to. |
| **Recipient Name** | The contact's display name. |
| **Recipient Email** | The contact's email address. |
| **Created Date** | When the recipient was added. |
| *(Action column)* | Reserved — currently empty. |

### Empty state

When no recipients exist (or the search matches nothing), the footer shows:

```
Showing 0 of 0 records.
```

The table itself renders **zero rows**. No placeholder row is shown.

---

## How to Add Recipients

1. Open **Admin Panel → Bulk Email → Recipients**.
2. **Domain** — pick the hosted domain the recipients belong to.
3. **Audience** — pick the target audience. If the list is empty, create one first on [Audiences](Audiences).
4. **Recipients** — paste the contacts, one per line, in `Name,Email` format.
5. Click **Add Recipient**.
6. Each line becomes a separate row in the table below with today's date in **Created Date**.

> **Note:** The form does **not** de-duplicate. Pasting the same address twice creates two recipient records — and a campaign to that audience will send **two copies** to that address. Check your list before submitting.

---

## Validating the Input

The textarea is free-form and parsed line by line. A line that does not match `Name,Email` is rejected or misparsed — the exact behaviour depends on the server, but a bad line can prevent the whole batch from being imported cleanly.

Before submitting, check for:

| Issue | What happens |
|---|---|
| **Line without a comma** | Treated as invalid — the recipient is not created. |
| **Line with more than one comma** | The parser expects exactly two fields; the email field may include the extra text and fail validation. |
| **Trailing or leading spaces** | Trim them — some parsers keep the space in the name or email. |
| **Quoted names containing commas** | Not supported in the simple `Name,Email` format. |
| **Empty lines** | Usually ignored, but some importers create a blank record. |
| **Invalid email format** | Rejected — the record is not created. |
| **Duplicate address** | **Accepted** — a duplicate is created unless you remove it first. |

> **Tip:** Test the paste with a **single line** first. If it imports correctly, submit the full list.

---

## After Adding Recipients

A recipient is now usable for a campaign:

| Step | Page |
|---|---|
| **1. Register a From: identity** | [Senders](Senders) |
| **2. Compose and send** the campaign | [Compose](Compose) |

> **Tip:** Compose targets an **audience**, not individual recipients. Every recipient assigned to the audience receives the campaign — so confirm the audience membership before sending.

---

## Relationship to Other Bulk Email Pages

| Page | Relationship |
|---|---|
| **[Senders](Senders)** | Defines the **From:** identity used in the campaign. |
| **[Audiences](Audiences)** | Defines the **target group** — the To: list. |
| **[Recipients](Recipients)** (this page) | The actual contacts — assigned to audiences here. |
| **[Compose](Compose)** | Selects one **Sender** and one **Audience** to build a campaign. |

A typical flow:

1. Register a From: identity — [Senders](Senders).
2. Create a target group — [Audiences](Audiences).
3. **Add contacts to the group** — **Recipients** (this page).
4. Build and send the campaign — [Compose](Compose).

---

## Throttling and Limits

Every recipient in an audience receives the message, and delivery is subject to the **outgoing sending limits** configured for the server — per-account rate limits, daily caps, and the **Spammers** blocklist all apply.

| Control | Where |
|---|---|
| **Per-account sending limits** | [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) |
| **Blocklisted senders** | [Spammers](Spammers) |
| **Global SMTP relay** | [Global SMTP Relay](Global-SMTP-Relay) |

> **Note:** A large recipient list still counts against the same quota and is subject to the same throttling. Adding 10,000 recipients does not raise the sending limit.

---

## Related Pages

| Page | Why |
|---|---|
| [Senders](Senders) | Define the From: identity a campaign is sent as. |
| [Audiences](Audiences) | Create the group a recipient belongs to. |
| [Compose](Compose) | Compose a campaign targeting a recipient's audience. |
| [Email Accounts](Email-Accounts) | Create the mailbox behind the sender address. |
| [SPF / DKIM](SPF-DKIM) | Authenticate the domain so bulk mail delivers. |
| [Global SMTP Relay](Global-SMTP-Relay) | Route outbound mail through an external relay. |
| [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) | Throttling that applies to bulk sending. |
| [Spammers](Spammers) | Blocklist that can override a registered sender. |
| [Email Tracking](Email-Tracking) | Track opens and clicks per recipient. |
| [Undelivered Emails](Undelivered-Emails) | Inspect bounces from a campaign. |
| [Email Content Filtering](Email-Content-Filtering) | Content rules that may reject outbound mail. |

---

## Notes

- The **Audience** dropdown is populated from [Audiences](Audiences). If it shows only **Select Audience**, create an audience first.
- The **Recipients** textarea accepts **multiple contacts per submit** — one `Name,Email` pair per line.
- The form does **not** de-duplicate. The same address can be added twice, and a campaign to that audience sends two copies.
- **Names containing commas** are not supported by the simple `Name,Email` format.
- Recipient **email addresses are validated for format** — invalid ones are rejected.
- The **Action** column is reserved and currently empty — recipients cannot be edited or deleted from this page in the current build.
- The table shows the **audience each recipient belongs to**, so you can see at a glance whether a contact is assigned correctly.
- The search bar **filters as you type** and also **submits to the server** — both behaviours are active.
- A recipient with no audience cannot be targeted by a campaign — every recipient must be assigned to an audience.