# Mail Server (Postfix/Dovecot)

This page restarts the **mail server** — the combined **Postfix** (SMTP, outbound and inbound delivery) and **Dovecot** (IMAP/POP3, mailbox access) stack. It is a single-step confirmation screen: once you confirm, both services are stopped and started again, and **all active mail sessions are dropped**.

Location: **Admin Panel → Restart Services → Mail Server (Postfix/Dovecot)**

> **Warning:** This restart interrupts **every mailbox on the server**. Users checking mail, sending mail, or syncing via IMAP will see connection errors until the services are back up. Schedule it for a quiet period where possible.

---

## Overview

The mail stack is two services working together:

- **Postfix** handles **SMTP** — receiving mail from other servers, relaying outbound mail, and passing delivered messages to Dovecot via LMTP.
- **Dovecot** handles **IMAP/POP3** — the protocol mail clients use to read mail — and also provides **SASL authentication** and **LMTP delivery** for Postfix.

Restarting this page restarts **both** in the correct order, so a mismatch between their versions or sockets does not leave one waiting on the other.

Use this page when:

- Mail clients cannot **connect**, or authentication fails across all accounts.
- Mail is **not being delivered** — messages queue in Postfix instead of reaching mailboxes.
- You changed Postfix configuration (`main.cf`, `master.cf`) or Dovecot configuration and need it applied.
- You changed TLS certificates used for SMTP/IMAP and the old certificate is still being served.
- You are recovering from a hung process, a full mail queue disk, or an authentication backend failure.
- You changed **SpamAssassin**, **ClamAV**, or a milter and need Postfix to re-read its config.

> **Prefer a reload when possible.** Postfix supports `postfix reload` and Dovecot supports a graceful reload — both apply most configuration changes without dropping sessions. Use this page when a reload is not enough or a service is unhealthy.

---

