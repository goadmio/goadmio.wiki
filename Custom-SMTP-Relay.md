# Custom SMTP Relay

This page explains the **Custom SMTP Relay** feature in GoAdmio. It lets each domain on the server send outgoing email through **its own custom SMTP configuration** — host, port, username, password — so you can use a third-party SMTP provider per domain (Brevo, SendGrid, AhaSend, Mailgun, Amazon SES, Postmark, or any SMTP-compatible service).

Location: **Admin Panel → Email → Custom SMTP Relay**  
Location (User Panel): **Email → Custom SMTP Relay**

---

## Overview

By default, GoAdmio sends outgoing mail directly through **Postfix** (port 25). Many hosting providers block port 25, which causes mail to fail or land in spam. A **Custom SMTP Relay** solves this by forwarding a domain's outgoing mail through a trusted third-party SMTP service.

This page configures the relay **per domain** — each domain can use a different SMTP provider, with its own credentials. This is ideal when:

- Different customers have different SMTP providers
- You want to route one domain through Brevo and another through SendGrid
- You need a domain-specific sender reputation

> **Note:** This is different from **Global SMTP Relay** — which sets a server-wide relay and toggles SMTP Auth. The banner on this page says: *"Use Global SMTP Relay to toggle SMTP Auth."* See [Global SMTP Relay](Global-SMTP-Relay).

> **Note:** This is also different from **Roundcube Global/Custom SMTP**, which configure the webmail client only. The Custom SMTP Relay applies to a domain's outgoing mail.

---

## Why Use a Custom SMTP Relay

| Problem | How a relay helps |
|---|---|
| **Port 25 blocked by hosting provider** | Relay sends over port 587 or 465, which is never blocked |
| **Email lands in spam** | Relays have established sender reputation and handle SPF/DKIM/DMARC correctly |
| **IP blacklisted** | Relay uses its own IPs, avoiding your server's reputation issues |
| **No reverse DNS (PTR)** | Relay handles PTR and authentication |
| **Per-domain providers** | Each domain can use a different provider |
| **Free tiers** | Many providers offer free allowances (Brevo 300/day, SendPulse 15k/month) |

> **Tip:** For shared hosting, routing each domain through a reputable SMTP relay is often the single biggest improvement to email deliverability.

---

## What the Page Shows

The page lists every domain on the server with per-domain SMTP fields:

| Column | Description |
|---|---|
| **Domain** | The domain whose relay is being configured. Click to sort. |
| **SMTP Hostname** | The provider's SMTP server (e.g., `smtp-relay.brevo.com`). |
| **SMTP Username** | The SMTP login (often the provider account email or an API-style username). |
| **SMTP Password** | The SMTP password or API key. |
| **SMTP Port** | The SMTP port (typically `587` for STARTTLS, `465` for SSL/TLS). |
| **SMTP Auth** | Read-only. Shows `yes` when authentication is used. Toggle SMTP Auth via [Global SMTP Relay](Global-SMTP-Relay). |
| **Status** | A colored dot indicating the last test result: **green** = success, otherwise failed/unknown. |
| **Active** | A toggle to enable or disable the relay for that domain. |

Each field saves **immediately on change** — there is no Save button. When you leave a field, GoAdmio stores the value for that domain.

> **Tip:** The **Active** toggle enables or disables the relay for that domain without clearing the stored credentials.

---

## Prerequisites

Before configuring a custom relay for a domain:

1. **Provider account** created and the sending domain **verified**.
2. **SMTP credentials** — host, port, username, password (or API key).
3. **SPF / DKIM records** added to the domain's DNS (from the provider). See [SPF / DKIM](SPF-DKIM) and [DNS Manager](DNS-Manager).
4. **Outbound port 587 (or 465) open** in the firewall. Port 25 does not need to be open when using a relay.
5. **SMTP Auth enabled** via [Global SMTP Relay](Global-SMTP-Relay).

> **Note:** The page's info banner reminds you: *"You must verify your domain and set up SPF/DKIM for any custom SMTP service."*

---

## Configure a Custom SMTP Relay for a Domain

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Email → Custom SMTP Relay**.
3. Locate the domain in the list (use **Search** if needed).
4. Fill in the fields:

| Field | Description | Example |
|---|---|---|
| **SMTP Hostname** | The provider's SMTP host. | `smtp-relay.brevo.com` |
| **SMTP Username** | The SMTP username. | `your-account@example.com` |
| **SMTP Password** | The SMTP password or API key. | `xsmtpsib-...` |
| **SMTP Port** | The SMTP port. | `587` |
| **Active** | Enable the relay for this domain. | ✅ |

5. Each field saves automatically when you leave it.
6. Send a test message from an address on that domain to confirm delivery.

> **Note:** **SMTP Auth** is read-only (`yes`). Use [Global SMTP Relay](Global-SMTP-Relay) to toggle SMTP authentication on or off server-wide.

---

## Free SMTP Providers

The info banner suggests:

| Provider | Free Allowance | Site |
|---|---|---|
| **Brevo** (formerly Sendinblue) | **300 emails/day** | [brevo.com](https://www.brevo.com) |
| **SendPulse** | **15,000 emails/month** | [sendpulse.com](https://www.sendpulse.com) |

> **Tip:** Both require domain verification and SPF/DKIM setup before sending. See [SPF / DKIM](SPF-DKIM).

---

## Provider-Specific Examples

### Brevo

| Field | Value |
|---|---|
| **SMTP Hostname** | `smtp-relay.brevo.com` |
| **SMTP Username** | Your Brevo SMTP login (e.g., `xxxxxxx@smtp-brevo.com`) |
| **SMTP Password** | Your Brevo SMTP key (not your login password) |
| **SMTP Port** | `587` |

> **Tip:** GoAdmio also has a dedicated Brevo API integration — see [Brevo API](Brevo-API).

### SendGrid

| Field | Value |
|---|---|
| **SMTP Hostname** | `smtp.sendgrid.net` |
| **SMTP Username** | `apikey` (literally the word "apikey") |
| **SMTP Password** | Your SendGrid API key |
| **SMTP Port** | `587` |

> **Note:** SendGrid uses the literal string `apikey` as the username.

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

> **Note:** SES requires domain verification and, for production sending, a sending limit increase.

### Mailgun

| Field | Value |
|---|---|
| **SMTP Hostname** | `smtp.mailgun.org` |
| **SMTP Username** | Your full Mailgun SMTP login (e.g., `postmaster@mg.example.com`) |
| **SMTP Password** | Your Mailgun SMTP password |
| **SMTP Port** | `587` |

---

## Status Indicator

The **Status** column shows a colored dot indicating the relay test result:

| Color | Meaning |
|---|---|
| 🟢 **Green** | **Success** — the relay accepted the test connection |
| ⚪ **Blank / other** | Not tested, or the last test failed |

> **Tip:** A green dot confirms the credentials and network path work. If the dot is not green, re-check the host, port, username, and password — and confirm port 587/465 is open.

---

## How the Relay Works

When a Custom SMTP Relay is active for a domain:

1. A user or application on that domain sends mail (PHP `mail()`, a mail client, or webmail).
2. Postfix hands the message to the domain's configured SMTP relay.
3. The relay authenticates with the provider and delivers the message.
4. Delivery reports and bounces are handled by the provider.

> **Note:** The relay affects **outgoing mail from that domain only**. Incoming mail for hosted domains is still delivered to GoAdmio's Dovecot. Other domains without an active relay continue using direct delivery (or the global relay, if configured).

---

## Verify the Relay Is Working

1. **Check the Status dot** — should be 🟢 green.
2. **Send a test message** from an address on that domain to an external recipient (e.g., Gmail).
3. **Inspect the headers** — the relay provider should appear as the sending server.
4. **Check SPF / DKIM / DMARC** — all three should show **PASS** in the received message's authentication results.

> **Tip:** Send a test to a service like `check-auth@verifier.port25.com` for a detailed authentication report.

### Check the mail log

    tail -f /var/log/maillog

Look for the relay host in the log (e.g., `relay=smtp-relay.brevo.com[...]:587`) and a successful handoff.

---

## Relay vs. Other SMTP Settings

| Setting | Scope | Where |
|---|---|---|
| **Custom SMTP Relay** | **Per domain** — each domain can use its own SMTP provider | This page |
| **Global SMTP Relay** | Server-wide relay and SMTP Auth toggle | [Global SMTP Relay](Global-SMTP-Relay) |
| **Roundcube Global SMTP** | Webmail (Roundcube) for all users | [Roundcube Global SMTP](Roundcube-Global-SMTP) |
| **Roundcube Custom SMTP** | Webmail (Roundcube) per user/domain | [Roundcube Custom SMTP](Roundcube-Custom-SMTP) |
| **Brevo API** | Per-domain send via Brevo API | [Brevo API](Brevo-API) |

> **Note:** Use **Custom SMTP Relay** when different domains need different providers. Use **Global SMTP Relay** when one provider should serve the whole server.

---

## Disable the Relay for a Domain

1. Open **Email → Custom SMTP Relay**.
2. Locate the domain.
3. Toggle **Active** off.

The domain returns to direct delivery through Postfix (or the global relay, if one is configured).

> **Warning:** Direct delivery on port 25 only works if your hosting provider allows outbound port 25. Many do not. If you disable the relay and mail stops delivering, re-enable it or check with your provider.

---

## Related

- [Global SMTP Relay](Global-SMTP-Relay) — server-wide relay and SMTP Auth toggle
- [Roundcube Global SMTP](Roundcube-Global-SMTP)
- [Roundcube Custom SMTP](Roundcube-Custom-SMTP)
- [Brevo API](Brevo-API)
- [SPF / DKIM](SPF-DKIM)
- [DNS Manager](DNS-Manager)
- [Restart Mail](Restart-Mail)
- [Undelivered Emails](Undelivered-Emails)
- [Outgoing Email Sending Limits](Outgoing-Email-Limits)
- [Command Reference](Command-Reference)

---

*Need to script relay changes? See the [Command Reference](Command-Reference) — `/go/checkmail` verifies mail connectivity.*