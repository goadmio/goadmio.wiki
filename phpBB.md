# phpBB

This page explains the **phpBB** one-click installer in GoAdmio. It lets you install a complete phpBB forum on a domain in a single step — no manual file upload, no database setup, no configuration.

Location: **Admin Panel → Scripts → phpBB**  
Location (User Panel): **Scripts → phpBB** (if enabled for the account)

---

## Overview

phpBB is a free, open-source **bulletin board / forum** software. It is one of the most widely used forum platforms in the world, powering discussion boards, support communities, and interest groups.

GoAdmio's one-click installer handles the entire setup:

- **Downloads** the latest phpBB release
- **Creates** the database and database user
- **Configures** phpBB's `config.php` with the correct credentials
- **Installs** phpBB in the chosen directory
- **Runs** the installation wizard (board name, admin user, admin password)

The result is a fully working phpBB forum, ready for discussions.

> **Note:** The one-click installer is for **new installations**. For migrating an existing phpBB forum, use [Backup Wizard](Backup-Wizard) or restore from a phpBB backup.

---

## What the Page Shows

| Field | Description |
|---|---|
| **Domain** | The domain to install phpBB on (e.g., `example.com`) |
| **Directory** | The installation path (e.g., `/home/example.com/www`) |
| **Version** | The phpBB version to install (e.g., `Latest Version`) |
| **Database Name** | The database to use — prefixed with the account username |
| **Database Username** | The database user — prefixed with the account username |
| **Database Password** | The password for the database user — **you must enter a new password** |
| **Install** | Run the installation |

> **Important:** The **Database Password** field does not auto-generate. You **must enter a new password** for the new database. Choose a strong password and store it securely.

---

## Prerequisites

Before installing phpBB:

1. **A domain** is set up on the account — see [Create New Account](Create-New-Account) or [Addon Domains](Addon-Domains).
2. **DNS points to the server** — the domain resolves to the GoAdmio server. See [DNS Manager](DNS-Manager) and [Track DNS](Track-DNS).
3. **The document root exists** — usually `www/<domain>` — see [Change Document Root](Change-Document-Root).
4. **The domain is not suspended** — see [Suspend Account](Suspend-Account).
5. **The account has disk space and database limits** — see [Show Accounts Over Quota](Accounts-Over-Quota) and [Add/Modify Packages](Add-Modify-Packages).
6. **PHP and MySQL are running** — see [Service Status](Service-Status).
7. **PHP version is compatible** — phpBB 3.3 requires PHP 7.2+; newer versions require PHP 8.x. See [MultiPHP Manager](MultiPHP-Manager).

> **Tip:** phpBB is lightweight but benefits from adequate PHP memory. Ensure `memory_limit` is at least 128M — see [PHP Configuration](PHP-Configuration).

---

## How to Install phpBB

### Step 1 — Open the installer

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Scripts → phpBB**.

### Step 2 — Select the domain

1. Choose the **Domain** from the dropdown.
2. The **Directory** field auto-fills with the account's document root.
3. Adjust the directory if you want phpBB in a subdirectory (e.g., `/home/example.com/www/forum`).

### Step 3 — Choose the version

1. Select the **Version** — usually **Latest Version**.
2. If other versions are available, choose the one you need.

> **Tip:** Always use the latest version — it includes security fixes and performance improvements. Older versions are not recommended for new forums.

### Step 4 — Configure the database

1. The **Database Name** and **Database Username** are pre-filled with the account's username prefix.
2. Add a **suffix** if you want a specific name (e.g., `phpbb`), or leave the default.
3. **Enter a new password** in the **Database Password** field.
   - Use a strong password — the installer does not generate one.
   - Store the password in a password manager.

> **Warning:** The database password is **not auto-generated**. If you leave it blank or use a weak password, the database is at risk. Use a strong password and save it immediately.

### Step 5 — Install

1. Click **Install**.
2. GoAdmio downloads phpBB, creates the database, configures `config.php`, and installs the files.
3. The installation may take a minute or two.
4. When complete, GoAdmio shows the **phpBB installation wizard** or a link to it.

### Step 6 — Complete the phpBB setup

1. Open the installation wizard at `https://<domain>/install/` (or the URL shown).
2. Click **Install** to begin.
3. Fill in:
   - **Board name**
   - **Board description**
   - **Admin username**
   - **Admin password** (use a strong one)
   - **Admin email**
4. Verify the **database settings** (usually pre-filled by the installer).
5. Configure **SMTP** for email (recommended — see [Email Accounts](Email-Accounts)).
6. Click **Proceed to next step** until the installation completes.
7. **Delete or rename the `install` directory** — phpBB requires this for security.
8. Log in at `https://<domain>/ucp.php?mode=login` with the credentials you set.

> **Tip:** The phpBB admin username is **not** the same as the hosting account username. Choose a distinct, non-obvious admin username to reduce brute-force risk.

