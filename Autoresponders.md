# Autoresponders

This page explains the **Autoresponders** feature in GoAdmio. It lets you set up an **automatic reply** (vacation message) for a mailbox — so anyone who emails the address while you're away receives a pre-written message.

Location: **Admin Panel → Email → Autoresponders**  
Location (User Panel): **Email → Autoresponders**

---

## Overview

An **autoresponder** (also called a **vacation responder**) automatically replies to every message sent to a specific mailbox during a date range. It is typically used when:

- An employee is on vacation or leave
- A mailbox is temporarily unmonitored
- You want senders to know an address is still valid but replies will be slow

Each autoresponder is tied to a **single mailbox** and has:

- A **subject** line
- A **message** body
- An optional **First Day** / **Last Day** date range
- An **on/off** switch

> **Note:** An autoresponder sends a reply to **each incoming message**. It does not forward or store mail differently — the mailbox still receives the message normally.

---

## Create an Autoresponder

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Email → Autoresponders**.
3. In the **Email** field:
   - Enter the **local part** (e.g., `alice`) — the mailbox that will auto-reply.
   - Select the **Domain** from the dropdown (e.g., `example.com`).
   - The full address becomes `alice@example.com`.
4. In **Subject**, enter the reply's subject line (e.g., `Out of office — back on Monday`).
5. In **Message**, enter the reply body — the text the sender will see.
6. Optionally set **First Day** and **Last Day** (the date range during which the autoresponder is active).
7. Choose the mode:
   - **Vacation responder off** — disables the autoresponder.
   - **Vacation responder on** — enables it.
8. Click **Create**.

The autoresponder appears in the list below the form.

> **Tip:** If you want the autoresponder to run indefinitely, leave **First Day** and **Last Day** blank. If you want it to run only during a specific trip or leave, set both dates.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Email** | The local part of the mailbox (e.g., `alice`), followed by the **Domain** dropdown. | The mailbox that will auto-reply. |
| **Subject** | The subject line of the automatic reply. | Required. |
| **Message** | The body of the automatic reply. | The text the sender will see. |
| **First Day** | The date the autoresponder should start (optional). | Leave blank to start immediately. |
| **Last Day** | The date the autoresponder should stop (optional). | Leave blank to run indefinitely. |
| **Vacation responder off / on** | Enables or disables the autoresponder. | Choose **on** to activate. |

> **Note:** The **Subject** field is required. If you leave it blank, the autoresponder cannot be saved.

---

## First Day / Last Day

The **First Day** and **Last Day** fields define the **active window** for the autoresponder:

| Field | Behavior |
|---|---|
| **First Day** blank | The autoresponder starts as soon as it is enabled. |
| **Last Day** blank | The autoresponder runs indefinitely (until you disable it). |
| **Both set** | Replies are sent only between those dates (inclusive). |
| **Both blank** | Replies are sent from the moment it is enabled, indefinitely. |

> **Tip:** For a planned absence, set **First Day** to the first day you're away and **Last Day** to the last day. The autoresponder stops automatically after **Last Day** — no need to remember to turn it off.

---

## Vacation Responder On / Off

The two radio buttons control whether the autoresponder is active:

| Mode | Behavior |
|---|---|
| **Vacation responder off** | The autoresponder is saved but **inactive** — no replies are sent. |
| **Vacation responder on** | The autoresponder is **active** — replies are sent during the date range. |

> **Tip:** To temporarily pause a responder without deleting it, set it to **off**, then switch it back to **on** when you return.

---

## Existing Autoresponders

Below the form, a table lists all autoresponders configured for the domains on the account/server:

| Column | Description |
|---|---|
| **Email** | The mailbox that has an autoresponder (e.g., `alice@example.com`). |
| **Subject** | The subject line of the automatic reply. |
| **First Day** | When the responder starts. |
| **Last Day** | When the responder ends. |
| **Status** | Whether the responder is **on** or **off**. |
| **Actions** | Edit or delete the responder (if available). |

The footer shows how many records exist, e.g., *"Showing 0 of 0 records."*

---

## Good Autoresponder Messages

A good vacation reply tells the sender:

- That the mailbox is not being actively monitored
- **When** you will be back (or an estimated delay)
- **Who** to contact in the meantime (if urgent)
- Whether their message will be read on your return

**Example:**

Subject: Out of office — back on Monday, 17 Nov

Hi,

Thank you for your email. I am currently out of the office and will return on Monday, 17 November. I will reply to your message as soon as possible after my return.

For urgent matters, please contact support@example.com.

Best regards,
Alice


> **Tip:** Keep the message short and specific. Avoid promising a reply time you can't keep.

---

## Autoresponder vs. Forwarder vs. Default Address

| Feature | Purpose |
|---|---|
| **Autoresponder** | **Automatically replies** to senders from a specific mailbox |
| **Forwarder** | **Redirects** mail from a specific address to other mailboxes |
| **Default Address** | **Catches** all unrouted mail for a domain |

> **Note:** These can be combined. For example, a **forwarder** can redirect `sales@` to your personal inbox, and an **autoresponder** on `sales@` can tell senders you're away.

---

## Warnings

> **Warning:** Do **not** set an autoresponder that replies to **automated** messages (e.g., newsletters, mailing-list mail). Many services send mail from `no-reply@` addresses, and replying can create **mail loops** — where your responder replies to a message, which triggers another reply, and so on.

> **Tip:** Most autoresponder implementations detect and skip automated senders (e.g., `Auto-Submitted` headers, mailing lists). Still, avoid enabling an autoresponder on addresses that receive a lot of automated mail.

---

## After Creating

- **Test it:** Send a test message to the mailbox and confirm the automatic reply arrives.
- **Check SPF / DKIM:** Ensure the domain's authentication is correct so the reply is not rejected. See [SPF / DKIM](SPF-DKIM).
- **Set an end date:** If the responder is for a planned absence, set **Last Day** so it stops automatically.
- **Turn off on return:** If you left the responder **on** without a **Last Day**, remember to switch it to **off** when you're back.

---

## Related

- [Email Accounts](Email-Accounts) — create and manage mailboxes
- [Forwarders](Forwarders) — redirect mail from specific addresses
- [Default Address](Default-Address) — catch-all for unrouted mail
- [Undelivered Emails](Undelivered-Emails) — inspect bounced mail
- [IP Spam Filter](IP-Spam-Filter) — spam blocking
- [SPF / DKIM](SPF-DKIM) — mail authentication
- [Command Reference](Command-Reference)

---

*Need to script autoresponder management? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*