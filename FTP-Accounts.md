# FTP Accounts

This page explains the **FTP Accounts** screen in GoAdmio. It lets you create and manage FTP users for each domain, with access limited to a specific directory. Each FTP account has its own username and password and is restricted to a folder within the domain’s home directory.

Location: **Admin Panel → Files & FTP → FTP Accounts**  
Location (User Panel): **Files & FTP → FTP Accounts**

---

## Overview

FTP accounts provide a way to upload, download, and manage files for a domain without giving full shell or panel access. Each account is tied to:

- A **domain** (and therefore a base directory such as `/home/domain.com/www`)
- A **directory** within that domain (the FTP root for that user)
- Its own **username** and **password**

Use this page to:

- Create new FTP accounts
- View existing accounts (username, directory, permissions)
- Search for an account
- Generate strong passwords

> **Note:** The number of FTP accounts you can create depends on the account’s **Max FTP Accounts** limit — see [Add/Modify Packages](Add-Modify-Packages) and [Modify Account](Modify-Account).

---

## Create an FTP Account

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Files & FTP → FTP Accounts**.
3. Fill in the form:

| Field | Description | Notes |
|---|---|---|
| **Domain** | The domain the FTP account belongs to. | Select from the dropdown. The base path is `/home/<domain>/www`. |
| **Directory** | The folder (relative to the domain’s www root) that the FTP user will access. | Leave blank to use the domain’s www root. |
| **FTP Username** | The username for the FTP account. | Usually `user@domain` or a custom name. |
| **FTP Password** | The password for the FTP account. | Use **Generate Password** for a strong random password. |

4. Click **Create**.

The FTP account is created and appears in the list below.

> **Tip:** The **Directory** field is relative to the domain’s `www` folder. For example, entering `blog` gives the FTP user access to `/home/domain.com/www/blog`.

---

## Form Fields

| Field | Description |
|---|---|
| **Domain** | The domain whose files the FTP user will manage. |
| **Directory** | The subdirectory within the domain’s `www` root that the FTP user is restricted to. Leave blank for the full `www` root. |
| **FTP Username** | The login name for the FTP account. |
| **FTP Password** | The password for the FTP account. Click **Generate Password** for a strong random password. |

> **Note:** The **Directory** field is required if you want to restrict the user to a subfolder. Leaving it blank grants access to the entire `www` directory of the selected domain.

---

## Existing FTP Accounts

Below the form, a table lists all FTP accounts for the domains on the account/server:

| Column | Description |
|---|---|
| **FTP Username** | The FTP login name. |
| **Directory** | The directory the FTP user is restricted to. |
| **Permissions** | The permission scheme applied to the FTP user (e.g., read-only, read/write). |
| **Actions** | Edit or delete the FTP account (if available). |

The footer shows how many records exist, e.g., *"Showing 0 of 0 records."*

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a username or directory.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Related

- [File Manager](File-Manager) — manage files without FTP
- [Directory Privacy](Directory-Privacy) — password-protect directories
- [FTP Logs](FTP-Logs) — view FTP connection logs
- [FTP Permissions](FTP-Permissions) — configure FTP permission schemes
- [Add/Modify Packages](Add-Modify-Packages) — **Max FTP Accounts** limit
- [Modify Account](Modify-Account) — per-account FTP limits
- [Command Reference](Command-Reference)