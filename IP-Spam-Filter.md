# IP Spam Filter

This page blocks incoming mail from a specific IP address for a domain. It is a manual blacklist: you enter an IPv4 address, choose the domain, and click **Block**. Blocked IPs appear in the list below and can be removed from there.

Location: **Admin Panel → Email → IP Spam Filter**  
Location (User Panel): **Email → IP Spam Filter**

---

## Overview

Use **IP Spam Filter** when you know the source IP of spam and want to reject its mail for a specific domain. The block applies only to the selected domain.

The **Spam Filters** dropdown at the top links to **Email Content Filtering**, which blocks based on message content instead of IP.

> **Note:** This is a manual, per-IP block. For broader filtering, use [Email Content Filtering](Email-Content-Filtering) or the [Bot Blocker](Bot-Blocker).

---

## Block an IP

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Email → IP Spam Filter**.
3. From the **Domain** dropdown, select the domain the block applies to.
4. In **IP**, enter a valid IPv4 address (e.g., `192.168.1.1`).
5. Click **Block**.

The IP is added to the **Current Junk IP Addresses** list below.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Domain** | The domain the block applies to. | Select from the dropdown. |
| **IP** | The IPv4 address to block. | Must be a valid IPv4 (e.g., `192.168.1.1`). Required. |

---

## Current Junk IP Addresses

Below the form, the list shows every blocked IP:

| Column | Description |
|---|---|
| **IP** | The blocked IPv4 address. |
| **Domain** | The domain the block applies to. |
| **Country** | The country associated with the IP (where available). |
| **Created Date** | When the IP was blocked. |
| **Actions** | Remove the block (if available). |

The footer shows how many records exist, e.g., *"Showing 0 of 0 records."*

---

## Search

Use the **Search** box at the top of the list:

1. Type part of an IP, domain, or country.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Related

- [Email Content Filtering](Email-Content-Filtering) — block by message content
- [Bot Blocker](Bot-Blocker) — block bad bots
- [IP Blocker](IP-Blocker) — block IPs from web access
- [Spammers](Spammers) — identify spamming accounts
- [Outgoing Email Sending Limits](Outgoing-Email-Limits)
- [Command Reference](Command-Reference)