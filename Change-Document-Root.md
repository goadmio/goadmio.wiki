# Change Document Root

This page explains how to change the **document root** (web root) of a website in GoAdmio. The document root is the directory from which the web server serves a site's files — by default the GoAdmio main web folder is `/www/`.

Location: **Admin Panel → Domains → Change Document Root**  
Location (User Panel): **Domains → Change Document Root**

---

## Overview

The **document root** is the top-level directory the web server maps to a domain. When a visitor requests `https://example.com/`, the server serves the file from the document root (e.g., `index.php` or `index.html`).

By default, GoAdmio serves each site's files from the **`www`** folder (`/www/`). **Change Document Root** lets you point a site at a different directory — useful for:

- Serving a site from a subdirectory of `/www/`
- Hosting an application with a fixed entry folder (e.g., `/www/public/`)
- Migrating a site without moving files into the default location
- Separating front-end and back-end files

> **Note:** Changing the document root changes where the web server looks for files. If the new path does not contain an index file (e.g., `index.php`, `index.html`), the site may return a directory listing, a 403, or a 404.

---

## Change Document Root Form

| Field | Description |
|---|---|
| **Website** | The domain whose document root you want to change (e.g., `bedorandsheroq.net`). |
| **Document Root** | The path to serve the site from. The default is `/www/` — enter only the part **after** `/www/` (e.g., `public`). |

---

## How to Change the Document Root

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Domains → Change Document Root**.
3. Select the **Website** (domain) you want to change — e.g., `bedorandsheroq.net`.
4. In **Document Root**, enter the path **after** `/www/`. The field already assumes `/www/` as the base, so:
   - Leave it blank or enter `/` to serve directly from `/www/`.
   - Enter `public` to serve from `/www/public/`.
   - Enter `blog` to serve from `/www/blog/`.
5. Click **Save** / **Change**.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Domains → Change Document Root**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## Choosing a Document Root

The field is relative to the default `/www/` root. Enter the subfolder name (or path) **after** `/www/`.

| You enter | Site is served from |
|---|---|
| *(blank)* or `/` | `/www/` — the default web root |
| `public` | `/www/public/` |
| `blog` | `/www/blog/` |
| `public/html` | `/www/public/html/` |

> **Tip:** Use a path that already contains your site's entry file (`index.php`, `index.html`, etc.). If your application's entry point is in a subfolder such as `public/`, enter `public` so the site serves from `/www/public/` rather than `/www/`.

> **Warning:** Avoid pointing the document root at a directory that contains sensitive files (e.g., `.env`, config files, backups). Only web-accessible files should live under the document root.

---

## After Changing

- **Test the site:** Visit the domain and confirm the correct site loads.
- **Check index files:** Ensure the new directory contains `index.php` or `index.html`.
- **SSL & redirects:** If you use HTTPS or redirects, verify they still work — see [Install Free SSL Certificate](Install-Free-SSL) and [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS).
- **Permissions:** If the site fails with 403 errors, check directory permissions — see [Fix Permissions](Fix-Permissions).
- **Rewrite rules:** Apps that rely on `.htaccess` or web-server rewrites (e.g., WordPress) may need their rules adjusted — see [Rebuild Web Config](Rebuild-Config).

---

## Related

- [Create Subdomain](Create-Subdomain)
- [Addon Domains](Addon-Domains)
- [Domain Aliases](Domain-Aliases)
- [Fix Permissions](Fix-Permissions)
- [Rebuild Web Config](Rebuild-Config)
- [Install Free SSL Certificate](Install-Free-SSL)
- [Apache Configuration](Apache-Configuration)
- [Command Reference](Command-Reference)

---

*Need to script document root changes? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*