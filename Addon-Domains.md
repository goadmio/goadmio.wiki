# Addon Domains

This page manages the **addon domains** attached to hosting accounts. An addon domain is an additional domain that shares the account's resources (disk, bandwidth, mailboxes, databases) but is **not** the account's primary domain. Add a domain here to serve a second website from the same hosting account.

Location: **Admin Panel → Domains → Addon Domains**

> **Note:** An addon domain is different from a **domain alias** (see [Domain Aliases](Domain-Aliases)) — an alias points to the same content as the primary domain, while an addon domain has its own document root, mailboxes, and DNS zone.

---

## Overview

An addon domain lets one hosting account serve **multiple independent websites**. Each addon domain gets:

- Its **own document root** (typically `/public_html/<addon-domain>/` on the account).
- Its **own mailboxes** (`user@addon-domain.com`).
- Its **own DNS zone** (editable via [DNS Manager](DNS-Manager)).
- Its **own databases** (MySQL, SQLite).

The addon domain shares the account's **disk space** and **bandwidth** quotas — it does not have separate limits.

Use this page to:

- **Add** a new addon domain to an account.
- **Search** the addon domains across the server.
- **Delete** an addon domain that is no longer needed.
- **Promote** an addon domain to be the account's primary domain (a shortcut to the [Promote Addon Domain](Promote-Addon-Domain) page).

> **Note:** An addon domain requires its **DNS to point to the server** before it works. Point the domain's nameservers to the server — see [Nameservers](Nameservers) and [DNS Manager](DNS-Manager).

---

## What the Page Shows

### Header

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Domains » Addon Domains` — links back to the Domains section. |
| **Title** | **Addon Domains** with the addon-domain icon. |
| **Help link** | The `?` in the title opens `https://www.goadmio.com/docs/Addon-Domains`. |

### Add Addon Domain form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Addon Domain** | Text | Max **255** characters | The full domain to add (e.g. `example.org`) |
| **Domain** | Dropdown | — | The **existing hosting account** the addon domain will be attached to. Lists every hosted account on the server (e.g. `download.goadmio.com`, `gbp.ae`, `goadmio.com`). |
| **Password** | Password | **Required** — see *Password Rules* below | The password for the addon domain's FTP / system user |
| **Generate Password** | Link | — | Fills the password field with a random strong password |
| **Create** | Button | — | Creates the addon domain |

### Password Rules

The password field enforces a strict pattern:

```
^(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}$
```

| Requirement | Meaning |
|---|---|
| **At least 8 characters** | Total length 8 or more |
| **At least 1 digit** | A number `0-9` |
| **At least 1 lowercase letter** | `a-z` |
| **At least 1 uppercase letter** | `A-Z` |

A password that fails any of these rules is rejected by the browser **before** the form is submitted — no server round-trip.

> **Tip:** Click **Generate Password** to fill the field with a compliant random password. Copy it before submitting — it is not shown again.

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `addon.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Addon Domain** and **Owner**.

### Addon Domains table

| Column | Width | Description |
|---|---|---|
| **Addon Domain** | 25% | The addon domain name. |
| **Owner** | 25% | The hosting account the addon domain belongs to. |
| **Created Date** | 25% | When the addon domain was added. |
| **Action** | 23% | Per-row action menu. See *Row Actions* below. |

### Row Actions

Each row has an **Action** dropdown button that opens a menu with:

| Action | What it does |
|---|---|
| **Dlete** *(sic)* | Deletes the addon domain. ⚠️ See *Bug: Dlete typo* below. |
| **Make Primary** | Promotes this addon domain to be the account's primary domain — the same operation as the standalone [Promote Addon Domain](Promote-Addon-Domain) page. |

> **Note:** The **Make Primary** shortcut here is convenient — you don't need to navigate to the separate Promote page. Both routes perform the same promotion.

### Bug: `Dlete` typo

The Action menu shows **`Dlete`** instead of **`Delete`** — a typo in the panel's markup. The link works correctly (it calls `addon.php?Delete=1&…`), but the label is misspelled. **Report this to the panel maintainers** — it's a one-character fix in the source.

### Empty state

When no addon domains exist (or the search matches nothing), the footer shows:

```
Showing 0 of 0 records.
```

The table renders **zero rows**.

---

## How to Add an Addon Domain

1. Confirm the **domain's DNS points to the server** — the nameservers must be set at the registrar. See [Nameservers](Nameservers).
2. Open **Admin Panel → Domains → Addon Domains**.
3. **Addon Domain** — enter the domain (e.g. `example.org`). Do **not** include `http://`, `https://`, `www.`, or a trailing slash.
4. **Domain** — pick the hosting account the addon domain will attach to. This determines which disk quota, mailboxes, and databases it shares.
5. **Password** — enter a compliant password (or click **Generate Password**). **Copy the password** — it is not shown again after submission.
6. Click **Create**.
7. The addon domain appears in the table with today's date.
8. **Upload the website files** to the addon domain's document root — see [File Manager](File-Manager) or [FTP Accounts](FTP-Accounts).
9. **Add mailboxes** if needed — see [Email Accounts](Email-Accounts).

