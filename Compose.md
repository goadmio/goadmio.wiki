# Compose

This page creates and sends a **bulk email campaign** — it binds a [Sender](Senders) identity, an [Audience](Audiences) target, and a message body into one unit. When you submit, the campaign is queued for delivery to every recipient in the selected audience.

Location: **Admin Panel → Bulk Email → Compose**

---

## Overview

A campaign is the final step in the Bulk Email workflow. Compose pulls together the three things defined on the other pages:

- **Sender** — the From: identity from [Senders](Senders).
- **Audience** — the target group from [Audiences](Audiences).
- **Message** — the subject line and rich-text body written on this page.

Use this page to:

- Create a new campaign and send it to an audience.
- Write HTML-formatted email with the built-in rich text editor.
- Personalise the message with merge tokens like `[Name]`.
- Review previously composed campaigns in the table below.

> **Note:** A campaign cannot be sent without a **Sender** and an **Audience**. Create both first if the dropdowns are empty.

---

## What the Page Shows

### Campaign form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Audience** | Dropdown | Required for delivery | Populated from [Audiences](Audiences) for the selected domain |
| **Sender** | Dropdown | **Required** | Placeholder is **Select Sender**; populated from [Senders](Senders) |
| **Subject** | Text | **Required**, max **255** characters | The email subject line |
| **Body** | Rich text editor | — | The message body, edited in a WYSIWYG editor |
| **Add Campaign** | Button | — | Submits the form — creates and queues the campaign |

> **Note:** In the current build the **Audience** dropdown renders empty until JavaScript populates it. If the field stays blank, confirm that at least one audience exists on [Audiences](Audiences) for the selected domain.

### Rich Text Editor

The Body field uses **Summernote**, a browser-based WYSIWYG editor. The toolbar provides:

| Group | Buttons |
|---|---|
| **Style** | Bold, Italic, Underline, Remove Font Style |
| **Paragraph** | Unordered list, Ordered list, Paragraph format (align left/center/right/justify, indent/outdent, H1–H6) |
| **Insert** | Link, Picture, Table |
| **View** | Code View — toggle between visual editor and raw HTML |

**Dialogs available:**

| Dialog | Purpose |
|---|---|
| **Insert Link** | Adds a hyperlink — text, URL, open-in-new-window, use-default-protocol |
| **Insert Image** | Adds an inline image — from file upload or URL |
| **Insert Video** | Embeds a video — YouTube, Vimeo, Google Drive, Peertube, DailyMotion, and others |
| **Help** | Lists every keyboard shortcut supported by the editor |

**Keyboard shortcuts** (from the Help dialog):

| Shortcut | Action |
|---|---|
| `Esc` | Close the current dialog |
| `Enter` | Insert paragraph |
| `Cmd/Ctrl + Z` | Undo |
| `Cmd/Ctrl + Shift + Z` | Redo |
| `Tab` / `Shift + Tab` | Indent / outdent |
| `Cmd/Ctrl + B` | Bold |
| `Cmd/Ctrl + I` | Italic |
| `Cmd/Ctrl + U` | Underline |
| `Cmd/Ctrl + Shift + S` | Strikethrough |
| `Cmd/Ctrl + \` | Clear style |
| `Cmd/Ctrl + Shift + L/E/R/J` | Align left / center / right / justify |
| `Cmd/Ctrl + Shift + 7/8` | Toggle unordered / ordered list |
| `Cmd/Ctrl + [` / `]` | Outdent / indent paragraph |
| `Cmd/Ctrl + 0..6` | Paragraph / Heading 1–6 |
| `Cmd/Ctrl + Enter` | Horizontal rule |
| `Cmd/Ctrl + K` | Open Link dialog |

### Search

A full-width search bar sits above the campaign table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `compose.php`) |
| **Clear the field** | Restores the full list |

### Campaigns table

| Column | Description |
|---|---|
| **Domain** | The hosted domain the campaign belongs to. |
| **Subject** | The subject line of the sent campaign. |
| **Audience Name** | The audience the campaign was sent to. |
| **Sent** | Whether the campaign has been sent — value depends on campaign state. |
| *(Action column)* | Reserved — currently empty. |

### Empty state

When no campaigns exist (or the search matches nothing), the footer shows:

```
Showing 0 of  records.
```

> **Note:** The footer currently renders as **"Showing 0 of  records."** — the total count is missing in the current build. This is a display bug, not a functional failure. The table itself is empty when the count is zero.

---

## How to Compose a Campaign

1. Open **Admin Panel → Bulk Email → Compose**.
2. **Audience** — select the target group. If the dropdown is empty, create one first on [Audiences](Audiences) and populate it via [Recipients](Recipients).
3. **Sender** — select the From: identity. If the dropdown is empty, create one first on [Senders](Senders).
4. **Subject** — enter the subject line. Keep it under 255 characters and avoid all-caps or spam-trigger words.
5. **Body** — write the message using the rich text editor.
   - Use the `[Name]` token to personalise each message — it is replaced with the recipient's name from [Recipients](Recipients).
   - Preview using **Code View** to check the raw HTML if formatting looks wrong.
6. Click **Add Campaign**.
7. The campaign appears in the table below with its subject, audience, and send status.

> **Warning:** Submitting the form **queues the campaign for delivery**. There is no separate "send" confirmation step in the current build — once submitted, the campaign will be delivered according to the server's sending schedule and the [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits). Test with a small audience first before running a large campaign.

---

## Personalisation Tokens

The body supports **merge tokens** that are replaced per recipient at send time. The default token shown in the placeholder is `[Name]`, which maps to the **Recipient Name** column from [Recipients](Recipients).

| Token | Replaced with |
|---|---|
| `[Name]` | The recipient's name from [Recipients](Recipients) |
| `[Email]` | The recipient's email address (confirm in your build — not visible in the current markup) |

> **Tip:** If a recipient has no name (only an email address in [Recipients](Recipients)), the `[Name]` token may render empty or as the raw email address depending on the server. Ensure every recipient has a name before relying on the token.

---

## Relationship to Other Bulk Email Pages

| Page | Relationship |
|---|---|
| **[Senders](Senders)** | Defines the **From:** identity — required on this page. |
| **[Audiences](Audiences)** | Defines the **target group** — required on this page. |
| **[Recipients](Recipients)** | Supplies the individual contacts within the audience. |
| **[Compose](Compose)** (this page) | Binds Sender + Audience + Message into a campaign. |

A typical flow:

1. Register a From: identity — [Senders](Senders).
2. Create a target group — [Audiences](Audiences).
3. Add contacts to the group — [Recipients](Recipients).
4. **Build and send the campaign** — **Compose** (this page).

---

## Before You Send

Deliverability depends on the **domain configuration** — not on this page. If the domain records are wrong, the campaign lands in spam regardless of how well it is composed.

| Check | Where |
|---|---|
| **SPF record** — declares which servers may send for the domain | [SPF / DKIM](SPF-DKIM) |
| **DKIM signature** — cryptographically signs each message | [SPF / DKIM](SPF-DKIM) |
| **DMARC policy** — tells receivers what to do with failures | DNS, via [DNS Manager](DNS-Manager) |
| **Reverse DNS (PTR)** — must resolve to the server's hostname | Your hosting provider — confirm with [Server Information](Server-Information) |
| **Sender mailbox exists** — the From: address is a valid mailbox | [Email Accounts](Email-Accounts) |

> **Tip:** Send a **test campaign** to a small internal audience (one or two addresses you control on Gmail and Outlook) before running a large one. Check the **Authentication-Results** header — `spf=pass` and `dkim=pass` mean the domain is authenticated correctly.

---

## Content and Deliverability

What you write in **Subject** and **Body** affects whether the message reaches the inbox or the spam folder — and in some cases whether it is rejected outright.

| Factor | What to do |
|---|---|
| **Subject line** | Avoid all-caps, excessive `!!!`, and known spam phrases. Keep under 60 characters for good mobile display. |
| **Body text-to-image ratio** | Include real text — not just an image. A single image with no text is a spam signal. |
| **Links** | Use real, reputable URLs. Shortened or redirecting links raise suspicion. |
| **List-Unsubscribe** | If the server supports it, add an unsubscribe link — required for bulk mail under Gmail/Yahoo bulk sender rules. |
| **Content Filtering** | Check the server's rules in [Email Content Filtering](Email-Content-Filtering) — some phrases may be blocked. |
| **Attachments** | Not available in the current editor — use links to hosted files instead. |

---

## Throttling and Limits

Every recipient in the audience receives the campaign, and delivery is subject to the **outgoing sending limits** configured for the server.

| Control | Where |
|---|---|
| **Per-account sending limits** | [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) |
| **Blocklisted senders** | [Spammers](Spammers) |
| **Global SMTP relay** | [Global SMTP Relay](Global-SMTP-Relay) |

> **Note:** A large audience does not raise the sending limit. A campaign to 10,000 recipients will be **queued and delivered in batches** according to the throttle, not sent all at once.

---

## Related Pages

| Page | Why |
|---|---|
| [Senders](Senders) | Define the From: identity this page requires. |
| [Audiences](Audiences) | Define the target group this page sends to. |
| [Recipients](Recipients) | Populate the audience with contacts. |
| [Email Accounts](Email-Accounts) | Create the mailbox behind the sender address. |
| [SPF / DKIM](SPF-DKIM) | Authenticate the domain so bulk mail delivers. |
| [DNS Manager](DNS-Manager) | Edit SPF, DKIM, and DMARC records. |
| [Global SMTP Relay](Global-SMTP-Relay) | Route outbound mail through an external relay. |
| [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) | Throttling that applies to every campaign. |
| [Spammers](Spammers) | Blocklist that can override a registered sender. |
| [Email Tracking](Email-Tracking) | Track opens and clicks per campaign. |
| [Undelivered Emails](Undelivered-Emails) | Inspect bounces from a sent campaign. |
| [Email Content Filtering](Email-Content-Filtering) | Content rules that may reject outbound mail. |
| [Email Tracking](Email-Tracking) | Measure the campaign's performance after sending. |

---

## Notes

- Submitting the form **creates and queues the campaign** — there is no separate "preview and send" confirmation.
- The **Audience** dropdown renders empty until JavaScript populates it — confirm audiences exist on [Audiences](Audiences) first.
- The **Sender** dropdown is `required` — the form will not submit without a sender selected.
- **Subject** is limited to **255** characters.
- The body editor is **Summernote 0.8.20** — it supports rich text, HTML source view (Code View), and inline images.
- The **`[Name]` token** is replaced with the recipient's name at send time. Recipients without a name may render the token literally or as the email address — ensure names are populated in [Recipients](Recipients).
- The campaigns table shows **sent status** in the **Sent** column — value depends on campaign state.
- The **Action** column is reserved and currently empty — campaigns cannot be edited or resent from this page in the current build.
- The footer renders as **"Showing 0 of  records."** — the total count is missing in the current build. Cosmetic display bug; the table itself is functional.
- **Attachments are not supported** in the current editor — host files elsewhere and link to them in the body.
- A campaign is still subject to **sending limits** and the **Spammers** blocklist — composing it does not bypass either.
- **Test with a small audience first** — send to one or two internal addresses and check deliverability before running a large campaign.