---

## What the Installer Creates

| Item | Created? | Notes |
|---|---|---|
| **phpBB files** | ✅ Yes | In the chosen directory |
| **Database** | ✅ Yes | With the account's username prefix |
| **Database user** | ✅ Yes | With the account's username prefix |
| **`config.php`** | ✅ Yes | With the database credentials |
| **phpBB admin user** | ⚠️ Via the wizard | You set it in step 6 |
| **Board name** | ⚠️ Via the wizard | You set it in step 6 |
| **SSL certificate** | ❌ No | Install separately — see [Install Free SSL Certificate](Install-Free-SSL) |
| **Caching** | ❌ No | phpBB has built-in caching — enable it in the ACP |
| **Security extension** | ❌ No | Recommended: Tapatalk, Stop Forum Spam |

> **Note:** The installer creates a working forum, but a production phpBB site also benefits from:
> - **SSL** — see [Install Free SSL Certificate](Install-Free-SSL)
> - **Caching** — phpBB's built-in cache
> - **Anti-spam extensions** — Stop Forum Spam, Akismet
> - **Backups** — see [Backup Wizard](Backup-Wizard)

---

## After Installing

| Task | Why |
|---|---|
| **Complete the phpBB wizard** | Set board name, admin user, and admin email |
| **Delete or rename the `install` directory** | Critical security step |
| **Log in to the ACP** | Confirm the forum works — `/adm/` |
| **Install an SSL certificate** | HTTPS is essential — see [Install Free SSL Certificate](Install-Free-SSL) |
| **Redirect HTTP to HTTPS** | See [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS) |
| **Configure SMTP** | Use a real mailbox for reliable email — see [Email Accounts](Email-Accounts) |
| **Enable phpBB caching** | ACP → General → Server settings |
| **Install anti-spam extensions** | phpBB forums are spam targets |
| **Set up backups** | phpBB forums need regular backups — see [Backup Wizard](Backup-Wizard) |
| **Update phpBB and extensions** | Security and performance |
| **Configure SEO URLs** | SEO-friendly URLs — ACP → General → Server settings |

> **Warning:** The `install` directory **must** be deleted or renamed after installation. Leaving it in place is a serious security risk — an attacker can reinstall phpBB and take over the forum.

---

## Common Scenarios

### "The installation succeeded but the site does not load"

1. Check DNS — does the domain resolve to the server? See [Track DNS](Track-DNS).
2. Check the document root — is phpBB in the right directory? See [File Manager](File-Manager).
3. Check the web server — is it running? See [Service Status](Service-Status).
4. Check the SSL certificate — if HTTPS is enforced but no certificate, the site will not load.

### "The installation fails with a database error"

1. Check the database password — it must be filled in.
2. Check the database limit — the account may have reached its database quota. See [Add/Modify Packages](Add-Modify-Packages).
3. Check MySQL — is it running? See [Service Status](Service-Status).
4. Check disk space — the account may be over quota. See [Show Accounts Over Quota](Accounts-Over-Quota).

### "phpBB email is not working"

phpBB uses PHP's `mail()` function by default, which is often unreliable. Configure SMTP instead:

1. Create a mailbox — see [Email Accounts](Email-Accounts).
2. In the phpBB ACP, go to **General → Client communication → Email settings**.
3. Enable **Use SMTP server for email**.
4. Enter:
   - **SMTP server:** `mail.example.com` (or the server hostname)
   - **Port:** `587` (STARTTLS) or `465` (SSL/TLS)
   - **Authentication:** Yes
   - **Username:** the full email address
   - **Password:** the mailbox password
5. Save and test.

> **Tip:** Using SMTP instead of `mail()` dramatically improves deliverability. See [SPF / DKIM](SPF-DKIM) for email authentication.

### "I want phpBB in a subdirectory (e.g., `/forum`)"

1. In the **Directory** field, append `/forum` to the document root.
2. Complete the installation.
3. The forum is now at `https://example.com/forum/`.

### "The customer's phpBB forum was compromised"

1. **Reset the phpBB admin password** via the ACP or database.
2. **Review the phpBB users list** for unauthorized admins.
3. **Scan for malware** — see [ClamAV Antivirus](ClamAV-Antivirus).
4. **Update phpBB and extensions** — the most common compromise vector.
5. **Check `config.php`** for injected code.
6. **Review logs** — see [FTP Logs](FTP-Logs) and [Apache Status](Apache-Status).
7. **Consider restoring from a clean backup** — see [Restore Full Backup](Restore-Full-Backup).

---

## Security Recommendations