> **Tip:** The addon domain's DNS zone is created automatically. Confirm the A/AAAA records point to the server's IP — see [DNS Manager](DNS-Manager).

---

## Deleting an Addon Domain

Open the row's **Action** menu → **Dlete** *(sic)*.

> **Warning:** Deleting an addon domain removes its document root, mailboxes, databases, and DNS zone. **This is destructive and cannot be undone.** Back up the site's files and databases first — see [Backup Wizard](Backup-Wizard).

The deletion is confirmed in a separate step (`Step=1`), so you are not removed immediately — but **do not rely on that as a safety net**. Treat every delete as final.

---

## Promoting an Addon Domain to Primary

Open the row's **Action** menu → **Make Primary**.

This is a shortcut to the [Promote Addon Domain](Promote-Addon-Domain) page's functionality — it converts the addon domain to be the account's primary domain.

> **Warning:** Promotion is a structural change. Mail addresses, FTP credentials, panel login, and the document root may all change. See [Promote Addon Domain](Promote-Addon-Domain) for the full implications before using the shortcut.

The former primary domain may or may not appear as an addon domain afterward — depending on the panel build. Check the addon domains list after promotion.

---

## Relationship to Other Domain Pages

| Page | Relationship |
|---|---|
| **[Promote Addon Domain](Promote-Addon-Domain)** | The standalone page for promoting an addon → primary. Same action as the row's **Make Primary** shortcut. |
| **[Domain Aliases](Domain-Aliases)** | Alias / parked domains — they serve the **primary domain's** content, unlike addon domains |
| **[Create Subdomain](Create-Subdomain)** | Subdomains — prefixes of a primary domain, not independent domains |
| **[Change Document Root](Change-Document-Root)** | Change where an addon domain's files are served from |
| **[DNS Manager](DNS-Manager)** | Edit the addon domain's DNS zone |
| **[Change Primary Domain](Change-Primary-Domain)** | The **admin** page in Accounts & Plans for directly changing an account's primary domain |
| **[Email Accounts](Email-Accounts)** | Create mailboxes for the addon domain |
| **[MySQL Databases](MySQL-Databases)** | Create databases for the addon domain |

---

## Troubleshooting

### The addon domain shows the primary domain's content

The addon domain's **document root** may still be pointing at the primary domain's directory, or its vhost hasn't been written yet.

- Check the document root — see [Change Document Root](Change-Document-Root).
- Rebuild the web config — see [Rebuild Web Config](Rebuild-Config) if available.
- Clear any caching — see [Cache Website](Cache-Website).

### The addon domain does not resolve

The domain's **DNS is not pointing to the server**. This is by far the most common cause.

- Run [Nameserver Lookup](Nameserver-Lookup) — confirm the domain's NS records point to the server's nameservers.
- Run [Track DNS](Track-DNS) — trace the resolution path.
- If the registrar still has the old nameservers, update them there — the panel cannot change registrar delegation.

