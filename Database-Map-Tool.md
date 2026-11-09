# Database Map Tool

This page shows every MySQL/MariaDB database on the server, its size, and its current owner. It lets you reassign a database from one owner to another — useful when moving databases between accounts, correcting ownership after a migration, or cleaning up databases owned by `root`.

Location: **Admin Panel → Databases → Database Map Tool**

---

## Overview

The **Database Map Tool** provides a complete list of all databases on the server with:

- The **database name**
- Its **size** on disk
- The **owner** (either `root` or a hosting account)
- A **Change Owner** action for each database

Use this page to:

- See which account owns each database
- Identify databases owned by `root` (often a sign they were created manually or by a migration)
- Reassign a database to the correct hosting account
- Audit database ownership across the server

> **Note:** Changing ownership updates which account the database belongs to. It does **not** change the database content, users, or permissions beyond the owner mapping. For user-level grants, use [MySQL Databases](MySQL-Databases).

---

## What the Page Shows

The table lists every database with:

| Column | Description |
|---|---|
| **Database Name** | The name of the database. Clicking it opens the **Change Owner** view for that database. Click header to sort. |
| **Size** | The disk size used by the database (e.g., `11.71 GB`, `35.02 MB`). Click header to sort. |
| **Owner** | The current owner. Displayed as `root` or as `domain (username)` (e.g., `emamazoz.com (emamazoz)`). |
| **Change Owner** | A link to reassign the database to a different owner. |

**Example rows:**

| Database Name | Size | Owner |
|---|---|---|
| `crm` | 11.71 GB | `root` |
| `emamazoz1` | 35.02 MB | `emamazoz.com (emamazoz)` |
| `gateway_em` | 60.13 MB | `gateway.com.eg (gateway.com.eg)` |
| `mls` | 2.88 GB | `mls.eg (mls.eg)` |
| `phpmyadmin` | 400 KB | `root` |

The footer shows how many records exist, e.g., *"Showing 12 of 12 records."*

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a database name, owner, or size.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Change Database Owner

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Databases → Database Map Tool**.
3. Locate the database in the list (use **Search** if needed).
4. Click **Change Owner** on the right of the row, or click the database name.
5. A list of available owners opens — select the **new owner** (hosting account or `root`).
6. Confirm the change.

The database is reassigned to the new owner. The **Owner** column updates to reflect the change.

> **Tip:** Databases owned by `root` are typically ones created manually (e.g., via phpMyAdmin or command line) or by a migration. Reassign them to the correct hosting account so they are properly managed and counted against that account's limits.

---

## Why Ownership Matters

- **Quota and management:** A database owned by a hosting account is managed through that account's panel and counts against its limits (see [Add/Modify Packages](Add-Modify-Packages)).
- **Backups:** Backups and restores often use the owner mapping to decide which account a database belongs to — see [Backup Wizard](Backup-Wizard).
- **Security:** Databases owned by `root` bypass account-level restrictions. Reassigning them to the correct account keeps permissions consistent.

> **Warning:** Reassigning a database does **not** change the MySQL user grants. If the new owner's application uses a different database user, verify that user has the necessary privileges — see [MySQL Databases](MySQL-Databases).

---

## Related

- [MySQL Databases](MySQL-Databases) — create and manage databases and users
- [Repair MySQL Database](Repair-MySQL-Database) — fix corrupted tables
- [MySQL Root Password](MySQL-Root-Password) — change the MySQL root password
- [Import SQL File](Import-SQL-File) — restore a dump
- [Copy MySQL Database](Copy-MySQL-Database) — duplicate a database
- [Add/Modify Packages](Add-Modify-Packages) — database limits per package
- [Command Reference](Command-Reference)