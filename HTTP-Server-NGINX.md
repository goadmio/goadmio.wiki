# HTTP Server (NGINX)

This page restarts the **NGINX** web server service. It is a single-step confirmation screen: once you confirm, the service is stopped and started again, and all current HTTP/HTTPS connections are dropped.

Location: **Admin Panel → Restart Services → HTTP Server (NGINX)**

---

## Overview

NGINX serves every website on the server. Restarting it briefly takes all sites offline — typically for **a fraction of a second to a few seconds**, depending on how long the workers take to shut down and how busy the server is.

Use this page when:

- NGINX is **unresponsive** or serving stale content.
- You applied a configuration change that requires a **full restart** rather than a reload.
- A worker process is stuck and the master will not clean it up.
- You are recovering from a failed reload.

> **Prefer reload when possible.** A reload applies configuration changes without dropping connections. Use this page only when a reload is not enough or the service is unhealthy.

---

## What the Page Shows

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Restart Services » HTTP Server (NGINX)` — links back to the section index. |
| **Title** | **HTTP Server (NGINX)** with the service icon. |
| **Confirmation text** | *"Are you sure you wish to restart this service?"* |
| **Yes button** | Immediately sends the restart request. There is no separate **Cancel** button. |

To abort, navigate away using the breadcrumb, the sidebar, or the browser back button — nothing is sent until you click **Yes**.

---

## How to Restart NGINX

1. Open **Admin Panel → Restart Services → HTTP Server (NGINX)**.
2. Confirm you are on the right page — the breadcrumb should read `Home » Restart Services » HTTP Server (NGINX)`.
3. Click **Yes**.
4. The request is sent immediately; the page does not show a second confirmation or a progress indicator.
5. Verify the result on [NGINX Status](NGINX-Status) — see *After the Restart* below.

> **Note:** Clicking **Yes** performs the restart right away. There is no undo and no rollback — if the configuration is broken, NGINX will fail to come back up.

---

## Before You Restart

Restarting is safe only if the configuration is valid. A restart **re-reads the configuration from disk**, so a syntax error that was tolerated by a running instance will prevent the service from starting.

1. **Check what changed.** Review recent edits in [Apache Configuration](Apache-Configuration) or any config file you modified.
2. **Validate the configuration first** — if you have shell access, run `nginx -t` from [Terminal](Terminal). It reports syntax errors without touching the running service.
3. **Warn users if the server is busy.** A restart drops in-flight uploads, downloads, and form submissions.
4. **Note the current state** on [NGINX Status](NGINX-Status) — the `Main PID` and uptime — so you can confirm the restart actually happened.

---

## What Happens During a Restart

| Phase | Effect |
|---|---|
| **Stop** | The master process signals workers to finish and exit. New connections are refused. |
| **Start** | A new master process is spawned and reads the configuration files. |
| **Workers spawn** | New worker processes are forked to handle requests. |
| **Service available** | NGINX begins accepting connections again. |

Compared with a **reload**:

| | **Restart** (this page) | **Reload** (config-only) |
|---|---|---|
| **Master PID** | Changes | Stays the same |
| **Existing connections** | Dropped | Preserved |
| **Downtime** | Brief but real | None |
| **Picks up config errors** | Fails to start if invalid | Fails to reload; old config keeps running |
| **Use when** | Service is unhealthy, or a reload is insufficient | You changed configuration and the service is healthy |

> **Note:** Because a failed restart leaves the service **down**, always validate the configuration before restarting a production server.

---

## After the Restart

1. Open [NGINX Status](NGINX-Status).
2. Confirm `Active: active (running)` and a **new start time** — the `Active:` line should show *"since"* a timestamp within the last minute.
3. Confirm the **`Main PID` has changed** from the value you noted before the restart.
4. Check the log lines for a fresh `Starting` / `Started` pair with no errors in between.
5. Load a website hosted on the server to confirm it responds.

If the status shows `Active: failed` or `activating (auto-restart)`:

- The configuration is almost certainly invalid.
- Fix the error (use [Terminal](Terminal) → `nginx -t` if available), then return here and restart again.
- Review [Service Status](Service-Status) for the broader picture across all services.

---

## Restarting Other Services

NGINX is only one of the services on this page. The same confirmation flow applies to each:

| Service | Page |
|---|---|
| Apache (if installed) | [HTTP Server (Apache)](HTTP-Server-Apache) |
| PHP-FPM for Apache | [PHP-FPM Service for Apache](PHP-FPM-Service-Apache) |
| MySQL / MariaDB | [MySQL Server](MySQL-Server) |
| Mail (Postfix/Dovecot) | [Mail Server (Postfix/Dovecot)](Mail-Server-Postfix-Dovecot) |
| FTP (VSFTPD) | [FTP Server (VSFTPD)](FTP-Server-VSFTPD) |
| SSH | [SSH Server](SSH-Server) |
| DNS (BIND) | [DNS Server](DNS-Server) |
| Whole server | [Reboot](Reboot) |

> **Tip:** Restart only the service that needs it. A [Reboot](Reboot) takes every service down and should be a last resort.

---

## Related Pages

| Page | Why |
|---|---|
| [NGINX Status](NGINX-Status) | Confirm the restart succeeded and the service is running. |
| [Service Status](Service-Status) | Overview of all services on the server. |
| [Apache Configuration](Apache-Configuration) | Edit the web server configuration before restarting. |
| [Apache Status](Apache-Status) | Equivalent status view if the Apache stack is installed. |
| [PHP-FPM Service for Apache](PHP-FPM-Service-Apache) | Related service — a 502 error is often PHP-FPM, not NGINX. |
| [Ports in Use](Ports-In-Use) | Confirm NGINX is listening on ports 80 and 443 after the restart. |
| [Process Monitor](Process-Monitor) | Inspect the master and worker processes. |
| [Terminal](Terminal) | Run `nginx -t` to validate configuration before restarting. |
| [Command Reference](Command-Reference) | Script the restart instead of using the panel. |

---

## Notes

- This page performs a **restart**, not a reload. There is no reload button here.
- The action is sent as soon as you click **Yes**; there is no progress bar. Verify the outcome on [NGINX Status](NGINX-Status).
- The button issues a request to the panel's `httpd.php` handler with the restart action — the same handler used by the Apache restart page, selecting the running web server.
- If NGINX fails to start, the service stays **down** until the configuration is fixed and a restart succeeds. There is no automatic rollback to the previous configuration.