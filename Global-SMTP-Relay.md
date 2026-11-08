# Global SMTP Relay

This page explains the **Global SMTP Relay** feature in GoAdmio. It routes **all outgoing email from every account on the server** through an external SMTP relay — such as Brevo, AhaSend, SendGrid, Mailgun, Amazon SES, or any SMTP-compatible provider.

Location: **Admin Panel → Email → Global SMTP Relay**

---

## Overview

By default, GoAdmio sends outgoing email directly through **Postfix** on port 25. Many hosting providers block port 25, and even when it is open, a fresh server IP has no sending reputation — so mail frequently fails or lands in spam.

The **Global SMTP Relay** solves this by making **Postfix forward every outgoing message** to a trusted third-party SMTP service. Once configured:

- **Every** email account on **every** domain sends through the relay
- PHP `mail()`, contact forms, order confirmations, and webmail all use the relay
- Incoming mail is **unchanged** — still delivered to local Dovecot

This is the **broadest** relay setting in GoAdmio. It affects the entire server at the Postfix level, not just webmail.

> **Important:** This is **not** the same as [Roundcube Global SMTP](Roundcube-Global-SMTP), which only changes the webmail client. Global SMTP Relay changes **Postfix itself**, so it affects every sending path on the server.

---

## Global vs. Custom vs. Roundcube Relay

GoAdmio has four SMTP relay settings. They differ in scope:

| Page | Scope | Affects | Precedence |
|---|---|---|---|
| **Global SMTP Relay** (this page) | Server-wide | All outgoing mail via Postfix | Base setting — applies unless overridden |
| [Custom SMTP Relay](Custom-SMTP-Relay) | Per-account | That account's outgoing mail | Overrides Global for that account |
| [Roundcube Global SMTP](Roundcube-Global-SMTP) | Server-wide | Roundcube webmail only | Overrides Global for webmail |
| [Roundcube Custom SMTP](Roundcube-Custom-SMTP) | Per-account | That account's Roundcube only | Highest priority |

> **Tip:** Use **Global SMTP Relay** when you want a single provider to handle **all** mail from the server. Use **Custom SMTP Relay** when individual customers need their own provider. Use **Roundcube Global/Custom SMTP** when you want to change **only webmail** sending without touching Postfix.

---

## When to Use Global SMTP Relay

| Scenario | Use this page? |
|---|---|
| Port 25 is blocked by the hosting provider | ✅ Yes — the relay sends on 587/465 |
| You want all mail to benefit from a trusted relay's reputation | ✅ Yes |
| You are a reseller and want one provider for every customer | ✅ Yes |
| A single customer needs their own relay | ❌ Use [Custom SMTP Relay](Custom-SMTP-Relay) for that account |
| You only want webmail to use a relay | ❌ Use [Roundcube Global SMTP](Roundcube-Global-SMTP) |
| You want to pull mail from Gmail into a local mailbox | ❌ Use [Forward Email API](Forward-Email-API) |
| You need per-domain providers | ❌ Use [Custom SMTP Relay](Custom-SMTP-Relay) or [Brevo API](Brevo-API) |

---

## Prerequisites

Before configuring a Global SMTP Relay:

1. **A relay provider account** — Brevo, AhaSend, SendGrid, Mailgun, Amazon SES, Postmark, SparkPost, Mailjet, or any SMTP-compatible service.
2. **SMTP credentials** — host, port, username, password (or API key).
3. **The sending domain is verified** at the provider. Some providers verify each domain individually.
4. **SPF, DKIM, and DMARC records** added to DNS. See [SPF / DKIM](SPF-DKIM).
5. **Outbound port 587 (or 465) is open** in the server firewall. Port 25 does **not** need to be open when using a relay.
6. **Root access** to the GoAdmio Admin Panel.

> **Tip:** Test the relay credentials in a mail client (Thunderbird, or `swaks` from the shell) before applying them server-wide. A test that works in a client confirms the credentials and network path.

---

## How to Configure a Global SMTP Relay

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Email → Global SMTP Relay**.
3. Fill in the relay details:

| Field | Description | Example |
|---|---|---|
| **Relay Host** | The SMTP server hostname | `smtp-relay.brevo.com` |
| **Port** | `587` (STARTTLS) or `465` (SSL/TLS) | `587` |
| **Encryption** | `STARTTLS`, `SSL/TLS`, or `None` | `STARTTLS` |
| **Username** | SMTP username | `your-account@example.com` |
| **Password** | SMTP password or API key | `xsmtpsib-...` |
| **From Address** | Envelope sender address | `noreply@example.com` |
| **From Name** | Display name for outgoing mail | `Example Hosting` |
| **Require Authentication** | Whether the relay requires AUTH | `Yes` |

4. Click **Save**.
5. Restart Postfix to apply the relay:

```bash
systemctl restart postfix