# MultiPHP Manager

This page explains the **MultiPHP Manager** screen in the GoAdmio Admin Panel. It lets you assign a PHP version to each domain on the server and enable or disable PHP-FPM per domain — without editing configuration files.

Location: **Admin Panel → Accounts & Plans → MultiPHP Manager**

---

## Overview

A server can have multiple PHP versions installed (see [PHP Manager](PHP-Manager)). **MultiPHP Manager** is where you decide **which** PHP version each domain uses, and whether PHP-FPM is enabled for that domain.

On this page you can:

- View every domain on the server
- See whether **PHP-FPM** is enabled (✔) or disabled per domain
- **Enable** or **Disable** PHP-FPM for a domain
- Switch a domain between installed PHP versions (e.g., **PHP 7.4** or **PHP 8.5**)
- **Search** for a domain

> **Note:** The PHP versions listed per domain are the ones installed on the server. To install additional versions, use [PHP Manager](PHP-Manager).

---

## What the Page Shows

The table lists each domain with its PHP settings:

| Column | Description |
|---|---|
| **Domain** | The domain name (links to the live site). |
| **FPM Status** | ✔ if PHP-FPM is enabled for the domain; blank if disabled. |
| **FPM toggle** | A checkbox to enable/disable PHP-FPM for the domain. |
| **PHP Version** | Radio buttons to select the PHP version (e.g., **PHP 7.4**, **PHP 8.5**) for the domain. |

**Example rows:**

| Domain | FPM Status | PHP Version |
|---|---|---|
| `bedorandsheroq.net` | ✔ | PHP 8.5 |
| `gateway.com.eg` | ✔ | PHP 7.4 |
| `download.goadmio.com` | ✔ | PHP 8.5 |
| `emamazoz.com` | ✔ | PHP 8.5 |

> **Tip:** The footer shows how many records are listed, e.g., *"Showing 16 of 16 records."*

---

## Search for a Domain

Use the **Search** box at the top of the page:

1. Type part of a domain name.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Change the PHP Version for a Domain

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Accounts & Plans → MultiPHP Manager**.
3. Locate the domain (use **Search** if needed).
4. In the **PHP Version** column, select the desired version — e.g., **PHP 7.4** or **PHP 8.5**.
5. The change is applied automatically.

> **Note:** Only versions installed via [PHP Manager](PHP-Manager) appear as radio options. If the version you need is missing, install it first.

---

## Enable or Disable PHP-FPM for a Domain

1. Locate the domain in the table.
2. In the **FPM** column, click the toggle checkbox:
   - **Checked** = PHP-FPM enabled.
   - **Unchecked** = PHP-FPM disabled.
3. The change is applied automatically.

> **Tip:** PHP-FPM is the recommended handler for most sites — it gives better performance and isolation than `mod_php`. Disable it only when a specific application requires a non-FPM handler. See [Enable/Disable FPM](Enable-Disable-FPM).

---

## How Changes Are Saved

This page applies changes **immediately via AJAX** — there is **no Save button**. Selecting a PHP version or toggling the FPM checkbox submits the change for that domain right away.

> **Note:** Because changes save as soon as you click, verify the selection before moving to the next domain.

---

## After Changing

- **Rebuild configuration:** If PHP-FPM was enabled or disabled, rebuild the web config — see [Rebuild Web Config](Rebuild-Config) (`/go/conf`).
- **Restart PHP-FPM:** Restart the affected PHP-FPM service — see [Restart PHP-FPM](Restart-PHP-FPM).
- **Verify:** Load the site and confirm it runs on the intended PHP version.

---

## Related

- [PHP Manager](PHP-Manager) — install, remove, and set the default PHP version
- [PHP Configuration](PHP-Configuration) — global PHP directives
- [Install PHP Modules](Install-PHP-Modules) — install PHP extensions
- [Enable/Disable FPM](Enable-Disable-FPM)
- [Restart PHP-FPM](Restart-PHP-FPM)
- [Rebuild Web Config](Rebuild-Config)
- [Command Reference](Command-Reference)

---

*Need to script PHP changes? See the [Command Reference](Command-Reference) — `/go/conf` rebuilds the web config.*