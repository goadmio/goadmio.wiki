# Country Whitelist

This page lists every country with a toggle that controls whether that country is **whitelisted** — exempt from GoAdmio's automatic IP-blocking protection.

Location: **Admin Panel → Security → Country Whitelist**  
Location (User Panel): **Security → Country Whitelist** (if enabled for the account)

---

## Overview

GoAdmio automatically blocks IPs that trigger abuse heuristics (excessive traffic, repeated failures, attack patterns). The **Country Whitelist** lets you exempt **entire countries** from those automatic blocks — so legitimate traffic from a trusted country is never blocked by the heuristics.

> **Warning:** Whitelisting a country disables automatic protection for **every IP in that country**. Enable it only when you have a specific reason to trust that country's traffic.

---

## What the Page Shows

The table lists every country with two columns:

| Column | Description |
|---|---|
| **Name** | The country name (click the header to sort alphabetically). |
| **Whitelist** | A toggle. **Checked** = the country is whitelisted (exempt from automatic blocks). **Unchecked** = automatic blocking applies normally (default). |

Click the **Whitelist** header to sort by whitelist status (descending).

**Example rows:**

| Name | Whitelist |
|---|---|
| Afghanistan | ☐ |
| Albania | ☐ |
| Algeria | ☐ |
| Andorra | ☐ |
| Australia | ☐ |

The footer shows how many records exist, e.g., *"Showing 20 of 195 records."*

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a country name.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Whitelist a Country

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Security → Country Whitelist**.
3. Find the country (use **Search** if needed).
4. In the **Whitelist** column, click the toggle to turn it **on**.

The change is saved immediately. Traffic from that country is now exempt from automatic IP blocks.

---

## Remove a Country from the Whitelist

1. Open **Security → Country Whitelist**.
2. Find the country.
3. In the **Whitelist** column, click the toggle to turn it **off**.

Automatic protection resumes for that country's IPs immediately.

> **Note:** The Country Whitelist only affects **automatic** blocks. Explicit manual blocks added via [IP Blocker](IP-Blocker) are **not** overridden — a manually blocked IP stays blocked even if its country is whitelisted.

---

## How It Works

When an IP triggers an automatic block heuristic:

1. GoAdmio determines the IP's **country** using a GeoIP database.
2. It checks this whitelist for that country.
3. If the country is **whitelisted** → the block is **skipped**.
4. If the country is **not whitelisted** → the block is **applied** as usual.

---

## When to Whitelist a Country

| Scenario | Whitelist? |
|---|---|
| Customers' office IPs are being auto-blocked | ✅ That country |
| A regional CDN or proxy serves legitimate users from one country | ✅ That country |
| A monitoring service or API provider operates from one country | ✅ That country |
| A business partner sends regular requests from one country | ✅ That country |
| The hosting provider's own infrastructure is in a specific country | ✅ That country |
| A country is a known source of attack traffic | ❌ Do **not** whitelist |

> **Tip:** Do not whitelist a country just because most customers are there. If that country also generates attack traffic, whitelisting it disables protection against that traffic too.

---

## GeoIP Accuracy

Country detection relies on a GeoIP database. Accuracy varies:

| Factor | Impact |
|---|---|
| **VPN / proxy** | The IP's detected country may not match the user's real location |
| **Mobile networks** | IPs may be registered to a different country than the user |
| **Cloud providers** | IP ranges may be assigned to a country different from the workload's location |
| **Stale database** | New IP allocations may be misclassified |

> **Tip:** If the whitelist does not behave as expected, verify the IP's detected country with a GeoIP lookup tool. If the database is stale, update it.

---

## Related

- [IP Blocker](IP-Blocker) — manual IP blocking
- [Bot Blocker](Bot-Blocker) — block bad bots
- [Bot Manager](Bot-Manager) — manage bot rules
- [DDoS Attack](DDoS-Attack) — DDoS investigation tools
- [Command Reference](Command-Reference)