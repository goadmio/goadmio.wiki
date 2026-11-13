# PHP-FPM

This page restarts the **PHP-FPM** (FastCGI Process Manager) service that executes PHP for the web server. It is a single-step confirmation screen: once you confirm, the PHP-FPM master process is stopped and started again, and all in-flight PHP requests are dropped.

Location: **Admin Panel → Restart Services → PHP-FPM**

> **Note:** PHP-FPM serves PHP to **whichever web server is running** — NGINX, Apache, or both. Restarting it affects **every site that relies on PHP**, regardless of which web server sits in front.

---

## Overview

PHP-FPM is the process manager that runs PHP scripts on behalf of the web server. It maintains a pool of worker processes per PHP version, so a restart interrupts **dynamic PHP pages** — WordPress, Laravel, custom applications — while **static files** (images, CSS, JS, plain HTML) keep being served by the web server.

Use this page when:

- PHP pages return **502 Bad Gateway** or **503 Service Unavailable**.
- You changed `php.ini`, an FPM pool config, or a PHP extension and need the change to take effect.
- PHP scripts hang, time out, or exhaust the worker pool.
- You switched PHP versions in [MultiPHP Manager](MultiPHP-Manager) and the change has not applied.
- You are recovering from a hung or crashed FPM worker pool.

> **Prefer a reload when possible.** PHP-FPM supports a graceful reload that lets workers finish current requests. This page performs a **full restart**, so active PHP requests are terminated.

---

## What the Page Shows

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Restart Services » PHP-FPM` — links back to the section index. |
| **Title** | **PHP-FPM** with the service icon. |
| **Help link** | The `?` in the title opens `https://www.goadmio.com/docs/PHP-FPM`. |
| **Confirmation text** | *"Are you sure you wish to restart this service?"* |
| **Yes button** | Immediately sends the restart request. There is no separate **Cancel** button. |

To abort, navigate away using the breadcrumb, the sidebar, or the browser back button — nothing is sent until you click **Yes**.

---

## How to Restart PHP-FPM

1. Open **Admin Panel → Restart Services → PHP-FPM**.
2. Confirm you are on the right page — the breadcrumb should read `Home » Restart Services » PHP-FPM`.
3. Click **Yes**.
4. The request is sent immediately; the page does not show a second confirmation or a progress indicator.
5. Verify the result using [Service Status](Service-Status) or by loading a PHP page — see *After the Restart* below.

> **Note:** Clicking **Yes** restarts **all** FPM pools managed by the service. On servers running multiple PHP versions, every version is affected unless your setup isolates them into separate units.

---

## Before You Restart

Restarting is safe only if the configuration is valid. A restart **re-reads `php.ini` and every pool config from disk**, so a syntax error that was tolerated by a running instance will prevent the service from starting.

1. **Check what changed.** Review recent edits in [PHP Configuration](PHP-Configuration), [PHP Manager](PHP-Manager), [Install PHP Modules](Install-PHP-Modules), or [MultiPHP Manager](MultiPHP-Manager).
2. **Validate the configuration first** — if you have shell access, run `php-fpm -t` from [Terminal](Terminal). It reports syntax errors without touching the running service. Run it once per installed version (e.g. `php-fpm85 -t`).
3. **Check pool limits.** Confirm `pm.max_children` and related settings in the pool config are not so low that workers are exhausted immediately after restart.
4. **Warn users if the server is busy.** A restart terminates any PHP request mid-execution — uploads, form submissions, and long-running scripts will fail.
5. **Note the current state.** Record the running process IDs and uptime from [Service Status](Service-Status) or [Process Monitor](Process-Monitor) so you can confirm the restart actually happened.

---

## What Happens During a Restart

| Phase | Effect |
|---|---|
| **Stop** | The FPM master signals workers to exit. In-flight PHP requests are terminated; new ones fail until workers return. |
| **Start** | A new master process is spawned and reads `php.ini` plus the pool configuration. |
| **Pools initialise** | Each pool's `pm.start_servers` workers are forked. |
| **Service available** | PHP requests are accepted again. |

Compared with a **graceful reload**:

| | **Restart** (this page) | **Graceful reload** |
|---|---|---|
| **Master PID** | Changes | Stays the same |
| **In-flight PHP requests** | Terminated | Allowed to finish |
| **Downtime for PHP** | Brief but real (502/503) | None |
| **Picks up config errors** | Fails to start if invalid | Fails to reload; old config keeps running |
| **Use when** | Service is unhealthy or workers are stuck | You changed config and the service is healthy |