### "Domain already exists" when adding

The domain is already in the addon domains list, or is already a primary domain of another account.

- Search the addon domains list for it.
- Check [List Accounts](List-Accounts) — the domain may already be an account's primary.

### The password field rejects a valid password

The password must contain at least **one digit, one lowercase, one uppercase, and 8+ characters**. A password like `mypassword` fails — it has no digit and no uppercase. Use `MyP4ssw0rd` or click **Generate Password**.

### "Dlete" typo

Cosmetic bug — the label is misspelled but the action works. Report to the panel maintainers.

### Promotion "half-completed" — mail, FTP, or panel access broken

The promotion was interrupted or failed mid-way. See [Promote Addon Domain](Promote-Addon-Domain) → *Troubleshooting* for recovery steps.

---

## Best Practices

| Practice | Why |
|---|---|
| **Confirm DNS before adding** | Adding a domain whose DNS isn't pointed at the server causes "why doesn't my site work" tickets |
| **Back up before deleting** | Deletion is destructive — see [Backup Wizard](Backup-Wizard) |
| **Use a distinct document root per addon domain** | Prevents one site from overwriting another's files |
| **Use a strong unique password** | Use **Generate Password** — the password is for FTP and system access |
| **Consider whether an alias is more appropriate** | If the addon domain should serve the **same** content as the primary, use [Domain Aliases](Domain-Aliases) instead |
| **Check the disk quota** | The addon domain shares the account's disk — adding more sites increases usage |

---

## Related Pages

| Page | Why |
|---|---|
| [Promote Addon Domain](Promote-Addon-Domain) | Convert an addon domain to be the account's primary |
| [Create Subdomain](Create-Subdomain) | Subdomains — different from addon domains |
| [Domain Aliases](Domain-Aliases) | Alias domains — share the primary's content |
| [Change Document Root](Change-Document-Root) | Change where the addon domain's files are served |
| [DNS Manager](DNS-Manager) | Edit the addon domain's DNS zone |
| [Nameservers](Nameservers) | The nameservers the server advertises |
| [Nameserver Lookup](Nameserver-Lookup) | Confirm the domain's NS records point to the server |
| [Track DNS](Track-DNS) | Trace the domain's resolution |
| [Email Accounts](Email-Accounts) | Create mailboxes for the addon domain |
| [MySQL Databases](MySQL-Databases) | Create databases for the addon domain |
| [FTP Accounts](FTP-Accounts) | Upload files to the addon domain's directory |
| [File Manager](File-Manager) | Browser-based file management |
| [Backup Wizard](Backup-Wizard) | Back up before deleting an addon domain |
| [Cache Website](Cache-Website) | Clear cache when the addon domain's content doesn't update |
| [List Accounts](List-Accounts) | Check whether the domain is already a primary of another account |

---

## Notes

- **An addon domain has its own document root, mailboxes, databases, and DNS zone** — unlike a domain alias which shares the primary's content.
- **The addon domain shares the account's disk and bandwidth quotas** — it does not have separate limits.
- **DNS must point to the server** before the addon domain works — see [Nameservers](Nameservers).
- **The Password field enforces** at least 8 chars + 1 digit + 1 lowercase + 1 uppercase. Use **Generate Password** to comply.
- **The password is not shown again** after submission — copy it before clicking Create.
- **The Action menu shows `Dlete` instead of `Delete`** — a cosmetic typo in the panel; the action works.
- **`Make Primary` in the row action** is a shortcut to the [Promote Addon Domain](Promote-Addon-Domain) page — it's the same operation.
- **Deleting is destructive** — removes files, mailboxes, databases, and DNS zone. Back up first.
- **Promotion is a structural change** — mail, FTP, and panel access may change. Read [Promote Addon Domain](Promote-Addon-Domain) first.
- **The `Domain` dropdown lists every hosted account** — pick the account that should own the addon domain.

---

**Last updated:** 2026-11-14