# ClamAV Antivirus

This page explains the **ClamAV Antivirus** feature in GoAdmio. It lets you scan a domain account's files for viruses, trojans, malware, and other malicious threats — and remove infected files.

Location: **Admin Panel → Security → ClamAV Antivirus**  
Location (User Panel): **Security → ClamAV Antivirus** (if enabled for the account)

---

## Overview

**ClamAV®** is an open-source antivirus engine for detecting trojans, viruses, malware, and other malicious threats. GoAdmio integrates ClamAV so you can scan any domain account's files from the panel — without installing or configuring ClamAV manually.

Use ClamAV to:

- **Scan a website** for malware after a suspected compromise
- **Check uploaded files** for viruses (e.g., a customer uploaded a suspicious ZIP)
- **Verify a restored backup** before making it live
- **Audit a customer account** reported for hosting malicious content
- **Clean an infected site** after a defacement or SEO spam injection
- **Comply with host policies** that require periodic malware scans

> **Warning:** No antivirus catches every threat. ClamAV is effective against **known malware signatures**, but it cannot detect every custom or zero-day attack. Use it alongside [File Manager](File-Manager) inspection, [PHP Disable Functions](PHP-Disable-Functions) hardening, and regular [Backups](Backup-Wizard).

---

## What the Page Shows

| Field / Column | Description |
|---|---|
| **Domain** | The domain/account to scan |
| **Scan** | Start a scan for the selected domain |
| **Status** | Current scan state (idle, running, complete) |
| **Progress** | Files scanned, threats found |
| **Threats Found** | List of detected malicious files with their paths |
| **Actions** | Quarantine, delete, or ignore detected files |

> **Tip:** The scan runs in the background for large accounts. You can navigate away and return to check the result.

---

## How to Scan a Domain

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Security → ClamAV Antivirus**.
3. Select the **Domain** to scan.
4. Click **Scan** (or **Start Scan**).
5. Wait for the scan to complete. Large accounts may take several minutes.
6. Review the **Threats Found** list.

> **Tip:** Scan during low-traffic hours. ClamAV reads every file, which can consume significant CPU and disk I/O on a busy server.

---

## What Gets Scanned

When you scan a domain, ClamAV inspects the account's files:

| Location | Scanned? |
|---|---|
| `www/<domain>` (website files) | ✅ Yes |
| Uploaded media (images, PDFs, archives) | ✅ Yes |
| PHP, JS, HTML files | ✅ Yes |
| Email attachments | ⚠️ Depends on version and configuration |
| Database contents | ❌ No — databases are not files |
| Files outside the account | ❌ No |

> **Note:** Databases (MySQL/MariaDB) are **not** scanned by ClamAV. Malicious content in a database (e.g., injected SEO spam) must be cleaned with SQL queries or the CMS's tools.

---

## Handling Detected Threats

When ClamAV finds a malicious file:

### Review the finding

1. Open the **Threats Found** list.
2. Note the file path, signature name, and detection date.
3. Check the file's context — is it a legitimate file flagged as a false positive, or a real threat?

### Quarantine or delete

| Action | When to use |
|---|---|
| **Quarantine** | Move the file to a quarantine directory — reversible, recommended |
| **Delete** | Permanently remove the file — use when you are certain it is malicious |
| **Ignore** | Keep the file — use only for confirmed false positives |

> **Warning:** Deleting a file that the website depends on will break the site. Quarantine first, test the site, then delete if confirmed malicious.

> **Tip:** After quarantining, check whether the site still works. If it breaks, restore the file from quarantine and investigate whether it is a false positive.

### Investigate the source

A detected file is a symptom, not the root cause. After cleaning:

1. **Identify how the file arrived** — FTP logs ([FTP Logs](FTP-Logs)), File Manager uploads, a compromised CMS plugin, or a vulnerable script.
2. **Check for backdoors** — attackers often leave multiple backdoors. Scan again after cleanup.
3. **Review access logs** — see [Apache Status](Apache-Status) and `/go/httptop` for suspicious requests.
4. **Change passwords** — FTP, database, and panel passwords may be compromised. See [FTP Accounts](FTP-Accounts), [MySQL Databases](MySQL-Databases), and [Password Modification](Password-Modification).
5. **Update the CMS and plugins** — most malware enters through outdated software.

---

## Cleaning an Infected Site

A typical cleanup workflow:

1. **Take a snapshot or backup** — before making changes. See [Snapshots](Snapshots) and [Backup Wizard](Backup-Wizard).
2. **Scan the account** with ClamAV — identify malicious files.
3. **Quarantine** detected files.
4. **Compare the site to a clean copy** — if you have a clean backup or a fresh install of the CMS, diff the files to find modifications.
5. **Check for injected code** — search for common malware patterns:
   ```bash
   grep -r "eval(base64_decode" /home/<user>/www/<domain>
   grep -r "preg_replace.*\/e" /home/<user>/www/<domain>
   grep -r "iframe.*display:none" /home/<user>/www/<domain>