# HTTP Server (Apache)

This page lets you restart the Apache HTTP server (the **httpd** service) with a single click. Use it when you need Apache to reload its configuration or recover from a crash — for example, after changing a virtual host, installing a new SSL certificate, or editing `.htaccess` rules.

Location: **Admin Panel → Restart Services → HTTP Server (Apache)**

---

## Overview

Restarting Apache applies pending configuration changes and recovers the service if it has stopped or is misbehaving. GoAdmio shows a simple confirmation dialog before performing the restart — no parameters, no options.

The page presents a single prompt:

> *"Are you sure you wish to restart this service?"*

with a **Yes** button. Clicking **Yes** triggers an immediate restart of the `httpd` service.

> **Note:** Restarting Apache briefly interrupts web traffic (typically a few seconds). On a busy production server, prefer restarting during low-traffic hours.

---

## What the Page Shows

| Element | Description |
|---|---|
| **Prompt** | A confirmation message asking you to confirm the restart. |
| **Yes** | The submit button. Clicking it runs the restart action. |

That is the whole page — there are no fields, no options, and no additional settings.

---

## Restart Apache

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Restart Services → HTTP Server (Apache)**.
3. Confirm the prompt: *"Are you sure you wish to restart this service?"*
4. Click **Yes**.

GoAdmio restarts the `httpd` service. All websites on the server are briefly unavailable during the restart.

> **Tip:** If you only changed the web configuration and do not need a full restart, consider rebuilding the config instead — see [Rebuild Web Config](Rebuild-Config) (`/go/conf`). A rebuild is usually faster and does not drop existing connections.

---

## When to Restart Apache

| Situation | Restart Apache? |
|---|---|
| You installed or updated an SSL certificate | ✅ Yes — or rebuild the config |
| You changed a virtual host or Apache directive | ✅ Yes — or rebuild the config |
| Apache is unresponsive or crashed | ✅ Yes |
| A website returns 500/503 after a configuration change | ✅ Yes — restart, then rebuild if it persists |
| You changed `.htaccess` only | ❌ No — `.htaccess` is read on every request |
| You changed PHP settings | ❌ Use [Restart PHP-FPM](Restart-PHP-FPM) instead |
| You changed DNS records | ❌ Use [Restart DNS](Restart-DNS) instead |

> **Tip:** If a website breaks after the restart, check the Apache error log and the site's configuration — see [Apache Configuration](Apache-Configuration), [Apache Status](Apache-Status), and [Service Status](Service-Status).

---

## Related

- [Apache Configuration](Apache-Configuration) — tune Apache directives
- [Apache Status](Apache-Status) — real-time Apache status
- [Rebuild Web Config](Rebuild-Config) — rebuild the configuration without a full restart
- [Restart PHP-FPM](Restart-PHP-FPM) — restart the PHP-FPM service
- [Service Status](Service-Status) — confirm all services are running
- [Command Reference](Command-Reference)

---

*Need to script the restart? See the [Command Reference](Command-Reference) — `/go/apache` restarts the HTTP server.*