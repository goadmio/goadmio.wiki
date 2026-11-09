# Forwarders

This page explains the **Forwarders** feature in GoAdmio. It lets you forward mail sent to a specific address on a domain to one or more destination mailboxes — either keeping a copy on the server or discarding it and rejecting the message back to the sender.

Location: **Admin Panel → Email → Forwarders**  
Location (User Panel): **Email → Forwarders**

---

## Overview

A **forwarder** redirects mail sent to a specific email address (e.g., `sales@example.com`) to one or more other addresses (e.g., `alice@example.com`, `bob@gmail.com`). This is useful when:

- Multiple people should receive mail for one role address (e.g., `support@`)
- Mail for a former employee should reach someone else
- A domain's address should also reach an external mailbox (Gmail, Outlook, another server)

Each forwarder is tied to a **single address on a domain** and points to **one or more destinations**. Unlike the [Default Address](Default-Address) (catch-all), a forwarder applies only to the **specific address** you define.

> **Note:** A forwarder and a mailbox are separate things. If you create a forwarder for `info@example.com`, it **forwards** the mail — it does not create a mailbox that stores the mail. To both store and forward, use **Keep a Copy**.

---

## Forwarder vs. Default Address

| Feature | Forwarder | Default Address (Catch-all) |
|---|---|---|
| **Scope** | A **specific** address | **All** unrouted addresses |
| **Destination** | One or more, per forwarder | One mailbox |
| **Trigger** | Mail to the defined address | Mail to **non-existent** addresses |
| **Use case** | Routing a known address to other mailboxes | Safety net for typos / invalid addresses |

> **Tip:** Use **forwarders** for known addresses and a **default address** as a safety net for everything else. They complement each other.

---

## Create a Forwarder

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Email → Forwarders**.
3. In the **Email** field:
   - Enter the **local part** (e.g., `sales`) — the address that will be forwarded.
   - Select the **Domain** from the dropdown (e.g., `example.com`).
   - The full source address becomes `sales@example.com`.
4. In **Forward To**, enter one or more destination addresses:
   - Separate multiple addresses with commas.
   - Example: `alice@example.com,bob@gmail.com`.
5. Choose the forwarding behavior:
   - **Keep a Copy** — delivers to the destination **and** keeps a copy in the local mailbox.
   - **Discard and Send Error to The Sender** — rejects the message and bounces an error back to the sender (see below).
6. Click **Add Forwarder**.

The forwarder is created and appears in the list below the form.

> **Tip:** If you need to deliver the mail to a **local mailbox** (e.g., `sales@example.com` itself is a real mailbox), enable **Keep a Copy** so the local copy is preserved.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Email** | The local part of the address to forward (e.g., `sales`), followed by the **Domain** dropdown. | Only the prefix is entered; the domain is selected. |
| **Forward To** | One or more destination addresses, comma-separated. | Example: `alice@example.com,bob@gmail.com`. |
| **Keep a Copy** | Delivers the mail to the destinations **and** keeps a copy in the local mailbox. | Useful when you want both delivery and a local record. |
| **Discard and Send Error to The Sender** | Rejects the message and sends a bounce/error back to the sender. | When checked, reveals the **Failure Message** field. |
| **Failure Message** | The text the sender sees in the bounce. Default: `No such person at this address.` | Only shown when **Discard and Send Error to The Sender** is enabled. |

> **Note:** **Keep a Copy** and **Discard and Send Error to The Sender** are essentially opposite behaviors. Choose **Keep a Copy** to preserve mail locally; choose **Discard and Send Error** to reject the message outright.

---

## Keep a Copy

When **Keep a Copy** is enabled:

- Mail is delivered to the destinations in **Forward To**.
- A copy is also kept in the **local mailbox** for that address, so it can be read via webmail or IMAP.

Use this when you want the destination to receive the mail **and** keep an archive or backup on the server.

> **Tip:** Keeping a copy increases disk usage over time. If you only need the destination to receive the mail, leave **Keep a Copy** off.

---

## Discard and Send Error to The Sender

When **Discard and Send Error to The Sender** is enabled:

- The mail is **rejected**.
- A **failure message** is sent back to the sender.
- The **Failure Message** field appears, letting you customize the text the sender sees.

> **Warning:** **Discard and Send Error** does **not** deliver the message anywhere — it rejects it entirely. Use this only when you want senders to know the address is not valid (e.g., a decommissioned address that should not be used).

> **Tip:** The **Failure Message** is what the **sender** sees in the bounce. Keep it clear and professional — e.g., `This address is no longer monitored. Please contact support@example.com.`

---

## Existing Forwarders

Below the form, a table lists all forwarders configured for the domains on the account/server:

| Column | Description |
|---|---|
| **Email** | The source address being forwarded (e.g., `sales@example.com`). |
| **Forward To** | Where the mail is sent. |
| **Domain** | The domain the source address belongs to. |
| **Keep a Copy** | Whether a local copy is preserved. |
| **Discard** | Whether the message is rejected (Discard and Send Error enabled). |
| **Actions** | Edit or delete the forwarder (if available). |

The footer shows how many records exist, e.g., *"Showing 0 of 0 records."*

---

## Search for a Forwarder

Use the **Search** box at the top of the list:

1. Type part of an email address, destination, or domain.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## After Creating

- **Test it:** Send a test message to the source address and confirm it arrives at the destination.
- **SPF / DKIM:** If forwarding to an external address, ensure the domain's authentication is correct so the forwarded mail is not rejected downstream. See [SPF / DKIM](SPF-DKIM).
- **Avoid loops:** Do not forward an address to itself or create a chain of forwarders that loops back — this can cause mail loops and duplicate delivery.
- **Monitor storage:** If **Keep a Copy** is enabled, watch disk usage — local copies accumulate over time. See [Initial Quota Setup](Initial-Quota-Setup).

---

## Related

- [Email Accounts](Email-Accounts) — create and manage mailboxes
- [Default Address](Default-Address) — catch-all for unrouted mail
- [Autoresponders](Autoresponders) — automatic replies
- [Undelivered Emails](Undelivered-Emails) — inspect and clean bounced mail
- [IP Spam Filter](IP-Spam-Filter) — spam blocking
- [SPF / DKIM](SPF-DKIM) — mail authentication
- [Command Reference](Command-Reference)

---

*Need to script forwarder management? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*