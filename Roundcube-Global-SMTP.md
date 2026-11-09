# Roundcube Global SMTP

This page configures the **Roundcube webmail client** to send outgoing email through a custom SMTP relay for **all Roundcube users** on the server. It does not affect SnappyMail, Outlook, Thunderbird, or other mail clients — and each domain can override this setting using [Roundcube Custom SMTP](Roundcube-Custom-SMTP).

Location: **Admin Panel → Email → Roundcube Global SMTP**

---

## Overview

Roundcube is one of the webmail clients bundled with GoAdmio. By default, it sends mail through the server's local Postfix (SMTP). This page lets you route **all Roundcube outgoing mail** through a third-party SMTP relay (Brevo, SendGrid, AhaSend, Mailgun, Amazon SES, etc.) to improve deliverability or bypass port 25 restrictions.

> **Note:** This setting applies to **all domains** on the server for mail sent via Roundcube. SnappyMail and other mail clients are not affected.

---

## Form Fields

| Field | Description | Default |
|---|---|---|
| **Enable Roundcube Global SMTP** | Checkbox to turn the global relay on or off. | Checked |
| **SMTP Hostname** | The relay server hostname (e.g., `smtp-relay.brevo.com`). | *(blank)* |
| **SMTP Port** | The SMTP port (587 for STARTTLS, 465 for SSL/TLS). | `587` |
| **SMTP Username** | The SMTP username for the relay. | *(blank)* |
| **SMTP Password** | The SMTP password or API key. | *(blank)* |

Changes are saved immediately when you leave a field — there is no Save button.

---

## How It Works

When enabled, Roundcube connects directly to the configured SMTP relay instead of handing mail to local Postfix. Incoming mail is still delivered to Postfix and read over IMAP — only the **sending** path changes.

> **Tip:** To override this global setting for a specific domain, use [Roundcube Custom SMTP](Roundcube-Custom-SMTP).

---

## Related

- [Roundcube Custom SMTP](Roundcube-Custom-SMTP) — per-domain override
- [Custom SMTP Relay](Custom-SMTP-Relay) — server-wide Postfix relay
- [Global SMTP Relay](Global-SMTP-Relay) — admin mail relay
- [SPF / DKIM](SPF-DKIM) — mail authentication
- [Command Reference](Command-Reference)