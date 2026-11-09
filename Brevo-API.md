# Brevo API

This page explains the **Brevo API** feature in GoAdmio. It routes outgoing email from **Roundcube webmail** through the Brevo API — instead of the server's default SMTP — for improved deliverability.

Location: **Admin Panel → Email → Brevo API**

---

## Overview

When enabled, outgoing emails from **Roundcube** are routed through the **Brevo API** for improved deliverability, as long as credits are available. If credits run out, the system automatically falls back to the server's default SMTP configuration — without interrupting email flow.

> **Important:** This feature is **automatically disabled** for any domain that has a [Custom SMTP Relay](Custom-SMTP-Relay) or [Roundcube Custom SMTP](Roundcube-Custom-SMTP) configuration assigned.

> **Note:** This feature works **exclusively with Roundcube**. For SnappyMail or mail client apps like Outlook, use [Custom SMTP Relay](Custom-SMTP-Relay) instead.

---

## Prerequisites

To use Brevo API, the following must be in place:

1. **The domain is verified in Brevo** — including **SPF**, **DKIM**, and tracking domain setup. See [SPF / DKIM](SPF-DKIM).
2. **The server's public IP is whitelisted** in your Brevo account.

> **Tip:** If your domain isn't verified or your IP hasn't been added yet, Roundcube will continue sending email normally using the server's default SMTP configuration until all prerequisites are met.

---

## Actions

The page provides two shortcut buttons that open Brevo directly:

| Button | Opens | Purpose |
|---|---|---|
| **Authorize IP Address** | `https://app.brevo.com/security/authorised_ips` | Whitelist the server's public IP in Brevo. |
| **Add Domain** | `https://app.brevo.com/senders/domain/list` | Add and verify the sending domain in Brevo. |

---

## Form Fields

| Field | Description | Editable |
|---|---|---|
| **Brevo API Key** | Your Brevo API key (starts with `xkeysib-`). | ✅ Yes |
| **Email Credits** | Remaining Brevo email credits. | ❌ Read-only |
| **IPv4** | The server's public IPv4 address (must be whitelisted in Brevo). | ❌ Read-only |
| **IPv6** | The server's public IPv6 address (must be whitelisted in Brevo). | ❌ Read-only |

### Brevo API Key

Enter your Brevo API key. It is saved immediately when you leave the field — there is no Save button.

> **Tip:** Get your API key from the Brevo dashboard: **Settings → SMTP & API → API Keys**. Use a key with the appropriate permissions for transactional email.

### Email Credits

Shows how many email credits remain on your Brevo account. When credits run out, Roundcube falls back to the server's default SMTP.

### IPv4 / IPv6

Show the server's public IP addresses. These must be whitelisted in Brevo for the API to work.

> **Tip:** Use the **Authorize IP Address** button to open the Brevo IP whitelist page directly.

---

## How It Works

When the Brevo API is configured:

1. A user sends a message via **Roundcube webmail** on a domain without a custom SMTP relay.
2. GoAdmio sends the message through the **Brevo API** (instead of local Postfix).
3. Brevo accepts the message and delivers it to the recipient.
4. If Brevo credits run out, or the API fails, Roundcube falls back to the **server's default SMTP** configuration automatically.

> **Note:** Only **outgoing Roundcube mail** is affected. Incoming mail is still delivered to local Postfix/Dovecot. Domains with a custom SMTP relay are excluded automatically.

---

## Brevo API vs. Other Relay Settings

| Setting | Scope | Affects |
|---|---|---|
| **Brevo API** (this page) | Per domain (Roundcube only) | Roundcube mail from domains without a custom SMTP |
| [Custom SMTP Relay](Custom-SMTP-Relay) | Per domain | All outgoing mail from that domain |
| [Global SMTP Relay](Global-SMTP-Relay) | Server-wide | All outgoing mail via Postfix |
| [Roundcube Global SMTP](Roundcube-Global-SMTP) | Server-wide | Roundcube webmail only |
| [Roundcube Custom SMTP](Roundcube-Custom-SMTP) | Per domain | Roundcube webmail for that domain |

> **Tip:** Use **Brevo API** when you want Brevo's deliverability for webmail, with automatic fallback and without changing Postfix. Use **Custom SMTP Relay** when you want Brevo to handle **all** mail from a domain (including PHP and mail clients).

---

## Related

- [Custom SMTP Relay](Custom-SMTP-Relay) — per-domain relay for all mail
- [Global SMTP Relay](Global-SMTP-Relay) — server-wide relay
- [Roundcube Global SMTP](Roundcube-Global-SMTP) — webmail-only global relay
- [Roundcube Custom SMTP](Roundcube-Custom-SMTP) — webmail-only per-domain relay
- [SPF / DKIM](SPF-DKIM) — mail authentication
- [DNS Manager](DNS-Manager) — DNS records for the domain
- [Undelivered Emails](Undelivered-Emails) — inspect bounced mail
- [Outgoing Email Sending Limits](Outgoing-Email-Limits)
- [Command Reference](Command-Reference)

---

*Need to script Brevo API changes? See the [Command Reference](Command-Reference) — `/go/checkmail` verifies mail connectivity.*