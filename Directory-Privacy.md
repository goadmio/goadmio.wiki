# Directory Privacy

This page explains the **Directory Privacy** screen in GoAdmio. It lets you password-protect a folder within a domain using HTTP authentication — visitors must enter a username and password to access the folder.

Location: **Admin Panel → Files & FTP → Directory Privacy**  
Location (User Panel): **Files & FTP → Directory Privacy**

---

## Overview

**Directory Privacy** adds HTTP Basic Authentication to a chosen directory. When a visitor tries to open that directory in a browser, the server prompts for a username and password before serving the content.

Use this to:

- Protect admin panels, staging sites, or private downloads
- Restrict access to a folder to specific people
- Add a simple layer of security without changing the application

> **Note:** This is **not** the same as FTP permissions or file system permissions — it is an HTTP-layer password prompt served by the web server (Apache).

---

## Protect a Directory

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Files & FTP → Directory Privacy**.
3. Fill in the form:

| Field | Description | Notes |
|---|---|---|
| **Domain** | The domain whose folder you want to protect. | Select from the dropdown. Base path is `/home/<domain>/www`. |
| **Enter a Name for the Protected Directory** | A label for this protection entry (for your reference). | Required. |
| **Directory** | The folder to protect, relative to the domain’s `www` root. | Leave blank to protect the entire `www` root. |
| **Username** | The username visitors must enter. | Required. |
| **Password** | The password visitors must enter. | Must be at least 8 characters, with one number, one uppercase letter, and one lowercase letter. |

4. Click **Password Protect a Folder**.

The folder is now protected. The entry appears in the list below.

> **Tip:** The **Directory** field is relative to the domain’s `www` root. For example, entering `admin` protects `/home/domain.com/www/admin`.

---

## Form Fields

| Field | Description |
|---|---|
| **Domain** | The domain containing the folder to protect. |
| **Enter a Name for the Protected Directory** | A label to identify this protection rule. |
| **Directory** | The relative path to the folder (e.g., `admin`, `private/downloads`). |
| **Username** | The login name required to access the folder. |
| **Password** | The password required to access the folder. |

> **Note:** The password must match the pattern: at least 8 characters, including one number, one uppercase letter, and one lowercase letter.

---

## Existing Protected Directories

Below the form, a table lists all protected directories:

| Column | Description |
|---|---|
| **Directory** | The protected folder path (click to sort). |
| **Directory Username** | The username associated with the protection. |
| **Username** | The account owner (domain) the protection belongs to. |
| **Created Date** | When the protection was added (click to sort). |
| **Actions** | Remove or edit the protection (if available). |

The footer shows how many records exist, e.g., *"Showing 0 of 0 records."*

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a directory name or username.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## How It Works

When a directory is protected:

- GoAdmio creates or updates an `.htaccess` file in the folder with the authentication rules.
- It creates or updates an `.htpasswd` file storing the hashed username and password.
- The web server (Apache) checks these files before serving any file from that directory.

> **Note:** Browsers will show a standard HTTP authentication dialog — not a custom login page. For a custom login form, use the application’s own authentication instead.

---

## Related

- [File Manager](File-Manager) — manage files directly
- [FTP Accounts](FTP-Accounts) — create FTP users
- [FTP Permissions](FTP-Permissions) — configure FTP permission schemes
- [Fix Permissions](Fix-Permissions) — repair file permissions
- [Command Reference](Command-Reference)