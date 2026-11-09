# GitHub Downloader

This page explains the **GitHub Downloader** screen in GoAdmio. It lets you download a GitHub repository directly into a directory on a domain — or keep a directory **synced** with a GitHub repository.

Location: **Admin Panel → Files & FTP → GitHub Downloader**  
Location (User Panel): **Files & FTP → GitHub Downloader**

---

## Overview

**GitHub Downloader** pulls files from a GitHub repository (or a downloadable URL) into a chosen folder on a domain. You can:

- **Download once** — fetch the repository content into the directory
- **Sync** — keep the directory updated with the repository on an ongoing basis

This is useful for:

- Deploying static sites, themes, or scripts hosted on GitHub
- Pulling files into a new site without using FTP or File Manager
- Keeping a directory in sync with a repository during development

> **Note:** The download and sync happen **on the server**. The server must be able to reach GitHub (outbound HTTPS allowed).

---

## Download a Repository

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Files & FTP → GitHub Downloader**.
3. Fill in the form:

| Field | Description | Notes |
|---|---|---|
| **Domain** | The domain whose folder will receive the files. | Select from the dropdown. Base path is `/home/<domain>/www`. |
| **Directory** | The folder (relative to the domain’s `www` root) to download into. | Leave blank to use the `www` root. |
| **URL** | The GitHub repository URL (or a downloadable archive URL). | Required. |
| **Syncing With GitHub** | Checkbox to keep the directory synced with the repository. | Optional. |

4. Click **Download**.

The files are downloaded into the directory. If **Syncing With GitHub** is checked, GoAdmio keeps the directory in sync with the repository.

> **Tip:** For a public repository, use the repository URL (e.g., `https://github.com/user/repo`). For a specific branch or archive, use the archive URL (e.g., `https://github.com/user/repo/archive/refs/heads/main.zip`).

---

## Form Fields

| Field | Description |
|---|---|
| **Domain** | The domain that owns the destination folder. |
| **Directory** | The folder within the domain’s `www` root to download into. |
| **URL** | The GitHub repository or archive URL to download from. |
| **Syncing With GitHub** | When checked, the directory is kept in sync with the repository; when unchecked, this is a one-time download. |

---

## Existing Downloads

Below the form, a table lists all GitHub downloads and syncs:

| Column | Description |
|---|---|
| **URL** | The source URL that was downloaded. Click to sort. |
| **Directory** | The destination directory on the server. Click to sort. |
| **Date** | When the download or sync was created. Click to sort. |
| **Username** | The account/domain that owns the download. Click to sort. |
| **Status** | The sync status (e.g., enabled or disabled). Click to sort. |
| **Actions** | Edit or remove the entry (if available). |

The footer shows how many records exist, e.g., *"Showing 0 of 0 records."*

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a URL, directory, or username.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Sync vs. One-Time Download

| Mode | Behavior |
|---|---|
| **One-time download** (Sync unchecked) | Files are downloaded once. Later changes in the repository are **not** reflected. |
| **Sync** (Sync checked) | The directory is kept in sync with the repository on an ongoing basis. |

> **Tip:** Use **Sync** for code that evolves (themes, scripts, docs). Use **one-time download** for static assets or files you plan to edit locally.

> **Warning:** Syncing **overwrites** files in the destination directory that match repository paths. Do not sync into a directory that contains local changes you want to keep.

---

## Related

- [File Manager](File-Manager) — browse and edit files directly
- [FTP Accounts](FTP-Accounts) — upload files via FTP
- [Change Document Root](Change-Document-Root) — where the site is served from
- [Fix Permissions](Fix-Permissions) — repair file permissions
- [Command Reference](Command-Reference)