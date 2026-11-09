# Roundcube Custom SMTP

This page explains the **Roundcube Custom SMTP** feature in GoAdmio. It lets each domain on the server send outgoing email **through Roundcube webmail** using its **own custom SMTP configuration** — host, port, username, password — independently of other domains.

Location: **Admin Panel → Email → Roundcube Custom SMTP**  
Location (User Panel): **Email → Roundcube Custom SMTP** (if enabled for the account)

---

## Overview

**Roundcube Global SMTP** configures one relay for every Roundcube user on the server. **Roundcube Custom SMTP** lets you override that per **domain** — so one domain can use its own SMTP relay through Roundcube webmail while every other domain continues to use the global relay (or local Postfix).

> **Important:** This setting applies **only when sending via Roundcube webmail** for that domain. To route mail from **Roundcube, SnappyMail, Outlook, and all email client apps** through a custom SMTP, use [Custom SMTP Relay](Custom-SMTP-Relay) instead.

> **Note:** You must **verify your domain** and set up **SPF/DKIM** for any custom SMTP service. See [SPF / DKIM](SPF-DKIM).

---

## What the Page Shows

The page lists every domain on the server with per-domain Roundcube SMTP fields:

| Column | Description |
|---|---|
| **Domain** | The domain whose Roundcube SMTP is being configured. Click to sort. |
| **SMTP Hostname** | The SMTP server host for this domain. Default: `localhost`. |
| **SMTP Username** | The SMTP username. |
| **SMTP Password** | The SMTP password or API key. |
| **SMTP Port** | The SMTP port. Default: `587`. |
| **SMTP Auth** | Read-only. Shows `yes` when authentication is used. |
| **Active** | A toggle to enable or disable the custom SMTP for that domain. |

Each field saves **immediately on change** — there is no Save button. When you leave a field, GoAdmio stores the value for that domain.

> **Tip:** The **Active** toggle enables or disables the custom SMTP for that domain. When **off**, the domain falls back to the global Roundcube SMTP relay.

---

## Free SMTP Providers

The info banner suggests:

