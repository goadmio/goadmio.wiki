# Skeleton Directory

This page explains the **Skeleton Directory** feature in the GoAdmio Admin Panel. It defines a template directory whose contents are copied into every new hosting account when it is created.

Location: **Admin Panel → Accounts & Plans → Skeleton Directory**

---

## Overview

The **Skeleton Directory** is a template folder on the server (`/var/skeleton`). When you create a new hosting account and enable **Copy Skeleton Files to Home**, GoAdmio copies the contents of this directory into the account's home / `www` directory.

This is useful for:

- Deploying a standard `index.html` or placeholder page to new accounts
- Shipping default configuration files, `.htaccess` rules, or error pages
- Pre-populating a standard folder structure for every new site
- Enforcing house rules (e.g., a default `robots.txt`) across all accounts

> **Note:** The skeleton is only copied when the **Copy Skeleton Files to Home** option is checked during account creation. Existing accounts are **not** affected — only new ones created after the skeleton is populated.

---

## What the Page Shows

The page explains the skeleton location and provides FTP credentials for managing the directory.

| Field | Description |
|---|---|
| **Path** | `/var/skeleton` — the directory whose contents are used as the template. |
| **Host** | The FTP host for connecting to the server (e.g., `161.97.154.191`). Read-only. |
| **Username** | The FTP username for the skeleton account (e.g., `skeleton`). Read-only. |
| **New Password** | Set or change the password for the skeleton FTP user. |

> **Tip:** The explanation banner reads: *"This directory is what will be used as a skeleton for new accounts. For example if you place an `index.html` file in `/var/skeleton`, and then setup a new account, that account will have a copy of your `index.html` in their `www` directory."*

---

## How to Populate the Skeleton Directory

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Accounts & Plans → Skeleton Directory**.
3. Note the **Host** and **Username**.
4. Set a **New Password** for the skeleton FTP user (see below).
5. Connect to the server via **FTP** (or SFTP) using those credentials.
6. Upload the files and folders you want every new account to receive.
7. The next account you create with **Copy Skeleton Files to Home** enabled will get a copy.

> **Note:** You can also manage `/var/skeleton` via the [File Manager](File-Manager) or over SSH, if you prefer.

---

## Set or Change the Skeleton FTP Password

The form lets you set the password for the skeleton FTP user:

1. Enter the **New Password**.
2. The password must contain:
   - At least **one number**
   - At least **one uppercase letter**
   - At least **one lowercase letter**
   - At least **8 characters**
3. Click **Change Password**.

> **Tip:** Use a strong, unique password. The skeleton FTP user can write files that end up in every new account — treat it as a privileged account.

---

## How the Skeleton Is Applied

When you create a new account (see [Create New Account](Create-New-Account)):

- If **Copy Skeleton Files to Home** is **checked**, GoAdmio copies the contents of `/var/skeleton` into the new account's web directory (e.g., `/www`).
- If **unchecked**, the account starts with an empty web directory.

> **Warning:** The skeleton is copied **once**, at account creation. Changing `/var/skeleton` later does **not** update existing accounts — only accounts created afterward.

---

## Recommended Contents

A typical skeleton might include:

| File / Folder | Purpose |
|---|---|
| `index.html` | Placeholder page for new sites |
| `.htaccess` | Default rewrite rules / security headers |
| `robots.txt` | Default search-engine directives |
| `error/` | Custom error pages (404, 403, 500) |
| `favicon.ico` | Default site icon |

> **Tip:** Keep the skeleton minimal. Anything you add is copied to every new account, so avoid large files or unnecessary clutter.

---

## Related

- [Create New Account](Create-New-Account) — enables **Copy Skeleton Files to Home**
- [File Manager](File-Manager) — manage `/var/skeleton` without FTP
- [FTP Accounts](FTP-Accounts)
- [Add/Modify Packages](Add-Modify-Packages)
- [Web Template Editor](Web-Template-Editor)
- [Command Reference](Command-Reference)

---

*Need to script skeleton changes? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*