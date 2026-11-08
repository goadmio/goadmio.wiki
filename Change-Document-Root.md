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
| **Document Root** | The path to serve the site from (e.g., `/www/`). |

---

## How to Change the Document Root

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Domains → Change Document Root**.
3. Select the **Website** (domain) you want to change — e.g., `bedorandsheroq.net`.
4. Enter the new **Document Root** path — e.g., `/www/`.
5. Click **Save** / **Change**.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Domains → Change Document Root**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## Choosing a Document Root

The value you enter is a **path** to the directory that should serve the site.

| Example value | Meaning |
|---|---|
| `/www/` | The default GoAdmio web folder for the site. |
| `/www/public/` | A subfolder of the main web folder — common entry point for frameworks (e.g., Laravel, Symfony). |
| `/www/blog/` | A subdirectory used for a specific section or app. |
| `/home/user/mysite/www` | A specific absolute path. |

> **Tip:** Use a path that already contains your site's entry file (`index.php`, `index.html`, etc.). If your application's entry point is in a subfolder such as `public/`, point the document root there (e.g., `/www/public/`) rather than at the project root.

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