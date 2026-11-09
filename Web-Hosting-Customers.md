# Web Hosting Customers

This page explains the **Web Hosting Customers** screen in the GoAdmio Admin Panel. It lists every hosting account on the server along with the customer's contact details and **expiry dates** for both hosting and domain. Clicking a domain opens the **Customer Profile** editor, where you can update the customer's details and expiry date.

Location: **Admin Panel → Accounts & Plans → Web Hosting Customers**  
Location (Editor): **Admin Panel → Accounts & Plans → Web Hosting Customers → Edit**

---

## Overview

**Web Hosting Customers** is a consolidated view of all hosting accounts and their owners. Unlike [List Accounts](List-Accounts), which focuses on resources and usage, this page focuses on **customer contact information** and **expiration dates** — making it the go-to page for renewal management.

On this page you can:

- See every hosted domain and its owner's **name** and **email**
- Check when **hosting** expires for each account
- Check when the **domain** expires (where tracked)
- Open an account to **edit** its customer profile and expiry details
- **Search** for a customer or domain
- Run the **Domain Expiry Date Checker** to refresh domain expiry data

> **Tip:** Use this page to spot accounts expiring soon and contact customers before renewal lapses. The **days remaining** in parentheses makes it easy to prioritize.

---

## What the Page Shows

| Column | Description |
|---|---|
| **Domain** | The account's primary domain. Clicking it opens the **Customer Profile** editor. |
| **Name** | The customer's full name (optional — often blank). |
| **Email** | The customer's contact email. |
| **Hosting Expires On** | When the **hosting account** expires, e.g., `Fri 1 Jan 2027 (53 Days)`. |
| **Domain Expires On** | When the **domain registration** expires (where known), e.g., `Sat 27 Mar 2027 (138 Days)`. |
| **Edit** | Opens the **Customer Profile** editor for that account. |

**Example rows:**

| Domain | Name | Email | Hosting Expires On | Domain Expires On |
|---|---|---|---|---|
| `bedorandsheroq.net` | — | `info@bedorandsheroq.net` | Fri 1 Jan 2027 (53 Days) | — |
| `emamazoz.com` | — | `info@emamazoz.com` | Thu 16 Sep 2027 (310 Days) | Sat 27 Mar 2027 (138 Days) |
| `gopanel.org` | Khaled Mamdouh | `info@gopanel.org` | Sun 31 Mar 2030 (1238 Days) | — |
| `vbzoom.com` | — | `info@vbzoom.com` | Wed 27 Oct 2027 (351 Days) | Tue 20 Jul 2027 (252 Days) |

> **Note:** The **Domain Expires On** column may be blank if the domain's expiry is not tracked or the domain is managed externally. Use **Domain Expiry Date Checker** to refresh domain expiry data.

---

## Search for a Customer

Use the **Search** box at the top of the page:

1. Type part of a domain, name, or email.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Refresh Domain Expiry Data

Click **Domain Expiry Date Checker** to refresh the domain expiration dates from the domain registrar (where supported).

> **Tip:** Run this periodically to keep the **Domain Expires On** column accurate. It requires the relevant domain registrar API to be configured — see [Domain API](Domain-API).

---

## Sorting

Click any column header to sort:

| Header | Sorts by |
|---|---|
| **Domain** | Domain name |
| **Name** | Customer name |
| **Email** | Customer email |
| **Hosting Expires On** | Hosting expiry date |
| **Domain Expires On** | Domain expiry date |

---

## Edit a Customer Profile

Click the domain name, or click **Edit** on the right of the row, to open the **Customer Profile** editor for that account.

### What the editor is for

The **Customer Profile** editor stores per-account contact and expiry information. It is linked to a single hosting account (via **SiteID**) and is reached from the Web Hosting Customers list.

On this editor you can:

- View the account's **Domain** (read-only)
- Set the customer's **Name**, **Mobile**, and **Email**
- Set the **Expires On** date for the hosting account
- Add a free-text **Description** (notes)
- Save the changes with **Save Changes**

> **Tip:** This editor records *customer* details — it does **not** change resource limits or the account's PHP version. For those, use [Modify Account](Modify-Account).

### Form Fields

| Field | Description | Notes |
|---|---|---|
| **Domain** | The account's primary domain. | Read-only — cannot be changed here. Use [Change Primary Domain](Change-Primary-Domain). |
| **Name** | The customer's full name. | Optional. |
| **Mobile** | The customer's mobile number. | Optional. |
| **Email** | The customer's contact email. | Used for notifications. |
| **Expires On** | The hosting account's expiry date (format `MM/DD/YYYY`, e.g., `01/01/2027`). | Required. |
| **Description** | Free-text notes about the customer or account. | Optional, multi-line. |

### How to Edit and Save

1. Change any of **Name**, **Mobile**, **Email**, **Expires On**, or **Description**.
2. Click **Save Changes**.

The customer profile is updated immediately. The new expiry date appears on the [Web Hosting Customers](Web-Hosting-Customers) list.

> **Note:** The **Domain** field is read-only. To change the account's primary domain, use [Change Primary Domain](Change-Primary-Domain).

---

## Expiry Behavior

The **Expires On** date controls when the hosting account is considered expired. Depending on your configuration, GoAdmio may:

- Flag the account as expiring soon
- Notify the customer by email
- Suspend the account after expiry — see [Suspend Account](Suspend-Account)

> **Warning:** Setting the **Expires On** date in the past may immediately flag or suspend the account. Update it to a future date before saving if you are renewing.

---

## Field Notes

### Name
Optional. Useful for identifying the customer on the [Web Hosting Customers](Web-Hosting-Customers) list and in notifications.

### Mobile
Optional. Store the customer's mobile number for contact and (where SMS is configured) alerts.

### Email
Used for account notifications and password recovery. Keep it valid — an unreachable address means missed notices.

### Expires On
The hosting expiry date in `MM/DD/YYYY` format. Ensure your server's date/locale settings match your intended format — see [Server Time](Server-Time).

### Description
Free-text notes — e.g., payment terms, support history, or renewal reminders. Not shown to the customer.

---

## Related

- [List Accounts](List-Accounts) — resource usage and account overview
- [Modify Account](Modify-Account) — change account settings and limits
- [Create Account](Create-Account) — create a new hosting account
- [Suspend Account](Suspend-Account) — suspend expired or unpaid accounts
- [Change Primary Domain](Change-Primary-Domain) — change the account's primary domain
- [Domain API](Domain-API) — configure registrar APIs for domain expiry checks
- [Server Time](Server-Time) — verify date format and locale
- [Command Reference](Command-Reference)

---

*Need to script customer or expiry checks? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*