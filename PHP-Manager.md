# PHP Manager

This page explains the **PHP Manager** screen in the GoAdmio Admin Panel. It lets you install, remove, and switch between PHP versions on the server, and set which version is the system default.

Location: **Admin Panel → Server Management → PHP Manager**

---

## Overview

The **PHP Manager** is where you control the PHP runtimes available on your GoAdmio server. GoAdmio supports multiple PHP versions side-by-side, so different hosting accounts can run different versions of PHP without conflict.

Related tools:

- **PHP Configuration** — global PHP directives (`memory_limit`, `upload_max_filesize`, etc.). See [PHP Configuration](PHP-Configuration).
- **MultiPHP Manager** — assign a specific PHP version per hosting account. See [MultiPHP Manager](MultiPHP-Manager).
- **Install PHP Modules** — add PHP extensions to an installed version. See [Install PHP Modules](Install-PHP-Modules).
- **Enable/Disable FPM** — switch the PHP handler between FPM and CGI. See [Enable/Disable FPM](Enable-Disable-FPM).

---

## What the Page Shows

| Column | Description |
|---|---|
| **Version** | PHP version number (e.g., `8.1`, `8.2`, `8.3`, `8.4`) |
| **Status** | Installed, Not installed, or Active (default) |
| **Handler** | PHP-FPM, CGI, or `mod_php` |
| **Default** | Whether this version is the server-wide default |
| **Actions** | Install, Remove, Set as Default, Restart |

> **Note:** Only the versions shown in the list are supported by your GoAdmio release. Newer PHP versions are added in GoAdmio updates — see [Upgrade to Latest Version](Upgrade).

---

## Install a PHP Version

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Server Management → PHP Manager**.
3. Locate the version you want (e.g., **PHP 8.3**).
4. Click **Install**.
5. Wait for the installation to complete. GoAdmio installs PHP, the FPM service, and a base set of extensions.

The version is now available for assignment to accounts via [MultiPHP Manager](MultiPHP-Manager).

### Via CLI

```bash
/go/installphp 8.3