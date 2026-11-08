# Restart PHP-FPM

This page explains how to restart the **PHP-FPM** service in GoAdmio. PHP-FPM (FastCGI Process Manager) runs the PHP worker pools that serve PHP applications on the server. Restarting it is a common step after configuration changes, PHP version updates, or to recover from a stalled pool.

Location: **Admin Panel → Restart Services → PHP-FPM Service for Apache**

---

## Overview

PHP-FPM is a separate service from Apache. Apache forwards PHP requests to PHP-FPM, which executes them in its worker pool and returns the output. Each installed PHP version has its **own** FPM service:

| PHP version | FPM service name |
|---|---|
| PHP 8.1 | `php81-php-fpm` |
| PHP 8.2 | `php82-php-fpm` |
| PHP 8.3 | `php83-php-fpm` |
| PHP 8.4 | `php84-php-fpm` |

Restarting PHP-FPM:

- Reloads the PHP configuration (`php.ini` and per-pool settings)
- Clears any stuck worker processes
- Picks up changes to `open_basedir`, `disable_functions`, memory limits, etc.
- Applies new PHP extensions

> **Warning:** Restarting PHP-FPM briefly interrupts PHP execution. Websites may show **502 Bad Gateway** or **503 Service Unavailable** during the restart — typically a few seconds. Restart during low-traffic hours when possible.

---

## When to Restart PHP-FPM

Restart PHP-FPM after:

| Change | Why |
|---|---|
| **Editing `php.ini`** | Applies new PHP directives (memory_limit, upload_max_filesize, etc.) |
| **Installing a PHP extension** | Loads the new module |
| **Changing `disable_functions`** | Applies the new function list |
| **Changing `open_basedir`** | Applies the new path restrictions |
| **Switching PHP versions** | Reloads the correct FPM pool |
| **Enabling/disabling FPM for a domain** | Applies the per-domain handler |
| **A site shows 502 errors** | Recovers a stalled or crashed FPM pool |
| **High memory usage from PHP** | Clears stuck workers |
| **After a PHP update** | Applies the new version |

> **Tip:** For most configuration changes, **reload** is better than **restart** — it applies the config without dropping active connections. Use `systemctl reload php83-php-fpm` when the service supports it.

---

## How to Restart PHP-FPM via the Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Restart Services**.
3. Locate **PHP-FPM Service for Apache**.
4. Click **Restart**.
5. Confirm if prompted.
6. Wait a few seconds for the service to restart.

> **Note:** If multiple PHP versions are installed, the panel may restart **all** FPM services, or you may need to restart the specific version. Check the page's behavior in your GoAdmio version.

### Verify the restart

1. Open **Service Status** — confirm PHP-FPM is running. See [Service Status](Service-Status).
2. Visit a PHP page on a hosted site — confirm it loads.
3. If a site shows **502**, wait a few seconds and refresh — the FPM pool may still be starting.
4. Check the FPM error log:
   ```bash
   tail -n 50 /var/log/php-fpm/error.log
   # or
   journalctl -u php83-php-fpm -n 50