> **Note:** Because a failed restart leaves PHP-FPM **down**, every PHP site on the server returns 502/503 until the configuration is fixed and a restart succeeds.

---

## After the Restart

1. Open [Service Status](Service-Status) and confirm PHP-FPM is **running** with a **new start time**.
2. Confirm the **master process ID has changed** from the value you noted before the restart — use [Process Monitor](Process-Monitor) to inspect the process tree.
3. Load a **PHP page** on one of the hosted sites (not just the static homepage) to confirm scripts execute.
4. If a site uses a specific PHP version, test a site on **each** version managed by the service — a broken pool for one version will only show on sites pinned to it.
5. Check the web server logs for fresh `502` or `503` entries that persist after the restart.

If PHP pages still fail:

- **502 Bad Gateway from NGINX** → PHP-FPM is not listening, or the socket path in the pool config no longer matches the one NGINX expects.
- **503 Service Unavailable from Apache** → the proxy to PHP-FPM is failing; confirm the service is running and the pool name matches.
- **500 Internal Server Error on a single site** → the service is up; the fault is likely in that site's code or its `.htaccess`/pool settings.
- Check the configuration with `php-fpm -t` from [Terminal](Terminal), fix the error, then restart again.

---

## Multiple PHP Versions

GoAdmio supports several PHP versions side by side — see [MultiPHP Manager](MultiPHP-Manager). Depending on how the server is configured, each version may run as a **separate FPM service** (e.g. `php-fpm`, `php-fpm83`, `php-fpm85`).

- This page restarts the **default** PHP-FPM service.
- If sites are pinned to other versions via [MultiPHP Manager](MultiPHP-Manager), those versions keep running with their old configuration until their own service is restarted.
- After changing a setting in [PHP Configuration](PHP-Configuration), confirm which version the page targeted before assuming the change is live.

> **Tip:** The systemd drop-ins `php-fpm.conf` and `php85-php-fpm.conf` shown on [NGINX Status](NGINX-Status) indicate that both the base and PHP 8.5 pools are wired into the web server unit — a restart here affects both.

---

## Restarting Other Services

PHP-FPM is only one of the services on this page. The same confirmation flow applies to each:

| Service | Page |
|---|---|
| NGINX | [HTTP Server (NGINX)](HTTP-Server-NGINX) |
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
| [Service Status](Service-Status) | Confirm PHP-FPM is running and see its start time. |
| [PHP Configuration](PHP-Configuration) | Edit `php.ini` settings before restarting. |
| [PHP Manager](PHP-Manager) | Install or set the default PHP version. |
| [Install PHP Modules](Install-PHP-Modules) | Install extensions — requires a restart to load them. |
| [MultiPHP Manager](MultiPHP-Manager) | Pin a site to a specific PHP version. |
| [Enable/Disable FPM](Enable-Disable-FPM) | Toggle FPM on or off per account. |
| [Open Basedir Settings](Open-Basedir-Settings) | Restricts PHP file access; changes need a restart. |
| [Disable PHP Functions](Disable-PHP-Functions) | Restricts PHP functions per domain; changes take effect on the next PHP request — **no restart required** for this one. |
| [Process Monitor](Process-Monitor) | Inspect master and worker processes. |
| [NGINX Status](NGINX-Status) | Check the front-end proxy when PHP pages return 502. |
| [Terminal](Terminal) | Run `php-fpm -t` to validate configuration before restarting. |
| [Command Reference](Command-Reference) | Script the restart instead of using the panel. |

---

## Notes

- This page performs a **full restart**, not a graceful reload. There is no reload button here.
- The restart affects **all FPM pools** managed by the service — every site that relies on PHP-FPM, not just those on a specific web server.
- PHP requests fail with **502** or **503** for the duration of the restart; static files continue to be served.
- The action is sent as soon as you click **Yes**; there is no progress bar. Verify the outcome in [Service Status](Service-Status).
- The button issues a request to the panel's `php-fpm.php` handler with the `RestartFPM` action.
- If PHP-FPM fails to start, the service stays **down** until the configuration is fixed and a restart succeeds. There is no automatic rollback to the previous configuration.
- On servers with multiple PHP versions, a setting changed in [PHP Configuration](PHP-Configuration) may not take effect for sites pinned to a different version until that version's service is restarted.
- **`Disable PHP Functions` is different** — it takes effect on the **next PHP request**, not on a service restart. See [Disable PHP Functions](Disable-PHP-Functions) for that page's behaviour.

---

**Last updated:** 2026-11-13