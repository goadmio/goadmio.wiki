# Espo CRM

This page explains the **Espo CRM** one-click installer in GoAdmio. It lets you install a complete EspoCRM platform on a domain in a single step — no manual file upload, no database setup, no configuration.

Location: **Admin Panel → Scripts → Espo CRM**  
Location (User Panel): **Scripts → Espo CRM** (if enabled for the account)

---

## Overview

EspoCRM is a free, open-source **Customer Relationship Management (CRM)** platform designed for managing leads, contacts, accounts, opportunities, and support cases [citation:6][citation:15]. It features a modern single-page application interface, drag-and-drop customization, email integration, and a built-in workflow engine — all without writing code [citation:15].

GoAdmio's one-click installer handles the entire setup:

- **Downloads** the latest EspoCRM release
- **Creates** the database and database user
- **Configures** EspoCRM's `data/config.php` with the correct credentials
- **Installs** EspoCRM in the chosen directory
- **Runs** the installation wizard (admin user, admin password)

The result is a fully working CRM system, ready for your business data.

> **Note:** The one-click installer is for **new installations**. For migrating an existing EspoCRM instance, use [Backup Wizard](Backup-Wizard) or restore from an EspoCRM backup.

---

## What the Page Shows

| Field | Description |
|---|---|
| **Domain** | The domain to install EspoCRM on (e.g., `example.com`) |
| **Directory** | The installation path (e.g., `/home/example.com/www`) |
| **Version** | The EspoCRM version to install (e.g., `Latest Version`) |
| **Database Name** | The database to use — prefixed with the account username |
| **Database Username** | The database user — prefixed with the account username |
| **Database Password** | The password for the database user — **you must enter a new password** |
| **Install** | Run the installation |

> **Important:** The **Database Password** field does not auto-generate. You **must enter a new password** for the new database. Choose a strong password and store it securely.

---

## Prerequisites

Before installing EspoCRM:

1. **A domain** is set up on the account — see [Create New Account](Create-New-Account) or [Addon Domains](Addon-Domains).
2. **DNS points to the server** — the domain resolves to the GoAdmio server. See [DNS Manager](DNS-Manager) and [Track DNS](Track-DNS).
3. **The document root exists** — usually `www/<domain>` — see [Change Document Root](Change-Document-Root).
4. **The domain is not suspended** — see [Suspend Account](Suspend-Account).
5. **The account has disk space and database limits** — see [Show Accounts Over Quota](Accounts-Over-Quota) and [Add/Modify Packages](Add-Modify-Packages).
6. **PHP and MySQL are running** — see [Service Status](Service-Status).
7. **PHP version is compatible** — EspoCRM requires PHP 8.3–8.5 [citation:1][citation:6]. See [MultiPHP Manager](MultiPHP-Manager).
8. **Required PHP extensions are installed** — see [Install PHP Modules](Install-PHP-Modules).

### Required PHP Extensions

EspoCRM requires the following PHP extensions [citation:1][citation:7]:

| Extension | Purpose |
|---|---|
| `pdo_mysql` or `pdo_pgsql` | Database access |
| `gd` (with FreeType support) | Image manipulation and avatars |
| `openssl` | Security |
| `zip` | Upgrades and extensions |
| `mbstring` | Multibyte strings |
| `iconv` | Character encoding |
| `curl` | Integrations |
| `xml` / `xmlwriter` | Excel export |
| `exif` | Image orientation |
| `bcmath` | Arbitrary precision math |

> **Tip:** EspoCRM benefits from adequate PHP memory. Recommended minimums [citation:1]:
> - `memory_limit = 256M`
> - `max_execution_time = 180`
> - `post_max_size = 50M`
> - `upload_max_filesize = 50M`

---

## How to Install EspoCRM

### Step 1 — Open the installer

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Scripts → Espo CRM**.

### Step 2 — Select the domain

1. Choose the **Domain** from the dropdown.
2. The **Directory** field auto-fills with the account's document root.
3. Adjust the directory if you want EspoCRM in a subdirectory (e.g., `/home/example.com/www/crm`).

### Step 3 — Choose the version

1. Select the **Version** — usually **Latest Version**.
2. If other versions are available, choose the one you need.