| Provider | Free Allowance | Site |
|---|---|---|
| **Brevo** (formerly Sendinblue) | **300 emails/day** | [brevo.com](https://www.brevo.com) |
| **SendPulse** | **15,000 emails/month** | [sendpulse.com](https://www.sendpulse.com) |

> **Tip:** Both require domain verification and SPF/DKIM setup before sending. See [SPF / DKIM](SPF-DKIM).

---

## Prerequisites

Before configuring Roundcube Custom SMTP for a domain:

1. **Roundcube is installed** on the server.
2. **The domain exists** on the server and is active.
3. **The SMTP provider account** exists with credentials ready.
4. **The sending domain is verified** at the provider, and SPF/DKIM records are in place. See [SPF / DKIM](SPF-DKIM).
5. **Outbound port 587 (or 465) is open** in the server firewall.
6. **Roundcube Global SMTP is enabled** (optional) — the custom setting overrides it per domain.

---

## Configure Roundcube Custom SMTP for a Domain

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Email → Roundcube Custom SMTP**.
3. Locate the domain in the list (use **Search** if needed).
4. Fill in the fields:

| Field | Description | Example |
|---|---|---|
| **SMTP Hostname** | The provider's SMTP host. | `smtp-relay.brevo.com` |
| **SMTP Username** | The SMTP username. | `your-account@example.com` |
| **SMTP Password** | The SMTP password or API key. | `xsmtpsib-...` |
| **SMTP Port** | The SMTP port. | `587` |
| **Active** | Enable the custom SMTP for this domain. | ✅ |

5. Each field saves automatically when you leave it.
6. Send a test message **via Roundcube webmail** from an address on that domain to confirm delivery.

> **Note:** **SMTP Auth** is read-only (`yes`). Authentication is required for a custom Roundcube SMTP.

---

## Provider-Specific Examples

### Brevo

| Field | Value |
|---|---|
| **SMTP Hostname** | `smtp-relay.brevo.com` |
| **SMTP Username** | Your Brevo SMTP login (e.g., `xxxxxxx@smtp-brevo.com`) |
| **SMTP Password** | Your Brevo SMTP key (not your login password) |
| **SMTP Port** | `587` |

### SendGrid

| Field | Value |
|---|---|
| **SMTP Hostname** | `smtp.sendgrid.net` |
| **SMTP Username** | `apikey` (literally the word "apikey") |
| **SMTP Password** | Your SendGrid API key |
| **SMTP Port** | `587` |

### AhaSend

| Field | Value |
|---|---|
| **SMTP Hostname** | `smtp.ahasend.com` |
| **SMTP Username** | Your AhaSend SMTP username |
| **SMTP Password** | Your AhaSend SMTP password |
| **SMTP Port** | `587` |

### Amazon SES

| Field | Value |
|---|---|
| **SMTP Hostname** | `email-smtp.<region>.amazonaws.com` (e.g., `email-smtp.us-east-1.amazonaws.com`) |
| **SMTP Username** | SES SMTP username (generated in the SES console) |
| **SMTP Password** | SES SMTP password (generated with the username) |
| **SMTP Port** | `587` |

### Mailgun

| Field | Value |
|---|---|
| **SMTP Hostname** | `smtp.mailgun.org` |
| **SMTP Username** | Your full Mailgun SMTP login (e.g., `postmaster@mg.example.com`) |
| **SMTP Password** | Your Mailgun SMTP password |
| **SMTP Port** | `587` |

---

## Precedence: Which Relay Is Used?

When a user sends mail **via Roundcube webmail**, GoAdmio checks settings in this order:

| Priority | Setting | Affects |
|---|---|---|
| 1 (highest) | **Roundcube Custom SMTP** (this page, per domain) | That domain's Roundcube only |
| 2 | [Roundcube Global SMTP](Roundcube-Global-SMTP) | All Roundcube users on the server |
| 3 (lowest) | Local Postfix (default) | Roundcube sends via port 25 directly |

> **Tip:** If a custom SMTP is active for a domain, it **always wins** over the global setting. Disable the **Active** toggle to make the domain fall back to the global relay.

---

## What Changes

| Item | Changes? | Notes |
|---|---|---|
| **That domain's Roundcube sending** | ✅ Yes | Uses the custom relay |
| **Other domains' Roundcube sending** | ❌ No | Continue using the global relay or local Postfix |
| **SnappyMail sending** | ❌ No | Use [Custom SMTP Relay](Custom-SMTP-Relay) for all clients |
| **Outlook / Thunderbird / mobile apps** | ❌ No | Client-side SMTP settings |
| **Postfix server-wide relay** | ❌ No | See [Custom SMTP Relay](Custom-SMTP-Relay) |
| **Incoming mail** | ❌ No | Still delivered to local Postfix/Dovecot |
| **Email account passwords** | ❌ No | Unchanged |

> **Note:** Only the **sending** path for that domain's Roundcube users changes. Incoming mail and IMAP/POP3 access remain unchanged.

---

## How It Works

When a user of the domain logs in to Roundcube and sends a message:

1. Roundcube reads **that domain's** custom SMTP configuration (overriding the global).
2. Roundcube connects **directly** to the custom relay and authenticates.
3. The relay accepts the message and delivers it.
4. The message **bypasses local Postfix** for the outbound leg.

Other domains without an active custom SMTP continue to use the global Roundcube SMTP relay (or local Postfix if no global relay is set).

---

## Verify the Configuration

### Send a test from Roundcube

1. Log in to Roundcube as a user of the domain.
2. Compose an email to an external address.
3. Confirm the message arrives (not in spam).
4. Inspect the headers — the `Received:` chain should show the custom relay provider, not the global relay or local Postfix.

### Check the mail log

    tail -f /var/log/maillog

Look for the custom relay host in the log for messages sent from that domain's Roundcube.

> **Tip:** If the message still goes through the global relay or local Postfix, the custom SMTP was not saved correctly or the **Active** toggle is off. Re-check the field values and the toggle.

---

## Related

- [Roundcube Global SMTP](Roundcube-Global-SMTP) — server-wide Roundcube relay
- [Custom SMTP Relay](Custom-SMTP-Relay) — server-wide Postfix relay for all clients
- [Global SMTP Relay](Global-SMTP-Relay) — admin mail relay
- [Brevo API](Brevo-API) — per-domain Brevo integration
- [SPF / DKIM](SPF-DKIM) — mail authentication
- [DNS Manager](DNS-Manager) — DNS records for the domain
- [Restart Mail](Restart-Mail) — restart the mail service
- [Undelivered Emails](Undelivered-Emails) — inspect bounced mail
- [Outgoing Email Sending Limits](Outgoing-Email-Limits)
- [Command Reference](Command-Reference)

---

*Need to script relay changes? See the [Command Reference](Command-Reference) — `/go/checkmail` verifies mail connectivity.*