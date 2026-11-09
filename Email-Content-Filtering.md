# Email Content Filtering

This page lets you block incoming email based on keywords found in the message **header** or **body**. When a message matches a filter, it is rejected for the domain.

Location: **Admin Panel → Email → Email Content Filtering**  
Location (User Panel): **Email → Email Content Filtering**

---

## Overview

**Email Content Filtering** is a keyword‑based spam filter. You define a **Type** (Header or Body) and a **Keyword**. Any incoming message that contains the keyword in the chosen part of the message is blocked.

The **Spam Filters** dropdown at the top links to **IP Spam Filter**, which blocks by sender IP address instead.

> **Note:** This is a manual, keyword‑based block. For IP‑based blocking, use [IP Spam Filter](IP-Spam-Filter).

---

## Add a Filter

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Email → Email Content Filtering**.
3. From the **Type** dropdown, select **Header** or **Body**.
4. In **Keyword**, enter the word or phrase to block (e.g., `viagra`, `casino`, `unsubscribe`).
5. Click **Add Filter**.

The filter is added to the list below.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Type** | Where to look for the keyword: **Header** or **Body**. | Required. |
| **Keyword** | The word or phrase to match. | Required. |

> **Tip:** Header filtering matches against the message headers (From, Subject, etc.). Body filtering matches against the message content.

---

## Existing Filters

Below the form, the table lists all active filters:

| Column | Description |
|---|---|
| **Type** | **Header** or **Body**. |
| **Keyword** | The blocked word or phrase. |
| **Actions** | Remove the filter (if available). |

The footer shows how many filters exist, e.g., *"Showing 0 of 0 records."*

---

## Search

Use the **Search** box at the top of the list:

1. Type part of a keyword or type.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Related

- [IP Spam Filter](IP-Spam-Filter) — block by sender IP
- [Spammers](Spammers) — identify spamming accounts
- [Outgoing Email Sending Limits](Outgoing-Email-Limits)
- [Command Reference](Command-Reference)