# HTTP Server (Apache)

This page restarts the **Apache** web server service (also known as **httpd**). It is a single-step confirmation screen: once you confirm, the service is stopped and started again, and all current HTTP/HTTPS connections are dropped.

Location: **Admin Panel → Restart Services → HTTP Server (Apache)**

> **Note:** This page only appears when the Apache stack is installed. On NGINX-only servers, use [HTTP Server (NGINX)](HTTP-Server-NGINX) instead.

---

## Overview

Apache serves the websites on servers configured with the Apache stack — either standalone or behind NGINX as a reverse proxy. Restarting it briefly takes those sites offline — typically for **a fraction of a second to a few seconds**, depending on how long the workers take to shut down and how busy the server is.

Use this page when:

- Apache is **unresponsive** or serving stale content.
- You applied a configuration change that requires a **full restart** rather than a graceful restart.
- A worker process is stuck or the server is hitting its connection limit.
- You are recovering from a failed configuration reload.

> **Prefer a graceful restart when possible.** A graceful restart applies configuration changes without dropping active connections. Use this page only when a graceful restart is not enough or the service is unhealthy.

---

## What the Page Shows

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Restart Services » HTTP Server (Apache)` — links back to the section index. |
| **Title** | **HTTP Server (Apache)** with the service icon. |
| **Confirmation text** | *"Are you sure you wish to restart this service?"* |
| **Yes button** | Immediately sends the restart request. There is no separate **Cancel** button. |

To abort, navigate away using the breadcrumb, the sidebar, or the browser back button — nothing is sent until you click **Yes**.

---

## How to Restart Apache

1. Open **Admin Panel → Restart Services → HTTP Server (Apache)**.
2. Confirm you are on the right page — the breadcrumb should read `Home » Restart Services » HTTP Server (Apache)`.
3. Click **Yes**.
4. The request is sent immediately; the page does not show a second confirmation or a progress indicator.
5. Verify the result on [Apache Status](Apache-Status) — see *After the Restart* below.

> **Note:** Clicking **Yes** performs the restart right away. There is no undo and no rollback — if the configuration is broken, Apache will fail to come back up.

---

## Before You Restart

Restarting is safe only if the configuration is valid. A restart **re-reads the configuration from disk**, so a syntax error that was tolerated by a running instance will prevent the service from starting.

1. **Check what changed.** Review recent edits in [Apache Configuration](Apache-Configuration) or any config file you modified.
2. **Validate the configuration first** — if you have shell access, run `apachectl configtest` (or `httpd -t`) from [Terminal](Terminal). It reports syntax errors without touching the running service.
3. **Warn users if the server is busy.** A restart drops in-flight uploads, downloads, and form submissions.
4. **Note the current state** on [Apache Status](Apache-Status) — the main process ID and uptime — so you can confirm the restart actually happened.

---

## What Happens During a Restart

| Phase | Effect |
|---|---|
| **Stop** | The parent process signals children to finish and exit. New connections are refused. |
| **Start** | A new parent process is spawned and reads the configuration files. |
| **Workers spawn** | Child processes are forked to handle requests. |
| **Service available** | Apache begins accepting connections again. |

Compared with a **graceful restart**:

| | **Restart** (this page) | **Graceful restart** |
|---|---|---|
| **Parent process ID** | Changes | Stays the same |
| **Existing connections** | Dropped | Preserved |
| **Downtime** | Brief but real | None |
| **Picks up config errors** | Fails to start if invalid | Fails to reload; old config keeps running |
| **Use when** | Service is unhealthy, or a graceful restart is insufficient | You changed configuration and the service is healthy |

> **Note:** Because a failed restart leaves the service **down**, always validate the configuration before restarting a production server.

---

## After the Restart

1. Open [Apache Status](Apache-Status).
2. Confirm the service is **running** and shows a **new start time** within the last minute.
3. Confirm the **main process ID has changed** from the value you noted before the restart.
4. Check the log output for a fresh start sequence with no errors in between.
5. Load a website hosted on the server to confirm it responds.

If the status shows the service as **failed** or stuck **restarting**:

- The configuration is almost certainly invalid.
- Fix the error (use [Terminal](Terminal) → `apachectl configtest` if available), then return here and restart again.
- Review [Service Status](Service-Status) for the broader picture across all services.
- If Apache sits behind NGINX and you see **502 Bad Gateway**, check whether Apache failed to start while NGINX stayed up.

---

## Apache Behind NGINX

On servers running NGINX as a reverse proxy in front of Apache, a restart affects only the backend:

- **NGINX stays up** and continues accepting connections.
- Requests to Apache-backed sites return **502 Bad Gateway** until Apache is listening again.
- Static files served directly by NGINX keep working.

If you need to restart both, restart **Apache first**, confirm it is running, then restart **NGINX** only if required.

---

## Restarting Other Services

Apache is only one of the services on this page. The same confirmation flow applies to each:

| Service | Page |
|---|---|
| NGINX | [HTTP Server (NGINX)](HTTP-Server-NGINX) |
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
| [Apache Status](Apache-Status) | Confirm the restart succeeded and the service is running. |
| [NGINX Status](NGINX-Status) | Check the front-end proxy when Apache runs behind NGINX. |
| [Service Status](Service-Status) | Overview of all services on the server. |
| [Apache Configuration](Apache-Configuration) | Edit the web server configuration before restarting. |
| [PHP-FPM Service for Apache](PHP-FPM-Service-Apache) | Related service — a 502 error is often PHP-FPM, not Apache. |
| [Ports in Use](Ports-In-Use) | Confirm Apache is listening on its configured port after the restart. |
| [Process Monitor](Process-Monitor) | Inspect the parent and child processes. |
| [Terminal](Terminal) | Run `apachectl configtest` to validate configuration before restarting. |
| [Command Reference](Command-Reference) | Script the restart instead of using the panel. |

---

## Notes

- This page performs a **full restart**, not a graceful restart. There is no graceful-restart button here.
- This page is only available when the Apache stack is installed. On NGINX-only servers, use [HTTP Server (NGINX)](HTTP-Server-NGINX).
- The action is sent as soon as you click **Yes**; there is no progress bar. Verify the outcome on [Apache Status](Apache-Status).
- The button issues a request to the panel's `httpd.php` handler with the restart action — the same handler used by the NGINX restart page, selecting the running web server.
- If Apache fails to start, the service stays **down** until the configuration is fixed and a restart succeeds. There is no automatic rollback to the previous configuration.