| Practice | Why |
|---|---|
| **Delete or rename the `install` directory** | Critical — otherwise the forum can be reinstalled |
| **Use a strong admin username** | `admin` is the most targeted username |
| **Use a strong admin password** | Admin accounts are brute-force targets |
| **Enable phpBB's 2FA** | phpBB 3.3+ includes two-factor authentication |
| **Keep phpBB updated** | Outdated versions are the top compromise vector |
| **Keep extensions and styles updated** | Same reason |
| **Remove unused extensions and styles** | Every extension is a potential vulnerability |
| **Install anti-spam extensions** | Stop Forum Spam, Akismet |
| **Use CAPTCHA or Q&A on registration** | Reduces spam registrations |
| **Install SSL** | HTTPS protects login credentials |
| **Back up regularly** | Forums are frequent targets — see [Backup Wizard](Backup-Wizard) |
| **Limit admin users** | Fewer admins means fewer targets |
| **Use file permissions** | See [Fix Permissions](Fix-Permissions) |
| **Enable phpBB's cache** | Performance and reduced load |

> **Warning:** A newly installed phpBB forum is **not** automatically secure. The `install` directory, default admin credentials, and outdated extensions are common compromise vectors. Follow the recommendations above to harden the forum.

---

## Related Commands

| Command | Purpose |
|---|---|
| `/go/conf` | Rebuild web server config |
| `/go/ssl domain.com` | Install SSL for the site |
| `/go/repair` | Repair the phpBB database if needed |

See [Command Reference](Command-Reference) for the full CLI list.

---

## Related Pages

- [Scripts](More-Scripts) — other one-click installers (WordPress, Joomla, Drupal, etc.)
- [MySQL Databases](MySQL-Databases) — manage the phpBB database
- [Install Free SSL Certificate](Install-Free-SSL) — HTTPS for the site
- [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS) — force HTTPS
- [Email Accounts](Email-Accounts) — SMTP mailbox for forum email
- [SPF / DKIM](SPF-DKIM) — email authentication
- [File Manager](File-Manager) — inspect phpBB files
- [Backup Wizard](Backup-Wizard) — back up the forum
- [ClamAV Antivirus](ClamAV-Antivirus) — scan for malware
- [Cache Website](Cache-Website) — full-page caching for performance
- [MultiPHP Manager](MultiPHP-Manager) — PHP version for the site
- [PHP Disable Functions](PHP-Disable-Functions) — restrict dangerous functions
- [Fix Permissions](Fix-Permissions) — repair file ownership
- [Change Document Root](Change-Document-Root) — if phpBB is in a subdirectory

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| **Installation fails with "database error"** | Wrong password, database limit reached, or MySQL down | Verify the password; check limits; check [Service Status](Service-Status) |
| **Site does not load after install** | DNS not pointing to the server, or wrong document root | Check [Track DNS](Track-DNS); verify the directory |
| **"The install directory still exists"** | The installer did not remove it | Delete or rename it manually via [File Manager](File-Manager) |
| **phpBB wizard does not appear** | Installation incomplete, or wrong URL | Check the install log; try `https://domain/install/` |
| **Cannot log in to the ACP** | Wrong credentials, or the user was not created | Reset the password via the database; see [MySQL Databases](MySQL-Databases) |
| **Email not working** | phpBB uses `mail()` by default | Configure SMTP in the ACP — see [Email Accounts](Email-Accounts) |
| **Site shows a blank page** | PHP error suppressed | Enable `display_errors` temporarily in [PHP Configuration](PHP-Configuration); check the error log |
| **Extensions cannot be installed** | File permissions, or PHP limits | Check [Fix Permissions](Fix-Permissions) and [PHP Configuration](PHP-Configuration) |
| **Forum is slow** | No caching, or PHP version too old | Enable phpBB cache; use PHP 8.x — see [MultiPHP Manager](MultiPHP-Manager) |
| **Spam registrations** | No anti-spam protection | Install Stop Forum Spam; enable CAPTCHA or Q&A |
| **phpBB is in the wrong directory** | Installation path was set incorrectly | Delete and reinstall in the correct directory |

---

## Best Practices

| Practice | Why |
|---|---|
| **Use the latest phpBB version** | Security and performance |
| **Delete or rename the `install` directory** | Critical security step |
| **Install SSL immediately** | Protect login credentials |
| **Use a non-default admin username** | `admin` is the most targeted |
| **Use a strong admin password** | Brute-force protection |
| **Enable phpBB's 2FA** | Adds a layer beyond the password |
| **Configure SMTP for email** | Reliable delivery |
| **Install anti-spam extensions** | Forums are spam targets |
| **Enable phpBB caching** | Improve performance |
| **Set up regular backups** | Forums are frequent targets |
| **Keep everything updated** | Outdated extensions are the top compromise vector |
| **Remove unused extensions and styles** | Every extension is a potential vulnerability |
| **Configure SEO URLs early** | Changing them later breaks existing links |
| **Store the database password securely** | You will need it for direct database access |
| **Monitor the forum** | Use anti-spam extensions and external monitoring |

---

*Last updated: 2026-11-08*