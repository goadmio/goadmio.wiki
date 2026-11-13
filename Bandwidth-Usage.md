# Bandwidth Usage

This page shows **bandwidth consumption per domain** — the HTTP and FTP traffic each hosted domain has generated, the total, and the geographic breakdown of where the traffic came from. It is a per-domain view, unlike [Show Accounts Over Quota](Show-Accounts-Over-Quota), which shows only the accounts that have exceeded a quota.

Location: **Admin Panel → Metrics → Bandwidth Usage**

---

## Overview

The **Bandwidth Usage** page reports how much data each hosted domain has transferred. It breaks the total into two directions:

- **HTTP** — web traffic — pages, images, downloads served by the web server.
- **FTP** — file transfers — uploads and downloads over FTP / FTPS.

The page also shows **where the traffic came from** — a geographic breakdown by country, for both bandwidth and visitor count.

Use this page to:

- **Identify bandwidth-heavy domains** — which site is consuming the most data.
- **Plan capacity** — see which sites are growing and by how much.
- **Check for unexpected traffic** — a sudden spike on a domain may indicate abuse, a hotlinked file, or a compromised site.
- **Provide per-domain billing** — some hosts bill customers by bandwidth; this page is the source of that number.
- **Troubleshoot slow performance** — if a site is near its bandwidth limit, the web server may be throttling it.

> **Note:** This page shows **totals for the current accounting period**. The period is set by the server's bandwidth rotation (typically monthly). To see the exact boundaries, check the server's configuration or the individual account's page in [Modify Account](Modify-Account).

---

## What the Page Shows

### Header

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Metrics » Bandwidth Usage` — links back to the Metrics section. |
| **Title** | **Bandwidth Usage** with the bandwidth icon. |
| **Help link** | The `?` in the title opens `https://www.goadmio.com/docs/Bandwidth-Usage`. |
| **Refresh button** | Re-reads the current usage figures from disk — see *Refreshing the figures* below. |

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `bandwidth.php`) |
| **Clear the field** | Restores the full list |

The search matches against the **Domain** column.

### Bandwidth table

| Column | Description |
|---|---|
| **#** | Row number — the row's position in the sorted list. |
| **Domain** | The hosted domain the row represents. |
| **HTTP** | Bandwidth used by **web traffic** — pages, images, downloads served over HTTP/HTTPS. |
| **FTP** | Bandwidth used by **file transfers** — uploads and downloads over FTP / FTPS. |
| **Total** | HTTP + FTP combined. This is the number to compare against the account's quota. |
| **Bandwidth By Country** | The distribution of the domain's bandwidth across countries — a small map or bar list, depending on the panel build. |
| **Visitors By Country** | The distribution of the domain's **visitor count** across countries. |

**Example rows (on a fresh server):**

| # | Domain | HTTP | FTP | Total | Bandwidth By Country | Visitors By Country |
|---|---|---|---|---|---|---|
| 1 | `download.goadmio.com` | 0 B | 0 B | 0 B | — | — |
| 2 | `gbp.ae` | 0 B | 0 B | 0 B | — | — |
| 3 | `goadmio.com` | 0 B | 0 B | 0 B | — | — |
| 4 | `goadmio.net` | 0 B | 0 B | 0 B | — | — |

> **Note:** On a fresh server with no traffic, every row shows `0 B` and the two country columns are empty. The country columns populate once the server has recorded enough traffic to compute the geographic distribution — see *Why the country columns are empty* below.

### Footer

The footer shows:

```
Showing 4 of 4 records.
```

If the server hosts more domains than fit on one page, pagination controls appear.

---

## Reading the Numbers

| Column | What it tells you |
|---|---|
| **HTTP** | The bulk of most sites' traffic — every page, image, script, and download served by the web server |
| **FTP** | Usually much smaller than HTTP, unless the site uses FTP heavily (large uploads, backups) |
| **Total** | The number to compare against the account's **monthly bandwidth quota** — see [Modify Account](Modify-Account) |
| **Bandwidth By Country** | Where the **bytes** went — useful for spotting abusive traffic from a single region |
| **Visitors By Country** | Where the **visitors** are — useful for understanding the site's audience |

> **Tip:** A domain with **high bandwidth but low visitors** may be serving large files (video, downloads, backups). A domain with **high visitors but low bandwidth** may be serving lightweight pages. Neither is inherently a problem — the ratio just tells you what kind of traffic the site generates.

---

## Refreshing the figures

Click **Refresh** in the page header.

| What it does | Why use it |
|---|---|
| Re-reads the current usage from the server's bandwidth accounting files | The page is a **snapshot** — it does not update live |

> **Note:** The **Refresh** button reloads the page with fresh data. Without clicking it, the figures you see are what the server had when you first loaded the page — they may be minutes or hours old.

---

## Why the country columns are empty

The **Bandwidth By Country** and **Visitors By Country** columns need **enough traffic to compute a meaningful distribution**. On a fresh server — or a domain with very little traffic — the columns stay empty.

| Situation | What you see |
|---|---|
| **No traffic yet** | Both country columns empty |
| **Very little traffic** | Country columns empty or showing a single country |
| **Meaningful traffic** | Country columns populate with a distribution |

