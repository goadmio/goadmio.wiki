# MySQL Root Password

This page lets you change the **root password** for the MySQL/MariaDB server. The root database password is the highest-privilege credential for the database server — it can access every database, every table, and every user on the instance.

Location: **Admin Panel → Databases → MySQL Root Password**

---

## Overview

The MySQL `root` user has unrestricted access to the entire database server. Changing this password is a core security practice — especially on a fresh install, after a migration, or when access may have been shared too widely.

GoAdmio stores the MySQL root password so it can perform privileged database operations (creating databases, managing users, repairing tables). When you change the root password here, GoAdmio updates its stored copy automatically — you do not need to update it anywhere else.

> **Warning:** If you change the MySQL root password **outside** GoAdmio (e.g., with `ALTER USER` over the shell), GoAdmio's stored copy becomes stale and database operations that need root may fail. Always use this page, or update the stored password afterward.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **New Password** | The new MySQL root password. | Required. Must be at least **8 characters**, with **one number**, **one uppercase letter**, and **one lowercase letter**. |
| **Verify New Password** | Re-enter the new password to confirm. | Must match **New Password**. |

> **Tip:** Click **Generate Password** to create a strong random password. Store it securely — losing the MySQL root password can require recovery steps to regain database access.

---

## Change the MySQL Root Password

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Databases → MySQL Root Password**.
3. Enter the **New Password** (or click **Generate Password**).
4. Re-enter the same password in **Verify New Password**.
5. Click **Change Password**.

The password is changed immediately. No service restart is required.

---

## Password Requirements

The new password must match the following pattern:

- At least **8 characters**
- Contains at least **one number** (`0–9`)
- Contains at least **one uppercase letter** (`A–Z`)
- Contains at least **one lowercase letter** (`a–z`)

> **Note:** If the password does not meet these rules, the form rejects it with an error message.

---

## After Changing

- **Verify access:** Open [phpMyAdmin](phpMyAdmin) or [Adminer](Adminer) and log in as `root` with the new password to confirm it works.
- **Update saved credentials:** If you keep the MySQL root password in a password manager, deployment script, or application config, update it there too.
- **Check panel operations:** Confirm that tasks requiring MySQL root (creating databases, repairing tables, managing users) still succeed. If they fail, the stored password is out of sync — re-save it here.
- **Check applications:** Applications typically connect as their **own database users**, not as `root`, so they are **not** affected by this change. Only tools that use the MySQL root account are affected.

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| Panel database operations fail after change | Password changed outside GoAdmio | Re-save it on this page so GoAdmio's stored copy is updated |
| Cannot log in as MySQL root | Password not entered correctly, or changed externally | Use the new password; if forgotten, reset via the server recovery procedure |
| Form rejects the new password | Password does not meet the requirements | Use at least 8 characters with one number, one uppercase, and one lowercase letter |
| Applications fail after change | They use the root account (rare) | Update the application's database configuration with the new password |

---

## Related

- [MySQL Databases](MySQL-Databases) — create and manage databases and users
- [phpMyAdmin](phpMyAdmin) — web database manager
- [Adminer](Adminer) — web database manager
- [Repair MySQL Database](Repair-MySQL-Database) — fix corrupted tables
- [Database Map Tool](Database-Map-Tool) — change database ownership
- [Command Reference](Command-Reference)

---

*Need to script MySQL root password changes? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*