# Change WordPress Password

This page explains the **Change WordPress Password** feature in GoAdmio. It lets you reset a WordPress administrator password for a domain — without needing the WordPress admin login, database access, or SSH.

Location: **Admin Panel → Security → Change WordPress Password**  
Location (User Panel): **Security → Change WordPress Password** (if enabled for the account)

---

## Overview

If a customer (or you) loses the WordPress admin password, the usual recovery path is email-based — which requires working email and access to the admin's inbox. When that fails, the usual next step is direct database access (`wp_users` table) or a password-reset plugin.

GoAdmio's **Change WordPress Password** simplifies this: it detects the WordPress installation on a domain, finds the admin user in the database, and sets a new password — no phpMyAdmin, no SSH, no plugins.

> **Important:** This feature works **only if WordPress is installed** on the domain. If the domain does not have WordPress, the page will not find an installation, and the change will fail. For non-WordPress sites, use the panel's [MySQL Databases](MySQL-Databases) or the application's own password-reset flow.

---

## What the Page Shows

| Field / Column | Description |
|---|---|
| **Domain** | The domain whose WordPress installation is being managed |
| **WordPress Path** | The detected WordPress directory (e.g., `/home/user/www/domain`) |
| **Admin User** | The WordPress administrator username (usually `admin` or the customer's username) |
| **New Password** | The new password to set |
| **Generate Password** | Generates a strong password |
| **Change Password** | Applies the change |

> **Tip:** If the page shows **multiple admin users**, select the one you want to reset. WordPress allows several administrators — the page usually lists them.

---

## Prerequisites

Before using this feature:

1. **WordPress is installed** on the domain — see the site's `wp-config.php` and `wp-content/` directory.
2. **The WordPress database is reachable** — the database server is running, and the WordPress database is accessible.
3. **The `wp-config.php` file is intact** — it contains the database credentials GoAdmio needs.
4. **The domain is not suspended** — see [Suspend Account](Suspend-Account).
5. **You have admin access** to the GoAdmio panel (Admin or User Panel, depending on permissions).

> **Tip:** If WordPress is installed in a **subdirectory** (e.g., `/blog`), ensure the domain's document root or the detected path points to the correct location. See [Change Document Root](Change-Document-Root).

---

## How to Change the WordPress Password

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Security → Change WordPress Password**.
3. Select the **domain** with the WordPress installation.
4. The page detects the WordPress path and admin user(s).
5. Select the **admin user** to reset.
6. Enter a **new password** — or click **Generate Password**.
7. Click **Change Password**.

The password is updated in the WordPress database. The user can now log in at `https://example.com/wp-login.php` (or `/wp-admin/`) with the new password.

> **Tip:** If the page shows "WordPress not found," verify that:
> - The domain actually runs WordPress
> - The WordPress files are in the detected directory
> - The `wp-config.php` file is readable

### Via WP-CLI (if available)

If you have SSH access and WP-CLI is installed:

```bash
# Change the password for a user
wp user update admin --user_pass='NewStrongPassword' --path=/home/user/www/domain