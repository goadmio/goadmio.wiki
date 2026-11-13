# Senders

This page manages the **sender identities** used by the Bulk Email tool — the name and email address that recipients see in the **From:** header of a campaign. Each sender is tied to a hosted domain, so the address you send from must belong to a domain the server already serves.

Location: **Admin Panel → Bulk Email → Senders**

---

## Overview

A bulk campaign needs a **From:** identity that recipients can trust and that passes DMARC alignment. This page creates and stores those identities so they can be reused across campaigns from [Compose](Compose), without retyping them each time.

Each sender has three components:

- **Domain** — which hosted domain the sender address belongs to.
- **Sender Name** — the display name shown in the mail client (e.g. `GoAdmio Newsletter`).
- **Sender Email** — the actual address that appears in the **From:** header (e.g. `news@goadmio.com`).

Use this page to:

- Register a new sender before composing a campaign.
- Search existing senders by name, address, or domain.
- Clean up unused senders so Compose only offers current identities.

> **Note:** A sender is only an **identity** — it does not prove you own the address. Deliverability depends on **SPF, DKIM, and DMARC** being correctly configured for the domain. See [SPF / DKIM](SPF-DKIM).

---

## What the Page Shows

### Add Sender form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Domain** | Dropdown | Must be one of the server's hosted domains | Lists every domain the panel manages (e.g. `goadmio.com`, `gbp.ae`) |
| **Sender Name** | Text | **Required**, max **100** characters | Display name — visible to recipients in the From: line |
| **Sender Email** | Email | **Required**, max **255** characters, valid email | The address that appears in the From: header |
| **Add Sender** | Button | — | Submits the form; the new sender appears in the table below |

> **Tip:** The **Sender Email** domain should match one you can authenticate. Sending as `news@example.com` from a server that does not sign for `example.com` will land in spam or be rejected — see [SPF / DKIM](SPF-DKIM).

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible table rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `sender.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Domain**, **Sender Name**, and **Sender Email**.

### Senders table

| Column | Description |
|---|---|
| **Domain** | The hosted domain the sender belongs to. |
| **Sender Name** | Display name shown to recipients. |
| **Sender Email** | The address used in the From: header. |
| **Created Date** | When the sender was added. |
| *(Action column)* | Reserved — currently empty. |

### Empty state

When no senders exist (or the search matches nothing), the footer shows:

```
Showing 0 of 0 records.
```

The table itself renders **zero rows**. No placeholder row is shown.

---

## How to Add a Sender

1. Open **Admin Panel → Bulk Email → Senders**.
2. **Domain** — pick the hosted domain the sender address belongs to.
3. **Sender Name** — enter the display name. Keep it recognisable so recipients do not mistake the mail for spam.
4. **Sender Email** — enter the full address, e.g. `news@goadmio.com`. It must be a syntactically valid email.
5. Click **Add Sender**.
6. The new sender appears in the table below with today's date in **Created Date**.

> **Note:** The form does not check that the mailbox actually exists — it only validates the email format. A sender pointing to a non-existent address will still be accepted here, but bounces from that address will hurt your sending reputation. Confirm the mailbox exists first — see [Email Accounts](Email-Accounts).

---

## Before You Send

Three things decide whether a sender identity actually delivers:

| Check | Where |
|---|---|
| **SPF record** — declares which servers may send for the domain | [SPF / DKIM](SPF-DKIM) |
| **DKIM signature** — cryptographically signs each message | [SPF / DKIM](SPF-DKIM) |
| **DMARC policy** — tells receivers what to do with failures | DNS, via [DNS Manager](DNS-Manager) |
| **Reverse DNS (PTR)** — must resolve to the server's hostname | Your hosting provider — confirm with [Server Information](Server-Information) |

A sender that passes all four lands in inboxes. A sender that fails any of them — especially DKIM — will be filtered, throttled, or rejected regardless of how it is registered here.

> **Tip:** Before running a large campaign, send a test message to a Gmail and an Outlook address and check the **Authentication-Results** header. If `dkim=fail` or `spf=fail` appears, fix the domain records **before** sending to real recipients.

---

## Relationship to Other Bulk Email Pages

| Page | Relationship |
|---|---|
| **[Senders](Senders)** (this page) | Defines the **From:** identity. Required before composing. |
| **[Audiences](Audiences)** | Groups of contacts, drawn from **Recipients**. |
| **[Recipients](Recipients)** | The actual contact list. |
| **[Compose](Compose)** | Picks a **Sender** and an **Audience** to build a campaign. |

A typical flow:

1. Add contacts — [Recipients](Recipients).
2. Group them — [Audiences](Audiences).
3. Register a From: identity — **Senders** (this page).
4. Build and send the campaign — [Compose](Compose).

---

## Throttling and Limits

Bulk email is subject to the **outgoing sending limits** configured for the server — per-account rate limits, daily caps, and the **Spammers** blocklist all apply. A campaign that exceeds them is queued, throttled, or rejected.

| Control | Where |
|---|---|
| **Per-account sending limits** | [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) |
| **Blocklisted senders** | [Spammers](Spammers) |
| **Global SMTP relay** | [Global SMTP Relay](Global-SMTP-Relay) |

> **Note:** Registering a sender here does **not** bypass these limits. A campaign from a registered sender still counts against the same quota and is subject to the same throttling.

---

## Related Pages

| Page | Why |
|---|---|
| [Audiences](Audiences) | Build the target groups a sender will mail. |
| [Recipients](Recipients) | Manage the contact list itself. |
| [Compose](Compose) | Compose a campaign using a sender. |
| [Email Accounts](Email-Accounts) | Create the mailbox the sender address points to. |
| [SPF / DKIM](SPF-DKIM) | Authenticate the domain so the sender's mail delivers. |
| [Global SMTP Relay](Global-SMTP-Relay) | Route outbound mail through an external relay. |
| [Custom SMTP Relay](Custom-SMTP-Relay) | Per-account relay configuration. |
| [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) | Throttling that applies to bulk sending. |
| [Spammers](Spammers) | Blocklist that can override a registered sender. |
| [DNS Manager](DNS-Manager) | Edit SPF, DKIM, and DMARC records. |
| [Email Tracking](Email-Tracking) | Track opens and clicks for campaigns. |
| [Undelivered Emails](Undelivered-Emails) | Inspect bounces from a campaign. |
| [Email Content Filtering](Email-Content-Filtering) | Content rules that may reject outbound mail. |

---

## Notes

- A sender is an **identity only** — it does not verify that the address exists or that you own it.
- **Sender Email is validated for format**, not for deliverability. A syntactically valid but non-existent address will be accepted and then bounce.
- **Sender Name** is limited to **100** characters; **Sender Email** to **255**.
- The **Domain** dropdown lists only domains the panel manages. To send from an external domain, add it first via [Addon Domains](Addon-Domains) or [Domain Aliases](Domain-Aliases).
- The **Action** column is reserved and currently empty — senders cannot be edited or deleted from this page in the current build.
- The search bar **filters as you type** and also **submits to the server** — both behaviours are active.
- The **Created Date** column is set at creation time and does not change.
- Deliverability depends on **SPF, DKIM, DMARC, and PTR** — not on anything set on this page. See [SPF / DKIM](SPF-DKIM).
- A registered sender is still subject to **sending limits** and the **Spammers** blocklist.