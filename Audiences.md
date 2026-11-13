# Audiences

This page manages the **audiences** used by the Bulk Email tool — named groups of recipients that campaigns are sent to. An audience belongs to one hosted domain and acts as the target list for a campaign composed in [Compose](Compose).

Location: **Admin Panel → Bulk Email → Audiences**

---

## Overview

A bulk campaign needs a **target** — the list of contacts who receive the message. This page creates and names those targets, but it does **not** add contacts to them. Membership is set on the [Recipients](Recipients) page, where each contact is assigned to an audience.

Each audience has two attributes:

- **Domain** — the hosted domain the audience belongs to.
- **Audience Name** — a label that identifies the group in Compose (e.g. `newsletter`, `customers`, `leads`).

Use this page to:

- Register a new audience before sending a campaign.
- Search existing audiences by name or domain.
- Keep the list of audiences tidy so Compose only offers current groups.

> **Note:** An audience is a **container**, not a contact list. Creating one here does not add any recipients. Populate it from [Recipients](Recipients) before composing a campaign.

---

## What the Page Shows

### Add Audience form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Domain** | Dropdown | Must be one of the server's hosted domains | Lists every domain the panel manages (e.g. `goadmio.com`, `gbp.ae`) |
| **Audience Name** | Text | **Required**, max **100** characters | Label used in Compose to select the target |
| **Add Audience** | Button | — | Submits the form; the new audience appears in the table below |

> **Tip:** Audience names are selected by dropdown in [Compose](Compose). Use names that are short and distinct — `newsletter`, `customers`, `leads` — rather than long free-form sentences.

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible table rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `audience.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Domain** and **Audience Name**.

### Audiences table

| Column | Description |
|---|---|
| **Domain** | The hosted domain the audience belongs to. |
| **Audience Name** | The label identifying the group. |
| *(Action column)* | Reserved — currently empty. |

The table does **not** show a **member count** or **created date**. To see how many contacts belong to an audience, use [Recipients](Recipients) and filter by audience.

### Empty state

When no audiences exist (or the search matches nothing), the footer shows:

```
Showing 0 of 0 records.
```

The table itself renders **zero rows**. No placeholder row is shown.

---

## How to Add an Audience

1. Open **Admin Panel → Bulk Email → Audiences**.
2. **Domain** — pick the hosted domain the audience belongs to.
3. **Audience Name** — enter a short, distinct label. Avoid names you might want to reuse with a different meaning.
4. Click **Add Audience**.
5. The new audience appears in the table below.

> **Note:** The form does not check for duplicate names. Adding two audiences called `newsletter` on the same domain will create two separate groups that are hard to tell apart in Compose. Choose names carefully on first entry.

---

## After Creating an Audience

An empty audience cannot receive a campaign. The next steps are:

| Step | Page |
|---|---|
| **1. Add contacts** to the audience | [Recipients](Recipients) |
| **2. Register a From: identity** | [Senders](Senders) |
| **3. Compose and send** the campaign | [Compose](Compose) |

> **Tip:** If Compose offers an audience but the send fails with "no recipients", the audience exists but is empty — assign contacts to it from [Recipients](Recipients).

---

## Relationship to Other Bulk Email Pages

| Page | Relationship |
|---|---|
| **[Senders](Senders)** | Defines the **From:** identity used in the campaign. |
| **[Audiences](Audiences)** (this page) | Defines the **target group** — the To: list. |
| **[Recipients](Recipients)** | The actual contacts — assigned to audiences here. |
| **[Compose](Compose)** | Selects one **Sender** and one **Audience** to build a campaign. |

A typical flow:

1. Register a From: identity — [Senders](Senders).
2. Create a target group — **Audiences** (this page).
3. Add contacts to the group — [Recipients](Recipients).
4. Build and send the campaign — [Compose](Compose).

---

## Throttling and Limits

Bulk sending from an audience is subject to the **outgoing sending limits** configured for the server — per-account rate limits, daily caps, and the **Spammers** blocklist all apply.

| Control | Where |
|---|---|
| **Per-account sending limits** | [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) |
| **Blocklisted senders** | [Spammers](Spammers) |
| **Global SMTP relay** | [Global SMTP Relay](Global-SMTP-Relay) |

> **Note:** The size of an audience does **not** override these limits. A large audience still counts against the same quota and is subject to the same throttling.

---

## Related Pages

| Page | Why |
|---|---|
| [Senders](Senders) | Define the From: identity a campaign is sent as. |
| [Recipients](Recipients) | Add and assign contacts to an audience. |
| [Compose](Compose) | Compose a campaign using an audience. |
| [Email Accounts](Email-Accounts) | Create the mailbox behind the sender address. |
| [SPF / DKIM](SPF-DKIM) | Authenticate the domain so bulk mail delivers. |
| [Global SMTP Relay](Global-SMTP-Relay) | Route outbound mail through an external relay. |
| [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) | Throttling that applies to bulk sending. |
| [Spammers](Spammers) | Blocklist that can override a registered sender. |
| [Email Tracking](Email-Tracking) | Track opens and clicks for campaigns. |
| [Undelivered Emails](Undelivered-Emails) | Inspect bounces from a campaign. |
| [Email Content Filtering](Email-Content-Filtering) | Content rules that may reject outbound mail. |

---

## Notes

- An audience is a **named container** — it does not hold contacts by itself. Membership is set on [Recipients](Recipients).
- The **Audience Name** is limited to **100** characters.
- The **Domain** dropdown lists only domains the panel manages. To target an external domain, add it first via [Addon Domains](Addon-Domains) or [Domain Aliases](Domain-Aliases).
- The **Action** column is reserved and currently empty — audiences cannot be edited or deleted from this page in the current build.
- The table does **not** show a member count or created date — use [Recipients](Recipients) for membership information.
- The search bar **filters as you type** and also **submits to the server** — both behaviours are active.
- Duplicate audience names are not blocked by the form — two audiences with the same name on the same domain can be created and are hard to distinguish in Compose.
- An empty audience is selectable in Compose but will fail to send — populate it from [Recipients](Recipients) first.