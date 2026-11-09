# Copy Files and Folders

This page lets you copy all website files and folders from one hosting account to another on the same server. It is a quick way to duplicate a site's content — for example, to create a staging copy or to move a site between accounts.

Location: **Admin Panel → Backup → Copy Files and Folders**

---

## Overview

**Copy Files and Folders** duplicates the entire web directory (`www`) of one domain into the web directory of another domain. The source account is not modified; a full copy of its files is placed in the destination account.

Use this feature when you need to:

- Create a staging copy of a live site for testing
- Move a site from one hosting account to another
- Duplicate a site's files before making major changes
- Recover files from a backup account into the live account

> **Note:** This tool copies **files only**. It does **not** copy databases, email accounts, DNS records, or SSL certificates. For a full account migration, use [Backup Wizard](Backup-Wizard) or the `/go/copy` command.

---

## What the Page Shows

The page contains a simple form with two dropdowns and a **Copy** button:

| Field | Description |
|---|---|
| **Copy From** | The source domain whose files will be copied. |
| **Copy To** | The destination domain that will receive the files. |
| **Copy** | The button that starts the copy operation. |

The info banner at the top reminds you: *"Copy Files from One User Account to Another."*

---

## How to Copy Files and Folders

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Backup → Copy Files and Folders**.
3. In the **Copy From** dropdown, select the source domain (the site whose files you want to copy).
4. In the **Copy To** dropdown, select the destination domain.
5. Click **Copy**.

GoAdmio copies the entire `www` directory of the source domain into the destination domain's `www` directory.

> **Important:** The destination account's `www` directory **must be empty** for the copy to proceed. If the destination already contains files, the copy is blocked — clear the destination first using [File Manager](File-Manager) before running the copy.

---

## What Gets Copied

| Item | Copied? | Notes |
|---|---|---|
| **Files and folders in `/www`** | ✅ Yes | The entire web root of the source domain. |
| **File permissions** | ✅ Yes | Preserved during the copy. |
| **Databases** | ❌ No | Use [Copy MySQL Database](Copy-MySQL-Database) separately. |
| **Email accounts** | ❌ No | Configured separately. |
| **DNS records** | ❌ No | Managed via [DNS Manager](DNS-Manager). |
| **SSL certificates** | ❌ No | Install separately via [Install Free SSL Certificate](Install-Free-SSL). |

> **Tip:** After copying files, you will likely need to update the destination site's configuration file (e.g., `wp-config.php`, `.env`) to point at its **own database** — not the source database. If the copied site still references the source database, it may display or modify the wrong data.

---

## After Copying

- **Update configuration:** Edit the destination site's config file to use the correct database name and credentials.
- **Check file ownership:** If the destination site shows permission errors, run [Fix Permissions](Fix-Permissions) for the destination domain.
- **Test the site:** Open the destination domain in a browser and confirm the copied files work.
- **Review the copy:** Use [File Manager](File-Manager) to inspect the destination's `www` directory and confirm all files were copied.

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| Copy is blocked | Destination `www` directory is not empty | Clear the destination's files with [File Manager](File-Manager) first, then re-run the copy |
| Destination site shows a blank page | Config file still points to the source database | Update the config file with the destination's database details |
| Permission errors on the destination | File ownership not updated | Run `/go/fix domain.com` — see [Fix Permissions](Fix-Permissions) |
| Copy fails or times out | Very large site (many GB) | Run during low-traffic hours; watch [Process Monitor](Process-Monitor) |
| Some files missing | Hidden files (e.g., `.htaccess`) may not be copied | Check with [File Manager](File-Manager); copy manually if needed |
| Destination site redirects to source | Hard-coded URLs in the site's config or database | Update the site's URL setting in its config and database |

> **Tip:** If the copied site still redirects to the source domain, check the site's URL in its database (e.g., `wp_options` table for WordPress) — see [phpMyAdmin](phpMyAdmin).

---

## Related

- [Backup Wizard](Backup-Wizard) — full backup of files and databases
- [Copy MySQL Database](Copy-MySQL-Database) — duplicate a database
- [File Manager](File-Manager) — browse and edit files directly
- [Fix Permissions](Fix-Permissions) — repair file permissions
- [Modify Account](Modify-Account) — adjust account settings
- [Command Reference](Command-Reference)

---

*Need to script a file copy? See the [Command Reference](Command-Reference) — `/go/copy` copies a full account, and `/go/serversync` syncs accounts between servers.*