# PHP Manager

This page explains the **PHP Manager** screen in the GoAdmio Admin Panel. It lets you view every PHP version available on the server, see which one is the **default**, install additional versions, remove installed ones, and set a new default.

Location: **Admin Panel → Server Management → PHP Manager**

---

## Overview

The **PHP Manager** controls which PHP versions are available on the server and which one is used by default. Each hosting account can then be assigned its own PHP version (see [MultiPHP Manager](MultiPHP-Manager)).

On this page you can:

- See every PHP version GoAdmio supports and whether it is **installed**
- **Install** a PHP version that is not yet installed
- **Remove** an installed PHP version
- **Make as Default** — set the server-wide default PHP version

> **Note:** The **default** PHP version is used for new accounts unless you pick a different version during creation. Existing accounts keep the version they were assigned — change them individually via [MultiPHP Manager](MultiPHP-Manager).

---

## What the Page Shows

The page lists PHP versions in a table with three columns:

| Column | Description |
|---|---|
| **PHP Version** | The PHP version (e.g., `PHP 7.4`, `PHP 8.0`, `PHP 8.5`). |
| **(Status / Default)** | Shows **Default** next to the version currently set as the server default; otherwise blank. |
| **(Action)** | The action available for that version: **Install**, **Remove**, or **Make as Default**. |

**Example rows:**

| PHP Version | Status | Action |
|---|---|---|
| PHP 7.4 | — | **Make as Default**, **Remove** |
| PHP 8.0 | — | **Install** |
| PHP 8.1 | — | **Install** |
| PHP 8.2 | — | **Install** |
| PHP 8.3 | — | **Install** |
| PHP 8.4 | — | **Install** |
| PHP 8.5 | **Default** | — |

In this example:

- **PHP 7.4** is installed and can be set as default or removed.
- **PHP 8.0 – 8.4** are available but **not installed**.
- **PHP 8.5** is installed and is the current **default**.

---

## Install a PHP Version

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Server Management → PHP Manager**.
3. Find the PHP version you want (e.g., `PHP 8.2`).
4. Click **Install**.
5. Wait for the installation to complete.

After installation, the version becomes available for accounts and appears with **Make as Default** and **Remove** actions.

> **Tip:** Install only the versions you need. Each installed PHP version runs its own PHP-FPM pool and consumes server memory. See [Service Status](Service-Status) — each version appears as `phpXX-php-fpm`.

---

## Make a PHP Version the Default

1. Navigate to **Server Management → PHP Manager**.
2. Find the installed version you want as the server default.
3. Click **Make as Default**.

The **Default** label moves to that version. New accounts will use it unless you choose otherwise.

> **Warning:** Changing the default does **not** change existing accounts. To switch an existing account, use [MultiPHP Manager](MultiPHP-Manager).

---

## Remove a PHP Version

1. Navigate to **Server Management → PHP Manager**.
2. Find the installed version you want to remove.
3. Click **Remove**.

> **Warning:** Removing a PHP version breaks any account or domain still assigned to it. Before removing, check which accounts use that version — see [MultiPHP Manager](MultiPHP-Manager) — and move them to another version first.

> **Note:** You cannot remove the current **default** version. Set a different version as default first.

---

## After Changing PHP Versions

- **Rebuild configuration:** After installing or removing a PHP version, rebuild the web config — see [Rebuild Web Config](Rebuild-Config) (`/go/conf`).
- **Restart PHP-FPM:** Restart the affected PHP-FPM service — see [Restart PHP-FPM](Restart-PHP-FPM).
- **Verify:** Use [MultiPHP Manager](MultiPHP-Manager) to confirm each account/domain points at the intended version.

---

## Related

- [MultiPHP Manager](MultiPHP-Manager) — assign PHP versions per account/domain
- [PHP Configuration](PHP-Configuration) — global PHP directives
- [Install PHP Modules](Install-PHP-Modules) — install PHP extensions
- [Enable/Disable FPM](Enable-Disable-FPM)
- [Restart PHP-FPM](Restart-PHP-FPM)
- [Rebuild Web Config](Rebuild-Config)
- [Command Reference](Command-Reference)

---

*Need to script PHP version management? See the [Command Reference](Command-Reference) — `/go/installphp` and `/go/defaultphp` cover installation and default selection.*