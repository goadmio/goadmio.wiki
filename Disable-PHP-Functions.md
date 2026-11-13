# Disable PHP Functions

This page controls the **`disable_functions`** directive in PHP for each hosted domain. The directive takes a comma-separated list of PHP function names that PHP will **refuse to execute** — any script on the account that calls one of these functions will fail with a fatal error. It is one of the most effective hardening measures against PHP-based attacks because it blocks the functions that allow a compromised script to run shell commands.

Location: **Admin Panel → Security → Disable PHP Functions**

---

## Overview

PHP has many built-in functions that can be dangerous when a script is compromised or is itself malicious. Functions like `exec()`, `shell_exec()`, and `system()` allow a PHP script to run arbitrary shell commands on the server — the first thing an attacker tries after gaining a foothold. `mail()` can be abused to send spam directly from the server, bypassing SMTP rate limits. `proc_open()` and `popen()` spawn new processes.

The **`disable_functions`** directive is a PHP-level blocklist: any function listed there is treated as if it does not exist. A compromised script cannot call it, so the attack fails before it starts.

This page lets you set `disable_functions` **per domain** — each domain has its own editable list. That means a strict baseline for customer sites, a looser list for a site that legitimately needs a function you've blocked, or a much stricter list for a high-risk site.

Use this page to:

- **Harden every hosted domain** against common PHP-based attacks.
- **Tailor the blocklist** for a site that legitimately needs `mail()` or another blocked function.
- **Review** what is currently disabled on each domain.
- **Roll out a stricter baseline** to all domains in one pass.

> **Important:** The blocklist is a **PHP-level** restriction. It only applies to PHP scripts served through PHP-FPM (or whatever PHP handler the account uses). It does not affect shell commands run by `cron`, SSH, or other server processes — those are governed by [Manage Shell Access](Manage-Shell-Access) and the operating system's own permissions.

---

## What the Page Shows

### Header

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Security » Disable PHP Functions` — links back to the Security section. |
| **Title** | **Disable PHP Functions** with the `disable-functions.svg` icon. |
| **Help link** | The `?` in the title opens `https://www.goadmio.com/docs/Disable-PHP-Functions`. |

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `disable-functions.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Domain** and **Disable Functions**.

### Per-domain table

| Column | Sortable | Description |
|---|---|---|
| **Domain** | Yes | The hosted domain. The name is a link to the site's homepage (`http://<domain>`) in a new tab. |
| **Disable Functions** | Yes | An editable text input containing the comma-separated list of PHP functions to block for that domain. |

Each row corresponds to **one domain**. There is no separate "save" button — the value is saved **automatically** when the input loses focus or when you press **Enter**. The change is applied to the domain's PHP-FPM pool, which means the new list takes effect on the **next PHP request** — no service restart is required.

> **Note:** The search box is shared with other admin pages — it is the same "quick search" component. In the current empty state, no rows appear; the table renders once at least one hosted domain exists.

### Empty state

When no domains exist (or the search matches nothing), the footer shows:
