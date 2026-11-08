# Roundcube Global SMTP

This page explains the **Roundcube Global SMTP** feature in GoAdmio. It configures the **Roundcube webmail client** to send outgoing email through a custom SMTP relay — for **every Roundcube user on the server** — without affecting SnappyMail, Outlook, Thunderbird, or any other mail client.

Location: **Admin Panel → Email → Roundcube Global SMTP**

---

## Overview

**Roundcube** is one of the webmail clients bundled with GoAdmio. By default, Roundcube sends mail through the server's local Postfix (SMTP). If port 25 is blocked, or if you want better deliverability, you can route Roundcube's outgoing mail through a **custom SMTP relay** (Brevo, SendGrid, AhaSend, Mailgun, Amazon SES, etc.).

The **Roundcube Global SMTP** page sets one relay for **all Roundcube users** on the server. Every account that logs in to Roundcube will send through the configured relay — regardless of which domain the account belongs to.

> **Important:** This setting affects **Roundcube only**. It does **not** change:
> - **SnappyMail** (separate webmail client — use [SnappyMail SMTP](#) or its equivalent page)
> - **Outlook, Thunderbird, Apple Mail, mobile apps** (these use the SMTP settings the user configures in their client)
> - **Postfix's server-wide relay** (use [Custom SMTP Relay](Custom-SMTP-Relay) for that)
> - **PHP `mail()`** or application-sent mail (those go through Postfix directly)

---

## Roundcube Global SMTP vs. Other Relay Pages

GoAdmio has several SMTP relay settings. They affect different things:

| Page | Affects | Scope |
|---|---|---|
| **Custom SMTP Relay** | Postfix — all outgoing mail from every domain | Server-wide |
| **Roundcube Global SMTP** (this page) | Roundcube webmail only | All Roundcube users |
| **Roundcube Custom SMTP** | Roundcube — per-user or per-domain override | Specific accounts |
| **Global SMTP Relay** | The server administrator's own mail | Admin only |
| **Brevo API** | Per-domain Brevo integration | Per domain |

> **Tip:** Use **Roundcube Global SMTP** when you want all webmail users to benefit from a relay, without changing the relay for other mail clients or application mail.

---

## When to Use Roundcube Global SMTP

| Scenario | Use this page? |
|---|---|
| Port 25 is blocked and Roundcube users cannot send mail | ✅ Yes |
| You want better deliverability for webmail users | ✅ Yes |
| You want to route **all** outgoing mail through a relay | ❌ Use [Custom SMTP Relay](Custom-SMTP-Relay) instead |
| Only one customer's mail should use a relay | ❌ Use Roundcube Custom SMTP for that account |
| You want to route SnappyMail through a relay | ❌ Use SnappyMail's own relay setting |
| External mail clients (Outlook, Thunderbird) need a relay | ❌ Configure SMTP in each client (they connect directly to the server) |

---

## Prerequisites

Before configuring Roundcube Global SMTP:

1. **Roundcube is installed** on the server. See [Webmail](Webmail).
2. **A relay provider account** exists (Brevo, SendGrid, AhaSend, etc.).
3. **SMTP credentials** — host, port, username, password (or API key).
4. **The sending domain is verified** at the provider, and SPF/DKIM records are in place. See [SPF / DKIM](SPF-DKIM).
5. **Outbound port 587 (or 465) is open** in the server firewall.
6. **Root access** to the GoAdmio Admin Panel.

> **Tip:** Test the relay credentials in a mail client first to confirm they work before applying them server-wide.

---

## How to Configure Roundcube Global SMTP

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Email → Roundcube Global SMTP**.
3. Fill in the relay details:

| Field | Description | Example |
|---|---|---|
| **SMTP Host** | The relay server hostname | `smtp-relay.brevo.com` |
| **SMTP Port** | Port 587 (STARTTLS) or 465 (SSL/TLS) | `587` |
| **Encryption** | `STARTTLS`, `SSL/TLS`, or `None` | `STARTTLS` |
| **SMTP Username** | Provider SMTP username | `your-account@example.com` |
| **SMTP Password** | Provider SMTP password or API key | `xsmtpsib-...` |
| **From Address** | Envelope sender address (optional) | `webmail@example.com` |
| **From Name** | Display name for outgoing mail | `Example Hosting` |
| **Authentication Required** | Usually `Yes` | `Yes` |

4. Click **Save**.
5. Optionally click **Test** to send a test message through the relay.

The configuration is written to Roundcube's `config.inc.php` (`smtp_server`, `smtp_port`, `smtp_user`, `smtp_pass`, `smtp_conn_options`). All Roundcube users now send through the relay.

---

## Provider-Specific Examples

### Brevo

| Field | Value |
|---|---|
| **SMTP Host** | `smtp-relay.brevo.com` |
| **SMTP Port** | `587` |
| **Encryption** | `STARTTLS` |
| **SMTP Username** | Your Brevo account email |
| **SMTP Password** | Your Brevo SMTP key |

> **Tip:** GoAdmio also has a dedicated Brevo API integration. See [Brevo API](Brevo-API) if you prefer per-domain control.

### SendGrid

| Field | Value |
|---|---|
| **SMTP Host** | `smtp.sendgrid.net` |
| **SMTP Port** | `587` |
| **Encryption** | `STARTTLS` |
| **SMTP Username** | `apikey` (literal string) |
| **SMTP Password** | Your SendGrid API key |

### AhaSend

| Field | Value |
|---|---|
| **SMTP Host** | `smtp.ahasend.com` |
| **SMTP Port** | `587` |
| **Encryption** | `STARTTLS` |
| **SMTP Username** | Your AhaSend SMTP username |
| **SMTP Password** | Your AhaSend SMTP password |

### Mailgun

| Field | Value |
|---|---|
| **SMTP Host** | `smtp.mailgun.org` |
| **SMTP Port** | `587` |
| **Encryption** | `STARTTLS` |
| **SMTP Username** | Your full Mailgun SMTP login (e.g., `postmaster@mg.example.com`) |
| **SMTP Password** | Your Mailgun SMTP password |

### Amazon SES

| Field | Value |
|---|---|
| **SMTP Host** | `email-smtp.<region>.amazonaws.com` |
| **SMTP Port** | `587` |
| **Encryption** | `STARTTLS` |
| **SMTP Username** | SES SMTP username (generated in SES console) |
| **SMTP Password** | SES SMTP password (generated with the username) |

---

## How It Works

When Roundcube Global SMTP is configured:

1. A user logs in to Roundcube at `https://webmail.example.com` (or `https://example.com:2025`).
2. They compose a message and click **Send**.
3. Instead of handing the message to local Postfix, Roundcube connects **directly** to the configured SMTP relay (authenticating with the relay credentials).
4. The relay accepts the message and delivers it to the recipient.

> **Note:** Because Roundcube connects directly to the relay, the message **bypasses Postfix** for the outbound leg. Incoming mail is still delivered to local Postfix and read by Roundcube over IMAP — only the **sending** path changes.

---

## Verify the Configuration

### Test from Roundcube

1. Log in to Roundcube as any user.
2. Compose an email to an external address.
3. Check that the message arrives (not in spam).
4. Check the message headers — the `Received:` chain should show the relay provider, not your server's Postfix.

### Check the Roundcube configuration

```bash
grep -E "smtp_(server|port|user)" /var/www/html/webmail/config/config.inc.php