# MySQL Server

This page restarts the **MySQL / MariaDB** database server. It is a single-step confirmation screen: once you confirm, the database service is stopped and started again, and **every open database connection is dropped**.

Location: **Admin Panel → Restart Services → MySQL Server**

> **Warning:** This is the most disruptive restart in the panel. Every website, script, and application that depends on a database loses its connection immediately. Run it during a maintenance window whenever possible.

---

## Overview

MySQL (or its drop-in replacement **MariaDB**) stores the data behind almost every hosted site — CMS content, user accounts, e-commerce orders, logs. Restarting the service **terminates all active connections** and takes databases offline for the duration of the restart, typically **a few seconds** but longer on large or busy servers while the storage engine performs recovery.

Use this page when:

- Database connections fail and the service is **unresponsive** or hung.
- You changed MySQL configuration (buffer sizes, connection limits, `my.cnf`) and need it to take effect.
- You restored or moved a database file and need the server to re-read it.
- You are recovering from a crash, a corrupted InnoDB log, or a full disk.
- The server is refusing new connections because it has hit `max_connections`.

> **Prefer configuration reload when possible.** Many MySQL settings can be changed with `SET GLOBAL` without a restart. Use this page only when a restart is genuinely required or the service is unhealthy.

---

## What the Page Shows

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Restart Services » MySQL Server` — links back to the section index. |
| **Title** | **MySQL Server** with the service icon. |
| **Confirmation text** | *"Are you sure you wish to restart this service?"* |
| **Yes button** | Immediately sends the restart request. There is no separate **Cancel** button. |

To abort, navigate away using the breadcrumb, the sidebar, or the browser back button — nothing is sent until you click **Yes**.

---

## How to Restart MySQL

1. Open **Admin Panel → Restart Services → MySQL Server**.
2. Confirm you are on the right page — the breadcrumb should read `Home » Restart Services » MySQL Server`.
3. Click **Yes**.
4. The request is sent immediately; the page does not show a second confirmation or a progress indicator.
5. Verify the result on [Service Status](Service-Status) — see *After the Restart* below.

> **Note:** Clicking **Yes** restarts the service right away. There is no undo and no rollback — if the configuration is broken, MySQL will fail to come back up and every database on the server will stay offline.

---

## Before You Restart

Restarting is safe only if the configuration and the data files are healthy. A restart **re-reads `my.cnf` and performs InnoDB crash recovery**, so a syntax error or an unclean shutdown can prevent the service from starting.

1. **Check what changed.** Review recent edits to `my.cnf`, connection limits, or storage settings.
2. **Validate the configuration first** — if you have shell access, run `mysqld --validate-config` (MySQL 8+) or `mysqld --help --verbose` from [Terminal](Terminal) to catch syntax errors before touching the running service.
3. **Check for long-running queries.** Use [phpMyAdmin](phpMyAdmin) or the `SHOW PROCESSLIST` statement to see what is executing — a restart kills it mid-transaction, and **uncommitted transactions are rolled back**.
4. **Confirm disk space.** A full disk during restart prevents InnoDB from writing its recovery log. Check usage in [Server Information](Server-Information).
5. **Warn users.** E-commerce checkouts, form submissions, and background jobs in progress will fail.
6. **Take a backup if the restart is risky.** Use [Backup Wizard](Backup-Wizard) or [Copy MySQL Database](Copy-MySQL-Database) before restarting a production database you cannot easily recover.
7. **Note the current state** in [Service Status](Service-Status) — process ID and uptime — so you can confirm the restart actually happened.

---

## What Happens During a Restart

| Phase | Effect |
|---|---|
| **Shutdown** | New connections are refused. InnoDB flushes dirty pages and writes a clean shutdown marker. Open connections are terminated. |
| **Start** | A new `mysqld` process is spawned and reads `my.cnf`. |
| **Recovery** | If the previous shutdown was unclean, InnoDB replays its redo log — this can take from seconds to minutes depending on the size of the data and the last clean shutdown. |
| **Listening** | The server begins accepting connections again. |

> **Note:** A **large database can take much longer than the "few seconds" you expect**. InnoDB recovery after an unclean shutdown scales with the amount of unflushed data, not with the number of tables. On a busy server with hundreds of GB, plan for minutes, not seconds.

Compared with a **graceful configuration reload**:

| | **Restart** (this page) | **Configuration reload** |
|---|---|---|
| **Process ID** | Changes | Stays the same |
| **Open connections** | Terminated | Preserved |
| **In-flight transactions** | Rolled back | Complete normally |
| **Downtime** | Seconds to minutes | None |
| **Picks up `my.cnf` changes** | Yes | No — only dynamic variables |
| **Use when** | Service is unhealthy, or a setting requires a full restart | You changed a dynamic variable and the service is healthy |

> **Note:** Because a failed restart leaves the database **offline**, every site on the server returns an error page until the configuration is fixed and a restart succeeds.

---

## After the Restart

1. Open [Service Status](Service-Status) and confirm MySQL is **running** with a **new start time**.
2. Confirm the **process ID has changed** — use [Process Monitor](Process-Monitor) to inspect it.
3. Open [phpMyAdmin](phpMyAdmin) or [Adminer](Adminer) and connect to a database to confirm the service answers queries.
4. Load a **dynamic page** on a hosted site — one that queries the database, not just the static homepage.
5. Check that no site is showing **"Error establishing a database connection"** (WordPress), **"SQLSTATE[HY000] [2002]"** (PHP PDO), or a blank page with a database error in the logs.
6. If sites still fail:
   - Check the MySQL error log — accessible from [Terminal](Terminal) under `/var/log/mysql/error.log` or `/var/log/mariadb/mariadb.log`.
   - A failure to start is usually a **configuration error** (`my.cnf`), a **corrupted InnoDB log**, or a **full disk**.
   - Use [Repair MySQL Database](Repair-MySQL-Database) if the service starts but a specific table is corrupt.
   - Use [MySQL Root Password](MySQL-Root-Password) if the restart fails because of an authentication error in the config.

---

## Data Safety

A restart does **not** delete data. InnoDB commits are durable once acknowledged, and uncommitted transactions are rolled back cleanly on recovery. However:

- **Uncommitted transactions are lost.** Any statement not yet committed at the moment of the shutdown is discarded — the client sees a connection-lost error, not a silent rollback.
- **MyISAM tables are not crash-safe** the same way InnoDB is. A restart during a write to a MyISAM table can leave it in a corrupt state. Use [Repair MySQL Database](Repair-MySQL-Database) if a site reports table corruption afterward.
- **`InnoDB` recovery is safe** — it replays the redo log to a consistent state, which is exactly why recovery can take a long time on a large, busy server.

> **Tip:** Convert MyISAM tables to InnoDB with [MyISAM → InnoDB](MyISAM-to-InnoDB) to make future restarts safer and faster to recover from.

---

## Multiple Database Services

Some GoAdmio servers run **MySQL and MariaDB side by side**, or run only one depending on the installation. Confirm which service the page targets before clicking **Yes**:

- The default installation runs **MariaDB** on port 3306.
- If both are installed, they listen on different ports and are managed as separate services.
- Restarting one does **not** restart the other. Sites connected to the other service keep running.

> **Tip:** If only some sites fail after a restart, check which database service each site is configured to use — the page may have restarted the one that was already healthy.

---

## Restarting Other Services

MySQL is only one of the services on this page. The same confirmation flow applies to each:

| Service | Page |
|---|---|
| NGINX | [HTTP Server (NGINX)](HTTP-Server-NGINX) |
| Apache (if installed) | [HTTP Server (Apache)](HTTP-Server-Apache) |
| PHP-FPM for Apache | [PHP-FPM Service for Apache](PHP-FPM-Service-Apache) |
| Mail (Postfix/Dovecot) | [Mail Server (Postfix/Dovecot)](Mail-Server-Postfix-Dovecot) |
| FTP (VSFTPD) | [FTP Server (VSFTPD)](FTP-Server-VSFTPD) |
| SSH | [SSH Server](SSH-Server) |
| DNS (BIND) | [DNS Server](DNS-Server) |
| Whole server | [Reboot](Reboot) |

> **Tip:** Restart only the service that needs it. A [Reboot](Reboot) takes every service down and should be a last resort.

---

## Related Pages

| Page | Why |
|---|---|
| [Service Status](Service-Status) | Confirm MySQL is running and see its start time. |
| [Process Monitor](Process-Monitor) | Inspect the `mysqld` process and its children. |
| [MySQL Databases](MySQL-Databases) | Create, drop, and manage databases once the service is back up. |
| [phpMyAdmin](phpMyAdmin) | Test connectivity and run queries after the restart. |
| [Adminer](Adminer) | Alternative database client. |
| [Repair MySQL Database](Repair-MySQL-Database) | Fix corrupted tables after an unclean restart. |
| [MySQL Root Password](MySQL-Root-Password) | Reset credentials if the service fails to start on authentication. |
| [Database Map Tool](Database-Map-Tool) | Fix ownership of database files after a move or restore. |
| [Import SQL File](Import-SQL-File) | Restore data from a dump after the service is up. |
| [Copy MySQL Database](Copy-MySQL-Database) | Clone a database — useful as a safety backup before a risky restart. |
| [MyISAM → InnoDB](MyISAM-to-InnoDB) | Convert tables to a crash-safe storage engine. |
| [Server Information](Server-Information) | Check disk usage and memory before restarting. |
| [Terminal](Terminal) | Validate `my.cnf` and read the error log. |
| [Command Reference](Command-Reference) | Script the restart instead of using the panel. |

---

## Notes

- This page performs a **full restart**, not a configuration reload.
- **Every open database connection is dropped** — all hosted sites lose database access for the duration.
- **In-flight transactions are rolled back**, not committed.
- **InnoDB recovery time scales with unflushed data**, not with database count — a large server can take minutes.
- The action is sent as soon as you click **Yes**; there is no progress bar. Verify the outcome in [Service Status](Service-Status).
- The button issues a request to the panel's `mysqlserver.php` handler with the restart action.
- If MySQL fails to start, the service stays **down** until the configuration is fixed and a restart succeeds. There is no automatic rollback.
- If you have shell access, **check the error log first** if the restart appears to hang — recovery in progress looks like a hang but is not one.