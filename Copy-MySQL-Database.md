# Copy MySQL Database

This page explains the **Copy MySQL Database** tool in GoAdmio. It lets you duplicate an existing MySQL database into a new database on the server — typically to create a staging copy, migrate a database to another account, or take a backup before making changes.

Location: **Admin Panel → Backup → Copy MySQL Database**

---

## Overview

**Copy MySQL Database** duplicates the **structure and data** of an existing database into a **new database** on the server. The source database is **not modified** — a full copy is created under a new name, with a new owner and a new database user.

Common use cases:

- Creating a **staging** copy of a live database for testing
- Migrating a database from one hosting account to another
- Taking a **snapshot** before applying major updates
- Duplicating a site for a new customer

> **Note:** This tool copies the database only. It does **not** copy website files. For a full account copy (files + database), see [Copy Files and Folders](Copy-Files-Folders) or [Backup Wizard](Backup-Wizard).

---

## Form Fields

The form has two sections: **Copy From** and **Copy To**.

### Copy From

| Field | Description |
|---|---|
| **MySQL Database** | The existing database to copy. The dropdown lists every database on the server, formatted as `database_name (domain)` — e.g., `emamazoz (emamazoz.com)`. |

### Copy To

| Field | Description | Notes |
|---|---|---|
| **Domain** | The domain that will own the new database. | Select from the dropdown of domains on the server. |
| **Database Name** | The name for the new database. | A new name; must not already exist. |
| **Database Username** | The MySQL user to create for the new database. | Usually the same as the database name or the domain. |
| **Password** | The password for the new database user. | Must be at least **8 characters**, with **one number**, **one uppercase letter**, and **one lowercase letter**. |

> **Tip:** The new database name and username are usually derived from the destination domain (e.g., `example_staging`, `example_staging`). Choose a name that clearly identifies the copy's purpose.

---

## How to Copy a Database

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Backup → Copy MySQL Database**.
3. In the **Copy From** section, select the source database from the **MySQL Database** dropdown.
4. In the **Copy To** section:
   - Select the **Domain** that will own the new database.
   - Enter a **Database Name** for the copy (e.g., `example_staging`).
   - Enter a **Database Username** (e.g., `example_staging`).
   - Enter and confirm the **Password** for the new user.
5. Click **Copy**.

The database is duplicated into a new database, with a new database user and the password you provided. The source database remains untouched.

---

## What Happens

When you click **Copy**:

1. GoAdmio creates a **new database** with the name you entered.
2. A **new MySQL user** is created with the username and password you provided.
3. The new user is **granted privileges** on the new database.
4. The **structure and data** of the source database are copied into the new one.
5. The copy is assigned to the **destination domain/account**.

The process can take time for large databases. Do not close the panel while the copy is running.

> **Warning:** The copy uses server resources (CPU, disk I/O, and temporary disk space roughly equal to the size of the source database). For large databases, run the copy during low-traffic hours — see [Process Monitor](Process-Monitor) to watch resource usage.

---

## After Copying

- **Update the application:** Edit the copied site's configuration file (e.g., `wp-config.php`, `.env`) to point at the **new database name** and **new database user credentials**.
- **Verify the data:** Open [phpMyAdmin](phpMyAdmin) or [Adminer](Adminer) to confirm the tables and rows were copied correctly.
- **Test the copy:** Open the staging site or the test application and confirm it works.
- **Clean up when done:** If the copy was temporary, delete it via [MySQL Databases](MySQL-Databases) to free up space.

> **Tip:** If the new database is meant for a **staging site**, also set the site's URL to the staging domain in the application config — otherwise the app may redirect visitors to the live site.

---

## What the Copy Does Not Do

| Item | Copied? | Notes |
|---|---|---|
| **Database structure (tables)** | ✅ Yes | Tables and indexes are recreated. |
| **Database data (rows)** | ✅ Yes | All rows are copied. |
| **Database users/grants** | ❌ No | A **new** user is created. The source user's grants are not copied. |
| **Website files** | ❌ No | Use [Copy Files and Folders](Copy-Files-Folders) or [File Manager](File-Manager). |
| **Email accounts** | ❌ No | Configured separately — see [Email Accounts](Email-Accounts). |
| **DNS records** | ❌ No | Configured separately — see [DNS Manager](DNS-Manager). |

> **Note:** If the source database used **stored procedures**, **triggers**, or **views** with `DEFINER` clauses, those may need attention after the copy — the `DEFINER` may still reference the original user. Adjust them in [phpMyAdmin](phpMyAdmin) if needed.

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| Copy fails with "database exists" | The new database name is already in use | Choose a different **Database Name** |
| Copy fails with "user exists" | The new username is already in use | Choose a different **Database Username** |
| Copy fails with "access denied" | The new user was not granted privileges | Check [MySQL Databases](MySQL-Databases) to confirm the user's grants |
| Copy takes very long | Large database (GB+ scale) | Run during low-traffic hours; watch [Process Monitor](Process-Monitor) |
| Copied site still shows old data | Application config still points at the source DB | Update the config with the new database name and user |
| Password rejected | Does not meet requirements | Use at least 8 characters with one number, one uppercase, and one lowercase letter |

---

## Related

- [MySQL Databases](MySQL-Databases) — create and manage databases and users
- [phpMyAdmin](phpMyAdmin) — web database manager
- [Adminer](Adminer) — web database manager
- [Repair MySQL Database](Repair-MySQL-Database) — fix corrupted tables
- [Database Map Tool](Database-Map-Tool) — change database ownership
- [Import SQL File](Import-SQL-File) — restore a dump
- [Backup Wizard](Backup-Wizard) — full backup of files and databases
- [Copy Files and Folders](Copy-Files-Folders) — duplicate website files
- [Command Reference](Command-Reference)

---

*Need to script database copies? See the [Command Reference](Command-Reference) — `/go/copydatabase` copies a database to another server, and `/go/copy` copies full accounts.*