## What the Page Shows

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Restart Services » Mail Server (Postfix/Dovecot)` — links back to the section index. |
| **Title** | **Mail Server (Postfix/Dovecot)** with the service icon. |
| **Confirmation text** | *"Are you sure you wish to restart this service?"* |
| **Yes button** | Immediately sends the restart request. There is no separate **Cancel** button. |

To abort, navigate away using the breadcrumb, the sidebar, or the browser back button — nothing is sent until you click **Yes**.

---

## How to Restart the Mail Server

1. Open **Admin Panel → Restart Services → Mail Server (Postfix/Dovecot)**.
2. Confirm you are on the right page — the breadcrumb should read `Home » Restart Services » Mail Server (Postfix/Dovecot)`.
3. Click **Yes**.
4. The request is sent immediately; the page does not show a second confirmation or a progress indicator.
5. Verify the result on [Service Status](Service-Status) — see *After the Restart* below.

> **Note:** Clicking **Yes** restarts both Postfix and Dovecot. If only one service needs attention, restarting the whole stack is still the safe default — the two must stay in sync on sockets and authentication.

---

## Before You Restart

Restarting is safe only if the configuration is valid. A restart **re-reads all Postfix and Dovecot configuration from disk**, so a syntax error that was tolerated by a running instance will prevent the service from starting.

1. **Check what changed.** Review recent edits to Postfix or Dovecot configuration, TLS certificates, or authentication backends.
2. **Validate the configuration first** — if you have shell access, run from [Terminal](Terminal):
   - `postfix check` — validates Postfix configuration.
   - `dovecot -n` — prints and validates the Dovecot configuration; a syntax error is reported and the command exits non-zero.
3. **Check the mail queue.** Run `mailq` from [Terminal](Terminal). A large queue before the restart can indicate a delivery problem the restart will not fix — investigate the cause first.
4. **Check disk space.** A full disk stops mail delivery and prevents the restart from completing. Check usage in [Server Information](Server-Information).
5. **Warn users.** Anyone with a mail client open, sending a message, or syncing IMAP will get a temporary error.
6. **Note the current state** in [Service Status](Service-Status) — process IDs and uptime — so you can confirm the restart actually happened.

---

## What Happens During a Restart

| Phase | Effect |
|---|---|
| **Stop (Dovecot)** | IMAP/POP3 sessions are terminated. In-flight mailbox operations (flag changes, appends) may complete or roll back depending on the operation. |
| **Stop (Postfix)** | The SMTP listener stops accepting connections. Inbound mail from other servers is **deferred**, not bounced — senders retry. |
| **Start (Postfix)** | `master` process is spawned, re-reads `main.cf` and `master.cf`, opens the SMTP port, and reconnects to Dovecot for SASL and LMTP. |
| **Start (Dovecot)** | Master process is spawned, re-reads configuration, opens the IMAP/POP3 ports, and starts LMTP delivery. |
| **Service available** | Mail clients can reconnect; Postfix delivers the deferred queue. |

**Key point:** Inbound mail is **not lost** during a restart. Postfix defers delivery while it is down, and the sending server retries according to its retry schedule. Outbound mail queued in Postfix is also preserved and delivered once the service returns.

Compared with a **graceful reload**:

| | **Restart** (this page) | **Graceful reload** |
|---|---|---|
| **Master PIDs** | Change | Stay the same |
| **Active mail sessions** | Dropped | Preserved |
| **Inbound mail** | Deferred, then delivered | Delivered continuously |
| **Downtime** | Seconds | None |
| **Picks up config errors** | Fails to start if invalid | Fails to reload; old config keeps running |
| **Use when** | Service is unhealthy, or a reload is insufficient | You changed config and the service is healthy |

> **Note:** Because a failed restart leaves the mail service **down**, every mailbox on the server stops receiving and reading mail until the configuration is fixed and a restart succeeds.

---

## After the Restart

1. Open [Service Status](Service-Status) and confirm **both** Postfix and Dovecot are **running** with **new start times**.
2. Confirm the process IDs have changed — use [Process Monitor](Process-Monitor) to inspect the Postfix `master` process and the Dovecot master.
3. **Test incoming mail** — send a message from an external address to a mailbox on the server and confirm it arrives.
4. **Test outgoing mail** — send a message from a mailbox on the server to an external address and confirm it is delivered.
5. **Test IMAP** — connect a mail client (Roundcube, Thunderbird, or a phone) and confirm it can fetch mail.
6. **Check the mail queue** — run `mailq` from [Terminal](Terminal). Deferred messages should begin draining within a minute or two.
7. If mail still fails:
   - **Cannot connect on 25/465/587** → Postfix is not listening; check its log for `fatal` errors on startup.
   - **Cannot connect on 143/993** → Dovecot is not listening; check its configuration for a syntax error.
   - **Authentication failures** → SASL between Postfix and Dovecot is broken; confirm both are up and the socket path in `main.cf` matches Dovecot.
   - **Mail delivered to queue but not to mailboxes** → LMTP delivery from Postfix to Dovecot is failing; check the Dovecot LMTP log.
   - **Certificate errors in mail clients** → a TLS certificate was changed or its path is wrong; see [Install Free SSL Certificate](Install-Free-SSL-Certificate).
   - **Deferred messages stuck** → the queue is not draining; check the Postfix log for the reason (DNS, relay, disk, or connection refused).

---

## Mail Queue Behaviour

Understanding what happens to queued mail is important before a restart:

| Queue state | During restart | After restart |
|---|---|---|
| **Outbound mail waiting to send** | Preserved in `/var/spool/postfix` | Delivered as soon as Postfix is up and the destination is reachable |
| **Inbound mail from other servers** | Senders get a temporary failure and retry | Delivered normally on retry |
| **Mail held by a policy** | Preserved | Stays held until released |
| **Corrupt or unparseable messages** | Preserved (Postfix does not discard) | Remain in queue until manually removed |

> **Tip:** The restart does not flush the queue by itself — delivery continues on Postfix's normal schedule. If you need to force a flush, use `postqueue -f` from [Terminal](Terminal).

---

## Related Mail Features

The restart affects the mail server itself. The following pages affect **mail delivery behaviour** and may need to be re-checked after a restart:

| Page | Effect |
|---|---|
| [Email Accounts](Email-Accounts) | Mailbox creation and management — unaffected by a restart. |
| [Default Address](Default-Address) | Catch-all routing — re-read by Postfix on restart. |
| [Forwarders](Forwarders) | Alias forwarding — re-read on restart. |
| [Autoresponders](Autoresponders) | Vacation replies — served by Dovecot; re-read on restart. |
| [Custom SMTP Relay](Custom-SMTP-Relay) | Outbound relay — re-read by Postfix on restart. |
| [Global SMTP Relay](Global-SMTP-Relay) | System-wide relay — re-read on restart. |
| [SPF / DKIM](SPF-DKIM) | Signing and DNS policy — DKIM signing is done by Postfix; the key is re-read on restart. |
| [Outgoing Email Sending Limits](Outgoing-Email-Sending-Limits) | Throttling — re-applied on restart. |
| [Spammers](Spammers) | Blocklist — re-applied on restart. |
| [IP Spam Filter](IP-Spam-Filter) | Reject rules — re-applied on restart. |
| [Email Content Filtering](Email-Content-Filtering) | Content scanning — re-applied on restart. |
| [Undelivered Emails](Undelivered-Emails) | Queue inspection — useful after a restart to confirm delivery resumed. |
| [Email Tracking](Email-Tracking) | Delivery logging — continues across a restart. |
| [ClamAV Antivirus](ClamAV-Antivirus) | Antivirus scanning — Postfix reconnects to ClamAV on restart. |

---

## Restarting Other Services

The mail server is only one of the services on this page. The same confirmation flow applies to each:

| Service | Page |
|---|---|
| NGINX | [HTTP Server (NGINX)](HTTP-Server-NGINX) |
| Apache (if installed) | [HTTP Server (Apache)](HTTP-Server-Apache) |
| PHP-FPM for Apache | [PHP-FPM Service for Apache](PHP-FPM-Service-Apache) |
| MySQL / MariaDB | [MySQL Server](MySQL-Server) |
| FTP (VSFTPD) | [FTP Server (VSFTPD)](FTP-Server-VSFTPD) |
| SSH | [SSH Server](SSH-Server) |
| DNS (BIND) | [DNS Server](DNS-Server) |
| Whole server | [Reboot](Reboot) |

> **Tip:** Restart only the service that needs it. A [Reboot](Reboot) takes every service down and should be a last resort.

---

## Related Pages

| Page | Why |
|---|---|
| [Service Status](Service-Status) | Confirm both Postfix and Dovecot are running. |
| [Process Monitor](Process-Monitor) | Inspect the `master` processes for Postfix and Dovecot. |
| [Ports in Use](Ports-In-Use) | Confirm the SMTP and IMAP/POP3 ports are listening after the restart. |
| [Undelivered Emails](Undelivered-Emails) | Check the mail queue after the restart. |
| [Email Accounts](Email-Accounts) | Test that a mailbox can receive and send after the restart. |
| [SPF / DKIM](SPF-DKIM) | Confirm DKIM signing still works after the restart. |
| [ClamAV Antivirus](ClamAV-Antivirus) | Confirm the milter reconnects after the restart. |
| [Server Information](Server-Information) | Check disk usage before restarting a full-disk server. |
| [Terminal](Terminal) | Run `postfix check` and `dovecot -n` to validate configuration; read logs. |
| [Command Reference](Command-Reference) | Script the restart instead of using the panel. |

---

## Notes

- This page performs a **full restart** of both Postfix and Dovecot, not a graceful reload.
- **Inbound mail is deferred, not lost** — external senders retry automatically while the service is down.
- **Outbound mail already in the queue is preserved** and delivered once Postfix is back up.
- **All active IMAP/POP3 and SMTP sessions are dropped** — mail clients reconnect automatically.
- The action is sent as soon as you click **Yes**; there is no progress bar. Verify the outcome in [Service Status](Service-Status).
- The button issues a request to the panel's `mailserver.php` handler with the restart action.
- If either service fails to start, mail stays **down** until the configuration is fixed and a restart succeeds. There is no automatic rollback.
- After a restart, expect a short burst of activity as the deferred queue drains — this is normal and not a sign of failure.
- Check `/var/log/mail.log` (or the appropriate log for your distribution) from [Terminal](Terminal) if any service fails to start or the queue does not drain.