This is expected behaviour — the panel does not display a country breakdown until the data is statistically useful.

> **Tip:** If you need to verify that traffic is being recorded at all, check the **HTTP** and **FTP** columns — even `0 B` on a fresh server confirms the accounting is running.

---

## Relationship to Other Metrics Pages

| Page | Relationship |
|---|---|
| **Bandwidth Usage** (this page) | Per-domain bandwidth for **every** hosted domain |
| **[Show Accounts Over Quota](Show-Accounts-Over-Quota)** | A **filtered** view — shows only accounts that have **exceeded** a quota |
| **[List Accounts](List-Accounts)** | The full account list with current disk and bandwidth usage per account |
| **[Modify Account](Modify-Account)** | Change an account's **bandwidth limit** — the number this page's Total is compared against |

A typical workflow:

1. Open **Bandwidth Usage** to see per-domain consumption.
2. If a domain is near its limit, check [Modify Account](Modify-Account) — the limit may need raising, or the customer may need to reduce traffic.
3. If a domain has already **exceeded** its limit, it appears on [Show Accounts Over Quota](Show-Accounts-Over-Quota).

---

## Troubleshooting

### All rows show `0 B`

- The server is **fresh** — no traffic has been recorded yet.
- **Bandwidth accounting is not enabled** — check the server configuration in [Basic GoAdmio Setup](Basic-GoAdmio-Setup).
- **The accounting period was just reset** — the figures reset to zero at the start of each accounting period.

### A domain shows `0 B` but its site is clearly serving traffic

- The domain may not be included in the bandwidth accounting — check its configuration in [List Accounts](List-Accounts) or [Modify Account](Modify-Account).
- The domain may be served from a different server or account — check [Create Subdomain](Create-Subdomain) and [Addon Domains](Addon-Domains).
- The accounting data may not have been refreshed — click **Refresh**.

### The country columns stay empty even with traffic

- The traffic volume may be too low for a meaningful geographic distribution — see *Why the country columns are empty* above.
- The GeoIP database may not be installed — check with your panel maintainer.

### A domain has much higher usage than expected

- The site may be serving large files (downloads, video) — check the site's content via [File Manager](File-Manager).
- The site may be **hotlinked** — another site is embedding its files — check the web server logs via [Terminal](Terminal).
- The site may be **under attack** — a DDoS or bot flood inflates bandwidth — see [DDoS Attack](DDoS-Attack) and [Bot Blocker](Bot-Blocker).
- The site may be **compromised** and serving spam or malware — see [ClamAV Antivirus](ClamAV-Antivirus).

### The figures don't match the customer's expectations

- Confirm the **accounting period** — the customer may be comparing against a different month.
- Confirm the **account's quota** — see [Modify Account](Modify-Account) — the customer may be looking at the wrong number.
- The panel counts **both directions** of traffic (in and out) in some configurations — confirm with the panel maintainer whether HTTP and FTP are inbound, outbound, or both.

---

## Related Pages

| Page | Why |
|---|---|
| [Show Accounts Over Quota](Show-Accounts-Over-Quota) | The filtered view — accounts that have exceeded a quota |
| [List Accounts](List-Accounts) | The full account list with usage per account |
| [Modify Account](Modify-Account) | Change an account's bandwidth limit |
| [Add/Modify Packages](Add-Modify-Packages) | Change the bandwidth limit for every account on a package |
| [File Manager](File-Manager) | Inspect files that may be generating unexpected traffic |
| [Terminal](Terminal) | Inspect web server logs to identify traffic sources |
| [DDoS Attack](DDoS-Attack) | Diagnose and block attack traffic |
| [Bot Blocker](Bot-Blocker) | Block known bots that inflate bandwidth |
| [ClamAV Antivirus](ClamAV-Antivirus) | Scan the site for malware that may be generating traffic |
| [Basic GoAdmio Setup](Basic-GoAdmio-Setup) | Confirm that bandwidth accounting is enabled |
| [Server Information](Server-Information) | Check the server's overall traffic and capacity |
| [View Bandwidth Usage](View-Bandwidth-Usage) | The previous name for this page — see *Note* below |

---

## Notes

- **Per-domain view** — every hosted domain appears here, not just the ones over quota.
- **HTTP + FTP** — the total is the sum of web and file-transfer traffic.
- **The page is a snapshot** — click **Refresh** to re-read the figures.
- **Country columns stay empty** until there is enough traffic to compute a distribution.
- **`0 B` on a fresh server is normal** — no traffic has been recorded yet.
- **The accounting period resets periodically** — figures drop to zero at the start of each period.
- **This page does not change anything** — it is read-only. To raise a limit, use [Modify Account](Modify-Account).
- **A domain with high bandwidth and low visitors** may be serving large files or be under attack — see *Troubleshooting*.
- **The page was previously labelled `View Bandwidth Usage`** in the docs — the panel now shows **`Bandwidth Usage`**. Both refer to the same page.
- **The action button issues a request** to `bandwidth.php?Action=Refresh` — same page, reloaded with fresh data.

---

**Last updated:** 2026-11-14