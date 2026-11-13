# FTP Server (VSFTPD)

This page restarts the **VSFTPD** (Very Secure FTP Daemon) service that provides FTP access to hosting accounts. It is a single-step confirmation screen: once you confirm, the FTP service is stopped and started again, and **all active FTP sessions and file transfers are terminated immediately**.

Location: **Admin Panel → Restart Services → FTP Server (VSFTPD)**

> **Warning:** Restarting VSFTPD drops every FTP connection — uploads, downloads, and directory listings in progress will fail. Users must reconnect and retry their transfers. Schedule restarts during low-activity periods.

---

## Overview

VSFTPD is the FTP server that lets users upload and download files using an FTP client (FileZilla, WinSCP, Cyberduck, or the command line). It listens on port **21** for control connections and uses a configurable range of **passive ports** for data transfers.

Use this page when:

- FTP clients cannot **connect** or authentication fails across all accounts.
- File transfers **stall** or time out, or the server refuses new connections.
- You changed VSFTPD configuration (`vsftpd.conf`) and need it to take effect.
- You changed TLS/SSL settings for **FTPS** (FTP over TLS) and the old certificate is still being served.
- You changed **passive port range** settings or firewall rules and need the service to re-read them.
- You are recovering from a hung process or a resource exhaustion issue (too many connections, file descriptors, or disk full).

> **Prefer a reload when possible.** VSFTPD does not support a true graceful reload for all settings, but many configuration changes only require a restart to apply. If the service is healthy and only a few options changed, a restart is still the simplest reliable method.

---