> **Tip:** Always use the latest version — it includes security fixes and performance improvements. CRM systems contain sensitive customer data.

### Step 4 — Configure the database

1. The **Database Name** and **Database Username** are pre-filled with the account's username prefix.
2. Add a **suffix** if you want a specific name (e.g., `crm`), or leave the default.
3. **Enter a new password** in the **Database Password** field.
   - Use a strong password — the installer does not generate one.
   - Store the password in a password manager.

> **Warning:** The database password is **not auto-generated**. If you leave it blank or use a weak password, the database is at risk. Use a strong password and save it immediately.

### Step 5 — Install

1. Click **Install**.
2. GoAdmio downloads EspoCRM, creates the database, configures the files, and installs the application.
3. The installation may take a minute or two.
4. When complete, GoAdmio shows the **EspoCRM installation wizard** or a link to it.

### Step 6 — Complete the EspoCRM setup

1. Open the installation wizard at `https://<domain>/` (or the URL shown).
2. Follow the wizard:
   - **License** — accept the AGPL-3.0 license
   - **Requirements** — verify all requirements are met
   - **Database** — verify the pre-filled credentials
   - **Admin User** — set the admin username, password, and email
   - **System Settings** — date format, timezone, currency, etc.
   - **SMTP** — optionally configure email (recommended)
3. Click **Install**.
4. **Set up cron** — EspoCRM requires a cron job for scheduled tasks. The wizard provides the command. See [Cron Jobs](Cron-Jobs).
5. Log in at `https://<domain>/` with the credentials you set.

> **Tip:** The EspoCRM admin username is **not** the same as the hosting account username. Choose a distinct, non-obvious admin username to reduce brute-force risk.

> **Warning:** EspoCRM **requires a cron job** for scheduled tasks, email processing, and workflow automation. Without it, the CRM will not function correctly. Set it up immediately after installation.

---

## What the Installer Creates

| Item | Created? | Notes |
|---|---|---|
| **EspoCRM files** | ✅ Yes | In the chosen directory |
| **Database** | ✅ Yes | With the account's username prefix |
| **Database user** | ✅ Yes | With the account's username prefix |
| **`data/config.php`** | ✅ Yes | With the database credentials |
| **EspoCRM admin user** | ⚠️ Via the wizard | You set it in step 6 |
| **Cron job** | ⚠️ **Manual** | You must set it up after installation |
| **SSL certificate** | ❌ No | Install separately — see [Install Free SSL Certificate](Install-Free-SSL) |
| **Caching** | ❌ No | EspoCRM has caching — configure in the admin |
| **Backups** | ❌ No | Set up via [Backup Wizard](Backup-Wizard) |

> **Note:** The installer creates a working CRM, but a production EspoCRM instance also needs:
> - **SSL** — **mandatory** for CRM (contains sensitive customer data) — see [Install Free SSL Certificate](Install-Free-SSL)
> - **Cron job** — **required** for scheduled tasks
> - **Backups** — see [Backup Wizard](Backup-Wizard)

---

## After Installing

| Task | Why |
|---|---|
| **Complete the EspoCRM wizard** | Set admin user, system settings, and SMTP |
| **Set up the cron job** | **Required** for scheduled tasks, email, and workflows |
| **Log in to the admin** | Confirm the CRM works |
| **Install an SSL certificate** | **Mandatory** for CRM — see [Install Free SSL Certificate](Install-Free-SSL) |
| **Redirect HTTP to HTTPS** | **Mandatory** for CRM — see [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS) |
| **Configure SMTP** | EspoCRM sends emails and notifications — see [Email Accounts](Email-Accounts) |
| **Set up backups** | CRM data is critical — see [Backup Wizard](Backup-Wizard) |
| **Update EspoCRM** | Security and performance |
| **Configure roles and permissions** | Control who can access what data |
| **Import contacts/leads** | Begin populating your CRM |

> **Warning:** **SSL is mandatory** for a CRM. EspoCRM stores sensitive customer data — names, emails, phone numbers, and business information. Without HTTPS, this data is transmitted in plaintext.

> **Warning:** The **cron job is required**. Without it, EspoCRM cannot process scheduled tasks, send email notifications, or run workflows.

---

## Setting Up the Cron Job

EspoCRM requires a cron job. The installation wizard provides the exact command. In GoAdmio:

1. Navigate to **Advanced → Cron Jobs** — see [Cron Jobs](Cron-Jobs).
2. Create a new cron job.
3. Use the command provided by the EspoCRM wizard (typically a `php` command pointing to `cron.php`).
4. Set it to run **every minute** (or as recommended by EspoCRM).

> **Tip:** EspoCRM's documentation recommends running cron every minute. The command typically looks like:
> ```
> * * * * * cd /home/user/www/domain; php cron.php
> ```

---

## Common Scenarios

### "The installation succeeded but the CRM does not load"

1. Check DNS — does the domain resolve to the server? See [Track DNS](Track-DNS).
2. Check the document root — is EspoCRM in the right directory? See [File Manager](File-Manager).
3. Check the web server — is it running? See [Service Status](Service-Status).
4. Check the SSL certificate — if HTTPS is enforced but no certificate, the site will not load.

### "The installation fails with a database error"

1. Check the database password — it must be filled in.
2. Check the database limit — the account may have reached its database quota. See [Add/Modify Packages](Add-Modify-Packages).
3. Check MySQL — is it running? See [Service Status](Service-Status).
4. Check disk space — the account may be over quota. See [Show Accounts Over Quota](Accounts-Over-Quota).

### "EspoCRM says 'requirements not met'"

EspoCRM checks for required PHP extensions and version. Common issues:

| Issue | Solution |
|---|---|
| **Missing PHP extension** (e.g., `gd`, `zip`, `bcmath`) | Install via [Install PHP Modules](Install-PHP-Modules) |
| **PHP version too old** | Set PHP 8.3+ via [MultiPHP Manager](MultiPHP-Manager) |
| **File permissions** | EspoCRM's `data`, `custom`, and `client/custom` directories must be writable — see [Fix Permissions](Fix-Permissions) |
| **`memory_limit` too low** | Set to 256M via [PHP Configuration](PHP-Configuration) |

> **Tip:** EspoCRM lists exactly which requirements are not met on the requirements page. Address each one — do not ignore them.

### "EspoCRM email is not working"

EspoCRM uses SMTP for email. Configure it during installation or in the admin:

1. Create a mailbox — see [Email Accounts](Email-Accounts).
2. In the EspoCRM admin, go to **Administration → Outbound Emails**.
3. Enter:
   - **SMTP Server:** `mail.example.com`
   - **Port:** `587` (STARTTLS) or `465` (SSL/TLS)
   - **Username:** the full email address
   - **Password:** the mailbox password
4. Save and test.

> **Tip:** Use SMTP, not `mail()`. See [SPF / DKIM](SPF-DKIM) for email authentication.

### "The customer's EspoCRM was compromised"

1. **Reset the EspoCRM admin password** via the admin or database.
2. **Review the EspoCRM users list** for unauthorized admins.
3. **Scan for malware** — see [ClamAV Antivirus](ClamAV-Antivirus).
4. **Update EspoCRM** — the most common compromise vector.
5. **Check `data/config.php`** for injected code.
6. **Review logs** — see [FTP Logs](FTP-Logs) and [Apache Status](Apache-Status).
7. **Consider restoring from a clean backup** — see [Restore Full Backup](Restore-Full-Backup).

---

## Security Recommendations

| Practice | Why |
|---|---|
| **Install SSL immediately** | **Mandatory** — CRM data is sensitive |
| **Set up the cron job** | **Required** — without it, the CRM does not function correctly |
| **Use a strong admin username** | `admin` is the most targeted username |
| **Use a strong admin password** | Admin accounts are brute-force targets |
| **Enable 2FA** | EspoCRM supports two-factor authentication [citation:17] |
| **Keep EspoCRM updated** | Outdated versions are the top compromise vector |
| **Keep extensions updated** | Same reason |
| **Remove unused extensions** | Every extension is a potential vulnerability |
| **Configure roles and permissions** | Limit access to sensitive data |
| **Back up regularly** | CRM data is critical — see [Backup Wizard](Backup-Wizard) |
| **Limit admin users** | Fewer admins means fewer targets |
| **Use file permissions** | See [Fix Permissions](Fix-Permissions) |
| **Monitor the CRM** | Check for unusual admin activity |

