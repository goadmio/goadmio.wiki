# View Bandwidth Usage

This page shows the **bandwidth consumed** by each domain on the server — split by protocol (HTTP and FTP) — along with a geographic breakdown of traffic and visitors. Use it to see which sites are using the most bandwidth, spot unusual traffic patterns, and identify domains approaching their monthly limits.

Location: **Admin Panel → Metrics → View Bandwidth Usage**  
Location (User Panel): **Metrics → View Bandwidth Usage**

---

## Overview

**View Bandwidth Usage** gives a per-domain breakdown of bandwidth consumed. For each domain it shows:

- **HTTP bandwidth** — traffic served by the web server
- **FTP bandwidth** — traffic from FTP transfers
- **Total bandwidth** — the sum of both
- **Bandwidth By Country** — geographic distribution of traffic
- **Visitors By Country** — geographic distribution of visitors

Use this page to:

- Monitor bandwidth usage against package limits
- Identify high-traffic domains
- Spot unexpected traffic from a region
- Verify whether a recent deployment or campaign caused a spike

> **Note:** This page shows the **current accounting period**. Bandwidth resets at the start of each month. For historical data, use [View Bandwidth Usage](View-Bandwidth-Usage) at different times or check your server's logs.

---

## What the Page Shows

The table lists every domain on the server with:

| Column | Description |
|---|---|
| **#** | Row number on the page. |
| **Domain** | The domain name. |
| **HTTP** | Bandwidth used by HTTP traffic (e.g., `1.2 GB`, `0 B`). |
| **FTP** | Bandwidth used by FTP traffic (e.g., `500 MB`, `0 B`). |
| **Total** | Total bandwidth used (HTTP + FTP). |
| **Bandwidth By Country** | Geographic breakdown of bandwidth usage (shown as a list or chart, depending on your version). |
| **Visitors By Country** | Geographic breakdown of visitors. |

**Example rows (when traffic is recorded):**

| Domain | HTTP | FTP | Total |
|---|---|---|---|
| `example.com` | 1.2 GB | 500 MB | 1.7 GB |
| `blog.example.com` | 850 MB | 0 B | 850 MB |

> **Note:** When all values show `0 B`, it means no bandwidth has been recorded for that domain in the current accounting period — for example, a newly created account, a dormant site, or a site behind a CDN that does not forward logs to the server.

The footer shows how many records exist, e.g., *"Showing 16 of 16 records."*

---

## Refresh

Click **Refresh** at the top of the page to re-read the latest bandwidth data from the server. Use this after a traffic-heavy event (deployment, campaign, media coverage) to see updated numbers.

> **Tip:** Bandwidth is usually calculated by the web server and FTP server from their access logs. If the numbers look stale, click **Refresh** — or check [Apache Status](Apache-Status) and [Service Status](Service-Status) to confirm the servers are running.

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a domain name.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Understanding the Numbers

| Unit | Meaning |
|---|---|
| **0 B** | No bandwidth used in the current period. |
| **KB / MB / GB** | Bandwidth used, in kilobytes, megabytes, or gigabytes. |

> **Tip:** HTTP bandwidth reflects **all** requests to the site — pages, images, CSS, JS, downloads, and API calls. FTP bandwidth reflects file transfers over FTP. If a site is heavily cached by a CDN (e.g., Cloudflare), much of its traffic may not reach the server — so the numbers here may be **lower** than the CDN's reported usage.

---

## What to Do with Bandwidth Data

- **Compare against package limits** — see [Add/Modify Packages](Add-Modify-Packages) and [Modify Account](Modify-Account) for the account's **Monthly Bandwidth** limit.
- **Find over-quota accounts** — see [Show Accounts Over Quota](Accounts-Over-Quota).
- **Investigate spikes** — a sudden jump may indicate a traffic surge, a misbehaving bot, or a large file being repeatedly downloaded. Check [Bot Manager](Bot-Manager) and [Apache Status](Apache-Status).
- **Consider a CDN** — offloading static assets to a CDN reduces server bandwidth — see [Cloudflare Proxy](Cloudflare-Proxy).
- **Plan upgrades** — if a domain is consistently near its limit, raise the account's bandwidth or move it to a higher package.

---

## Limitations

| Limitation | Notes |
|---|---|
| **Current period only** | Bandwidth resets at the start of each accounting period. For history, review logs or export data. |
| **Does not include CDN traffic** | If the site is fronted by Cloudflare or another CDN, the server only sees origin traffic. |
| **Requires log rotation** | Bandwidth is calculated from web/FTP logs. If log rotation or log retention deletes data early, the calculation may be incomplete. |
| **Does not include email** | Email bandwidth is not counted in HTTP/FTP totals. |

> **Tip:** For a complete picture of a domain's traffic, combine this page with the **CDN provider's** analytics (Cloudflare, etc.) and the **Apache access logs** (see [Apache Status](Apache-Status)).

---

## Related

- [Show Accounts Over Quota](Accounts-Over-Quota) — identify accounts exceeding limits
- [List Accounts](List-Accounts) — full account overview with usage
- [Modify Account](Modify-Account) — adjust bandwidth limits
- [Add/Modify Packages](Add-Modify-Packages) — bandwidth limits per package
- [Cloudflare Proxy](Cloudflare-Proxy) — offload traffic to a CDN
- [Apache Status](Apache-Status) — real-time web server usage
- [Bot Manager](Bot-Manager) — identify and block heavy bots
- [Command Reference](Command-Reference)

---

*Need to script bandwidth checks? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*