## What the Page Shows

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Restart Services » FTP Server (VSFTPD)` — links back to the section index. |
| **Title** | **FTP Server (VSFTPD)** with the service icon. |
| **Confirmation text** | *"Are you sure you wish to restart this service?"* |
| **Yes button** | Immediately sends the restart request. There is no separate **Cancel** button. |

To abort, navigate away using the breadcrumb, the sidebar, or the browser back button — nothing is sent until you click **Yes**.

---

## How to Restart VSFTPD

1. Open **Admin Panel → Restart Services → FTP Server (VSFTPD)**.
2. Confirm you are on the right page — the breadcrumb should read `Home » Restart Services → FTP Server (VSFTPD)`.
3. Click **Yes**.
4. The request is sent immediately; the page does not show a second confirmation or a progress indicator.
5. Verify the result on [Service Status](Service-Status) — see *After the Restart* below.

> **Note:** Clicking **Yes** restarts the service right away. There is no undo and no rollback — if the configuration is broken, VSFTPD will fail to start and all FTP access will be unavailable until the configuration is fixed.

---

## Before You Restart

Restarting is safe only if the configuration is valid. A restart **re-reads `vsftpd.conf` from disk**, so a syntax error that was tolerated by a running instance will prevent the service from starting.

1. **Check what changed.** Review recent edits to `vsftpd.conf`, TLS certificate paths, passive port ranges, or user access rules.
2. **Validate the configuration first** — if you have shell access, run `vsftpd -t` from [Terminal](Terminal). It validates the configuration file and reports errors without starting the service. Alternatively, run `vsftpd /etc/vsftpd.conf` in the foreground to see startup errors immediately.
3. **Check for active transfers.** Use [FTP Logs](FTP-Logs) to see current connections. Restarting while a large upload is in progress will leave a partial file on the server.
4. **Check disk space.** A full disk prevents file uploads and can cause VSFTPD to fail on restart. Check usage in [Server Information](Server-Information).
5. **Warn users.** Anyone actively transferring files will see their connection drop. They must reconnect and restart the transfer.
6. **Note the current state** in [Service Status](Service-Status) — process ID and uptime — so you can confirm the restart actually happened.

---

## What Happens During a Restart

| Phase | Effect |
|---|---|
| **Stop** | The VSFTPD process exits. All control connections (port 21) are closed. Active data transfers are terminated. New connection attempts are refused. |
| **Start** | A new `vsftpd` process is spawned and reads `vsftpd.conf`. |
| **Listening** | The server begins accepting FTP connections again on port 21 and the configured passive port range. |

**Key point:** FTP is a stateful protocol. Unlike HTTP, there is no automatic retry — the client must reconnect and re-initiate the transfer. Partial files from interrupted transfers remain on disk and may need cleanup.

Compared with a **configuration reload**:

| | **Restart** (this page) | **Configuration reload** |
|---|---|---|
| **Process ID** | Changes | Stays the same |
| **Active FTP sessions** | Terminated | Preserved (if supported) |
| **In-progress transfers** | Aborted | Continue |
| **Picks up config errors** | Fails to start if invalid | Fails to reload; old config keeps running |
| **Use when** | Service is unhealthy, or a setting requires a full restart | Only limited settings support live reload in VSFTPD |

> **Note:** Because a failed restart leaves FTP **down**, every user who relies on FTP for file management will be unable to connect until the configuration is fixed and a restart succeeds.

---

## After the Restart

1. Open [Service Status](Service-Status) and confirm VSFTPD is **running** with a **new start time**.
2. Confirm the **process ID has changed** — use [Process Monitor](Process-Monitor) to inspect the `vsftpd` process.
3. **Test FTP connectivity** — connect with an FTP client using a valid account (see [FTP Accounts](FTP-Accounts)). Try both **active** and **passive** mode if your client supports both.
4. **Test file upload and download** — upload a small file and download it back to confirm data connections work.
5. **Check passive port range** — if you changed the passive port range, ensure the firewall allows the new range. Attempt a passive-mode transfer from outside the server.
6. **Check FTPS (if enabled)** — if the server uses TLS, confirm the certificate is presented correctly and the client does not show a certificate warning.
7. If FTP still fails:
   - **Cannot connect on port 21** → VSFTPD is not running; check the service log for startup errors.
   - **Login fails** → authentication backend (PAM, MySQL, or virtual users) is misconfigured; check the VSFTPD log and the auth configuration.
   - **Connects but directory listing hangs** → passive port range is blocked by the firewall or not configured correctly in `vsftpd.conf`.
   - **Transfers fail partway** → disk full, permission issue on the target directory, or a quota limit reached. See [Fix Permissions](Fix-Permissions) and [Directory Privacy](Directory-Privacy).
   - **TLS errors** → the certificate file is missing or unreadable; confirm the path in `vsftpd.conf` and the file permissions.
   - **Too many connections** → the `max_clients` or `max_per_ip` limit was reached; adjust in `vsftpd.conf` and restart.

---

## FTP vs. SFTP

This page restarts **FTP** (and optionally **FTPS**), which uses port 21 and a passive port range. It does **not** affect **SFTP** (SSH File Transfer Protocol), which runs over SSH on port 22 and is handled by the SSH server.

- If users connect via **SFTP**, use [SSH Server](SSH-Server) instead.
- If users connect via **FTP**, this page is the correct restart.
- If users connect via **FTPS** (FTP over TLS), this page is still correct — FTPS is FTP with TLS, served by VSFTPD.

> **Tip:** Many hosting panels recommend SFTP over FTP for security. Check whether your users can use SFTP before relying on VSFTPD.

---

## Related FTP Features

The restart affects the FTP server itself. The following pages affect **FTP access and behaviour** and may need to be re-checked after a restart:

| Page | Effect |
|---|---|
| [FTP Accounts](FTP-Accounts) | Create, modify, and delete FTP users — unaffected by a restart, but new accounts require the service to be running. |
| [Directory Privacy](Directory-Privacy) | Password-protect directories — re-read by VSFTPD on restart. |
| [FTP Logs](FTP-Logs) | Connection and transfer logs — continue across a restart; useful for verifying who connected after. |
| [Fix Permissions](Fix-Permissions) | Correct file ownership and permissions — needed if FTP uploads create files with wrong ownership. |
| [File Manager](File-Manager) | Web-based file management — an alternative to FTP that does not depend on VSFTPD. |
| [GitHub Downloader](GitHub-Downloader) | Deploy files from GitHub — independent of FTP. |

---

## Restarting Other Services

The FTP server is only one of the services on this page. The same confirmation flow applies to each:

| Service | Page |
|---|---|
| NGINX | [HTTP Server (NGINX)](HTTP-Server-NGINX) |
| Apache (if installed) | [HTTP Server (Apache)](HTTP-Server-Apache) |
| PHP-FPM for Apache | [PHP-FPM Service for Apache](PHP-FPM-Service-Apache) |
| MySQL / MariaDB | [MySQL Server](MySQL-Server) |
| Mail (Postfix/Dovecot) | [Mail Server (Postfix/Dovecot)](Mail-Server-Postfix-Dovecot) |
| SSH | [SSH Server](SSH-Server) |
| DNS (BIND) | [DNS Server](DNS-Server) |
| Whole server | [Reboot](Reboot) |

> **Tip:** Restart only the service that needs it. A [Reboot](Reboot) takes every service down and should be a last resort.

---

## Related Pages

| Page | Why |
|---|---|
| [Service Status](Service-Status) | Confirm VSFTPD is running and see its start time. |
| [Process Monitor](Process-Monitor) | Inspect the `vsftpd` process. |
| [Ports in Use](Ports-In-Use) | Confirm port 21 and the passive port range are listening after the restart. |
| [FTP Accounts](FTP-Accounts) | Test that a user can log in after the restart. |
| [FTP Logs](FTP-Logs) | Verify connections and transfers after the restart. |
| [Directory Privacy](Directory-Privacy) | Confirm protected directories still prompt for credentials. |
| [Fix Permissions](Fix-Permissions) | Resolve ownership issues if uploads fail after the restart. |
| [Server Information](Server-Information) | Check disk usage before restarting a full-disk server. |
| [Terminal](Terminal) | Run `vsftpd -t` to validate configuration; read logs. |
| [Command Reference](Command-Reference) | Script the restart instead of using the panel. |

---

## Notes

- This page performs a **full restart** of VSFTPD, not a graceful reload.
- **All active FTP sessions and file transfers are terminated** — users must reconnect and retry.
- **Partial files from interrupted transfers remain on disk** — check and clean them up if necessary.
- **SFTP is not affected** — it runs over SSH and is managed separately.
- The action is sent as soon as you click **Yes**; there is no progress bar. Verify the outcome in [Service Status](Service-Status).
- The button issues a request to the panel's `vsftpd.php` handler with the restart action.
- If VSFTPD fails to start, FTP stays **down** until the configuration is fixed and a restart succeeds. There is no automatic rollback.
- After a restart, check the passive port range in the firewall — a common cause of “connects but cannot list directory” is a blocked passive port range.
- VSFTPD logs to `/var/log/vsftpd.log` or the system log depending on configuration; use [Terminal](Terminal) to inspect it if clients report errors.