> **Warning:** A newly installed EspoCRM instance is **not** automatically secure. Default admin credentials, missing SSL, and an unconfigured cron job are common issues. Follow the recommendations above to harden the CRM.

---

## Related Commands

| Command | Purpose |
|---|---|
| `/go/conf` | Rebuild web server config |
| `/go/ssl domain.com` | Install SSL for the site |
| `/go/repair` | Repair the EspoCRM database if needed |

See [Command Reference](Command-Reference) for the full CLI list.

---

## Related Pages

- [Scripts](More-Scripts) — other one-click installers (WordPress, Joomla, Drupal, phpBB, myBB, MediaWiki, LiteCart, osCommerce, Zen Cart, OpenCart, Piwigo)
- [MySQL Databases](MySQL-Databases) — manage the EspoCRM database
- [Install Free SSL Certificate](Install-Free-SSL) — **mandatory** for CRM
- [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS) — **mandatory** for CRM
- [Email Accounts](Email-Accounts) — SMTP mailbox for notifications
- [SPF / DKIM](SPF-DKIM) — email authentication
- [Cron Jobs](Cron-Jobs) — **required** for EspoCRM scheduled tasks
- [File Manager](File-Manager) — inspect EspoCRM files
- [Backup Wizard](Backup-Wizard) — back up the CRM
- [ClamAV Antivirus](ClamAV-Antivirus) — scan for malware
- [MultiPHP Manager](MultiPHP-Manager) — PHP version for the site
- [Install PHP Modules](Install-PHP-Modules) — required EspoCRM extensions
- [PHP Configuration](PHP-Configuration) — memory and execution limits
- [Fix Permissions](Fix-Permissions) — repair file ownership
- [Change Document Root](Change-Document-Root) — if EspoCRM is in a subdirectory

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| **Installation fails with "database error"** | Wrong password, database limit reached, or MySQL down | Verify the password; check limits; check [Service Status](Service-Status) |
| **Site does not load after install** | DNS not pointing to the server, or wrong document root | Check [Track DNS](Track-DNS); verify the directory |
| **"Requirements not met"** | Missing PHP extension, old PHP version, or file permissions | Install extensions; set PHP 8.3+; fix permissions |
| **EspoCRM wizard does not appear** | Installation incomplete, or wrong URL | Check the install log; try `https://domain/` |
| **Cannot log in to the admin** | Wrong credentials, or the user was not created | Reset the password via the database; see [MySQL Databases](MySQL-Databases) |
| **Email not working** | SMTP not configured | Configure SMTP in the admin — see [Email Accounts](Email-Accounts) |
| **Scheduled tasks not running** | Cron job not set up | Set up the cron job — see [Cron Jobs](Cron-Jobs) |
| **Site shows a blank page** | PHP error suppressed | Enable `display_errors` temporarily in [PHP Configuration](PHP-Configuration); check the error log |
| **Extensions cannot be installed** | File permissions, or PHP limits | Check [Fix Permissions](Fix-Permissions) and [PHP Configuration](PHP-Configuration) |
| **CRM is slow** | No caching, or PHP version too old | Enable caching; use PHP 8.3+ — see [MultiPHP Manager](MultiPHP-Manager) |
| **EspoCRM is in the wrong directory** | Installation path was set incorrectly | Delete and reinstall in the correct directory |

---

## Best Practices

| Practice | Why |
|---|---|
| **Use the latest EspoCRM version** | Security and performance |
| **Install SSL immediately** | **Mandatory** for CRM |
| **Redirect HTTP to HTTPS** | **Mandatory** for CRM |
| **Set up the cron job** | **Required** for scheduled tasks |
| **Use a non-default admin username** | `admin` is the most targeted |
| **Use a strong admin password** | Brute-force protection |
| **Enable 2FA** | Adds a layer beyond the password |
| **Configure SMTP for email** | Reliable notifications and campaigns |
| **Set up regular backups** | CRM data is critical |
| **Keep everything updated** | Outdated extensions are the top compromise vector |
| **Remove unused extensions** | Every extension is a potential vulnerability |
| **Configure roles and permissions** | Limit access to sensitive data |
| **Store the database password securely** | You will need it for direct database access |
| **Monitor the CRM** | Check for unusual admin activity |

---

*Last updated: 2026-11-08*