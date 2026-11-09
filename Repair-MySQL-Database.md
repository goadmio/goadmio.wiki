# Repair MySQL Database

This page explains the **Repair MySQL Database** screen in GoAdmio. It lists every MySQL/MariaDB database on the server and lets you run a repair operation on one database or on all databases at once.

Location: **Admin Panel → Databases → Repair MySQL Database**  
Location (User Panel): **Databases → Repair MySQL Database**

---

## Overview

The **Repair MySQL Database** page scans the server for databases and offers a **Repair** action for each. Repair fixes corrupted tables — which can cause errors such as "Table is marked as crashed", "Incorrect key file", or "Unexpected end of file" in applications like WordPress.

Use this page to:

- Identify every database on the server (name, domain, owner, creation date)
- **Repair** a single database
- **Repair all** databases at once
- **Search** for a specific database

> **Note:** Repair uses `mysqlcheck --repair` (or equivalent). It is safe but can briefly lock the affected tables. Run it during low-traffic hours on a busy server.

---

## What the Page Shows

The table lists every database with:

| Column | Description |
|---|---|
| **Database Name** | The database name. Clicking it opens the repair view for that database. Click header to sort. |
| **Domain** | The domain the database belongs to. Click header to sort. |
| **Username** | The account username that owns the database. Click header to sort. |
| **Created Date** | When the database was created. Click header to sort. |
| **Repair** | A **Repair** action link for that database. |

**Example rows:**

| Database Name | Domain | Username | Created Date |
|---|---|---|---|
| `bedorandsheroq_wowo` | `bedorandsheroq.net` | `bedorandsheroq.net` | Thu 5 Nov 2026 2:59 pm |
| `emamazoz` | `emamazoz.com` | `emamazoz` | Tue 16 Sep 2025 12:47 pm |
| `mls` | `mls.eg` | `mls.eg` | Mon 28 Sep 2026 2:04 am |

The footer shows how many records exist, e.g., *"Showing 14 of 14 records."*

---

## Repair a Single Database

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Databases → Repair MySQL Database**.
3. Locate the database in the list (use **Search** if needed).
4. Click **Repair** on the right of the row — or click the database name.
5. Wait for the repair to complete.

GoAdmio runs the repair on that database only. Other databases are not touched.

---

## Repair All Databases

1. Open **Databases → Repair MySQL Database**.
2. Click **Repair All** at the top of the page.
3. Confirm if prompted.

Every database on the server is repaired in turn.

> **Warning:** **Repair All** operates on **every** database on the server — including large production databases. On a busy server this can take a long time and hold table locks. Prefer repairing individual databases during low-traffic hours.

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a database name, domain, or username.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## When to Use Repair

Run a repair when an application reports any of these errors:

| Error | Likely cause |
|---|---|
| **Table is marked as crashed** | Power loss, disk error, or MySQL killed mid-write |
| **Incorrect key file for table** | Corrupted index file |
| **Unexpected end of file** | Truncated table file |
| **Got error 127 / 134 from storage engine** | Table corruption at the storage level |
| **Can't open file (errno: 145 / 24)** | Table corruption (145) or file descriptor limit (24) |

> **Tip:** Repair fixes most corruption issues. If the same table crashes repeatedly, run a full `CHECK TABLE … EXTENDED` in [phpMyAdmin](phpMyAdmin) or [Adminer](Adminer) to see the detailed error, then consider restoring from a backup — see [Restore Full Backup](Restore-Full-Backup).

---

## After Repair

- **Verify:** Open the affected site or application and confirm it works.
- **Check the database:** Use [phpMyAdmin](phpMyAdmin) or [Adminer](Adminer) to run `CHECK TABLE` on the repaired tables — it should return `OK`.
- **Inspect logs:** If repair fails, check the MySQL error log for details.
- **Back up:** If the database was corrupt, take a fresh backup once it is healthy — see [Backup Wizard](Backup-Wizard).

---

## Related

- [MySQL Databases](MySQL-Databases) — create and manage databases
- [phpMyAdmin](phpMyAdmin) — web database manager
- [Adminer](Adminer) — web database manager
- [Import SQL File](Import-SQL-File) — restore a dump
- [Copy MySQL Database](Copy-MySQL-Database) — duplicate a database
- [MyISAM → InnoDB](MyISAM-to-InnoDB) — convert table engine
- [Restore Full Backup](Restore-Full-Backup) — restore a corrupted database from backup
- [Command Reference](Command-Reference)

---

*Need to script database repair? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*