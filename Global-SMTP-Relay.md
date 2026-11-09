# Global SMTP Relay

This page routes outgoing email through one or more external SMTP servers (smart hosts) to improve deliverability. You can add **multiple relays** — if one fails, the next one is tried automatically. To return to local delivery, remove or deactivate all relays.

Location: **Admin Panel → Email → Global SMTP Relay**

---

## Overview

GoAdmio sends outgoing mail through Postfix on port 25 by default. When port 25 is blocked, or when you want a trusted provider's reputation, configure one or more SMTP relays here. Outgoing mail tries each **active** relay in **priority order** until one succeeds.

The info banner on this page explains:

> Route outgoing email through an external SMTP server (also known as a smart host) to improve deliverability. Get free SMTP from Brevo, SendPulse. You can add many SMTP relays; if one fails, the next one will run. To make the server send via local SMTP, remove or deactivate all SMTP relay services.

---

## Add a Relay

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Email → Global SMTP Relay**.
3. Fill in the form:

| Field | Description | Default |
|---|---|---|
| **SMTP Hostname** | The relay server hostname (e.g., `smtp-relay.brevo.com`). | `localhost` |
| **SMTP Port** | The SMTP port (e.g., `587` for STARTTLS, `465` for SSL/TLS). | `587` |
| **SMTP Username** | The SMTP username for the relay. | *(blank)* |
| **SMTP Password** | The SMTP password or API key. | *(blank)* |

4. Click **Save**.

The relay is added to the list below the form.

---

## Enable SMTP Authentication

The **Enable SMTP Authentication** checkbox toggles SMTP AUTH for the relays.

| State | Behavior |
|---|---|
| **Checked** | Relays authenticate with the configured username/password. |
| **Unchecked** | Relays connect without authentication (rare; most providers require AUTH). |

Click the checkbox to toggle it. The change is saved immediately.

> **Tip:** Leave **Enable SMTP Authentication** checked unless your provider explicitly accepts unauthenticated relay.

---

## Relay List

Below the form, the table shows all configured relays:

| Column | Description |
|---|---|
| **SMTP Hostname** | The relay server hostname. |
| **SMTP Port** | The SMTP port. |
| **SMTP Username** | The SMTP username. |
| **SMTP Password** | The SMTP password or API key. |
| **Active** | Toggle to enable or disable the relay. |
| **Priority** | Order in which relays are tried (lower runs first). |
| **Status** | Result of the last connection test (e.g., success). |
| **Actions** | Edit or delete the relay. |

> **Note:** Relays are tried in **priority order**. If the first active relay fails, the next active one is used — providing automatic failover.

---

## Free SMTP Providers

The info banner suggests:

| Provider | Free Allowance |
|---|---|
| **Brevo** | 300 emails/day |
| **SendPulse** | 15,000 emails/month |

> **Tip:** Both require domain verification and SPF/DKIM setup. See [SPF / DKIM](SPF-DKIM).

---

## Disable a Relay or All Relays

- **Disable one relay:** Toggle **Active** off for that relay.
- **Return to local SMTP:** Remove or deactivate **all** relays. Postfix then sends directly on port 25.

> **Warning:** Direct delivery on port 25 only works if your hosting provider allows outbound port 25. Many do not.

---

## Related

- [Custom SMTP Relay](Custom-SMTP-Relay) — per-account relay override
- [Roundcube Global SMTP](Roundcube-Global-SMTP) — webmail-only global relay
- [Roundcube Custom SMTP](Roundcube-Custom-SMTP) — webmail-only per-account relay
- [Brevo API](Brevo-API)
- [SPF / DKIM](SPF-DKIM)
- [DNS Manager](DNS-Manager)
- [Restart Mail](Restart-Mail)
- [Undelivered Emails](Undelivered-Emails)
- [Outgoing Email Sending Limits](Outgoing-Email-Limits)
- [Command Reference](Command-Reference)

---

*Need to script relay changes? See the [Command Reference](Command-Reference) — `/go/checkmail` verifies mail connectivity.*