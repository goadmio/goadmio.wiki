# FTP Logs

This page explains the **FTP Logs** screen in GoAdmio. It lists every FTP file transfer performed on the server — showing who transferred what, from where, when, and whether the operation succeeded.

Location: **Admin Panel → Files & FTP → FTP Logs**  
Location (User Panel): **Files & FTP → FTP Logs**

---

## Overview

**FTP Logs** records FTP activity for every domain on the server. Each entry captures:

- The **domain** the transfer belongs to
- The **date and time** of the transfer
- How long the transfer took
- The **source IP** and **country** of the client
- The **organization / description** associated with the IP
- The **file size** and **file name**
- The **transfer mode** (Binary or ASCII)
- The **operation** (Upload, Download, etc.)
- The **direction** (Regular)
- Whether the transfer **completed**

Use this page to:

- Audit who uploaded or downloaded files
- Investigate suspicious transfers
- Trace changes to a specific file
- Confirm that a deployment or upload completed

---

## What the Page Shows

The table lists FTP transfers with the following columns:

| Column | Description |
|---|---|
| **#** | Row number on the page. |
| **Domain** | The domain the transfer belongs to. Click to sort. |
| **Date** | The date of the transfer (e.g., `Mon 5 Oct 2026`). Click to sort. |
| **Time** | The time of the transfer (e.g., `14:53:32`). Click to sort. |
| **Transfer Time** | How long the transfer took (e.g., `8 Seconds`). Click to sort. |
| **IP** | The source IP of the client. Click the IP to open a Whois lookup. Click header to sort. |
| **Country** | The country of the source IP, with a flag icon (e.g., 🇮🇹 IT). Click to sort. |
| **Descr** | The organization or description associated with the IP. Click to sort. |
| **File Size** | The size of the transferred file (e.g., `114.52 MB`). Click to sort. |
| **File Name** | The full path of the transferred file (e.g., `/www/ojs-3.5.0-5.tar.gz`). Click to sort. |
| **Mode** | Transfer mode: `Binary` or `ASCII`. Click to sort. |
| **Operation** | The FTP operation, e.g., `Upload` or `No Special`. Click to sort. |
| **Direction** | Transfer direction (e.g., `Regular`). Click to sort. |
| **Access Mode** | Access mode of the transfer (e.g., `Regular`). Click to sort. |
| **Completed** | Whether the transfer completed: `Yes` or `No`. Click to sort. |

**Example rows:**

| Domain | Date | Time | IP | Country | File Size | File Name | Operation | Completed |
|---|---|---|---|---|---|---|---|---|
| `w75.net` | Mon 5 Oct 2026 | 14:53:32 | `31.56.7.221` | 🇮🇹 IT | 114.52 MB | `/www/ojs-3.5.0-5.tar.gz` | Upload | Yes |
| `download.gopanel.org` | Wed 19 Aug 2026 | 16:54:55 | `197.46.97.246` | 🇪🇬 EG | 31.91 KB | `/www/home/go/language/en.php` | Upload | Yes |
| `masegypt.com.eg` | Tue 30 Jun 2026 | 17:35:14 | `197.46.85.3` | 🇪🇬 EG | 55.13 KB | `/www/include/function/function.php` | Upload | Yes |

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a domain, IP, filename, or organization.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Sort

Click any column header to sort by that column. The sorted view persists in the URL, so you can bookmark or share a specific sort order.

---

## Whois Lookup

Click an **IP** address in the list to open a Whois lookup for that IP. This is useful for investigating the origin of a transfer — see [Whois](Whois).
