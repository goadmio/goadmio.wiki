# NGINX Status

This page shows the current state of the **NGINX** web server service on the server, as reported by `systemd`. Use it to confirm that NGINX is running, check how long it has been up, review resource usage, and see recent start/reload events.

Location: **Admin Panel → Server Management → NGINX Status**

---

## Overview

The **NGINX Status** page is a read-only view. It runs the equivalent of `systemctl status nginx` and displays the raw output in a monospace block. Nothing on this page changes the server — to start, stop, reload, or restart NGINX, use [Restart Services](Restart-Services) → **HTTP Server (NGINX)**.

The page is most useful when:

- A website returns **502 Bad Gateway** or **504 Gateway Timeout** — confirm NGINX itself is up.
- You changed an NGINX configuration file and want to verify a **reload** succeeded.
- You suspect the server rebooted unexpectedly and want the **uptime** and last start time.
- You need the **Main PID** or worker count for troubleshooting.

---

## What the Page Shows

The page is divided into three parts:

1. **Breadcrumb** — `Home » Server Management » NGINX Status`
2. **Title bar** — the page name with its icon and the Help link
3. **Status block** — the full `systemctl status nginx` output inside a `<pre>` element

### Status Block Fields

| Field | Meaning |
|---|---|
| **Loaded** | Whether the unit file was found. `enabled` means NGINX starts at boot; `preset: disabled` reflects the distro preset, not the current enable state. |
| **Drop-In** | Extra config snippets applied to the unit — e.g. `php-fpm.conf`, `php85-php-fpm.conf` tie PHP-FPM to NGINX. |
| **Active** | Current state — `active (running)` is healthy. Also shows **since when** and **for how long**, plus the timezone (e.g. `EET`). |
| **Invocation** | Unique ID for this particular service start — useful when matching against `journalctl`. |
| **Docs** | Upstream documentation URL from the unit file. |
| **Main PID** | PID of the NGINX **master** process. Worker PIDs are listed under `CGroup`. |
| **Tasks** | Number of threads/processes, shown against the system limit. |
| **Memory** | Current and peak memory used by the service. |
| **CPU** | Total CPU time consumed since the service started. |
| **CGroup** | Process tree — the master process plus each **worker process**. |
| **Log lines** | Recent journal entries: `Starting`, `Started`, `Reloading`, `Reloaded`. |

**Example status block:**

```text
● nginx.service - nginx - high performance web server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: disabled)
    Drop-In: /usr/lib/systemd/system/nginx.service.d
             └─php-fpm.conf, php85-php-fpm.conf
     Active: active (running) since Thu 2026-11-12 04:07:47 EET; 1 day 13h ago
 Invocation: 494100a81c0c4346b103dcc4edbfaac4
       Docs: http://nginx.org/en/docs/
   Main PID: 5656 (nginx)
      Tasks: 5 (limit: 48498)
     Memory: 144M (peak: 156.1M)
        CPU: 1min 44.682s
     CGroup: /system.slice/nginx.service
             ├─  5656 "nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx.conf"
             ├─458171 "nginx: worker process"
             ├─458172 "nginx: worker process"
             ├─458173 "nginx: worker process"
             └─458174 "nginx: worker process"
```

> **Note:** The `Active:` line includes a relative duration (e.g. `1 day 13h ago`) that is calculated at the moment the page loads. Reload the page to refresh it — the value is not live-updating.

---

## Reading the Output

| What you see | What it means | What to do |
|---|---|---|
| `Active: active (running)` | NGINX is up and serving. | Nothing. |
| `Active: inactive (dead)` | The service is stopped. | Start it via [Restart Services](Restart-Services) → **HTTP Server (NGINX)**. |
| `Active: failed` | The service crashed or failed to start. | Check the log lines for the error, fix the config, then restart. |
| `Active: activating (auto-restart)` | systemd is repeatedly restarting a crashing service. | Treat as a failure — inspect config and logs. |
| `Loaded: … ; disabled` | NGINX will **not** start automatically after a reboot. | Enable it if it should run on boot. |
| `Main PID` changes on each reload of the page | The service restarted between views. | Check the log lines for the cause. |
| Log shows `Reloading` / `Reloaded` | A configuration reload succeeded. | Confirm the reload was expected. |
| No `Reloaded` after a `Reloading` | Reload failed or is still in progress. | Check NGINX error logs before retrying. |
| Worker count is `0` or workers missing | Master is running but workers failed. | Restart the service and check logs. |

### Reload vs. Restart

- **Reload** re-reads configuration without dropping existing connections — the **master PID stays the same**.
- **Restart** stops and starts the service — the **master PID changes** and connections are briefly dropped.

The log lines on this page distinguish the two: `Reloading…` / `Reloaded…` for reloads, `Starting…` / `Started…` for starts.

---

## Common Scenarios

### Website returns 502 / 504

1. Open this page and confirm `Active: active (running)`.
2. If running, the fault is usually in **PHP-FPM**, not NGINX — check **PHP-FPM Service for Apache** under [Restart Services](Restart-Services).
3. If failed, check the log lines for the last error, then restart NGINX.

### Verifying a configuration change

1. Apply the change in [Apache Configuration](Apache-Configuration) or the relevant config editor.
2. Reload NGINX from [Restart Services](Restart-Services) → **HTTP Server (NGINX)**.
3. Return here and confirm a fresh `Reloaded` line appears.

### Checking uptime after a reboot

The `Active: … since …` line shows the last start time. Compare it with the server's current time (see [Server Time](Server-Time)) to confirm whether an unexpected reboot occurred.

---

## Related Pages

| Page | Why |
|---|---|
| [Service Status](Service-Status) | Overview of **all** services, not just NGINX. |
| [Restart Services](Restart-Services) | Start, stop, reload, or restart NGINX and other services. |
| [Apache Configuration](Apache-Configuration) | Edit NGINX/Apache configuration files. |
| [PHP Configuration](PHP-Configuration) | Related when errors originate in PHP-FPM rather than NGINX. |
| [Server Time](Server-Time) | Confirm the timezone and clock used in the `Active:` line. |
| [Process Monitor](Process-Monitor) | Inspect the master and worker processes in detail. |
| [Ports in Use](Ports-in-Use) | Confirm NGINX is listening on ports 80/443. |

---

## Notes

- This page is **read-only** — it has no buttons or forms.
- Output is a **snapshot** taken when the page loaded; reload to refresh.
- The status block scrolls horizontally if lines are long; use the browser's find function (`Ctrl+F` / `Cmd+F`) to locate a specific PID or timestamp.