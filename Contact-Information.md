# Contact Information

This page explains the **Contact Information** screen in GoAdmio. It lets you set or update the contact details — **Name**, **Mobile**, and **Email** — associated with your hosting account, so the panel and server can reach you with important notices.

Location (User Panel): **Domains → Contact Information**

> **Note:** This is a **User Panel** feature and is **always enabled** for every hosting account. It does not appear in the Admin Panel.

---

## Overview

The **Contact Information** page stores your contact details. GoAdmio uses these details for:

- Account and expiry notifications
- Password recovery and security alerts
- Server notices (e.g., quota warnings, service issues)

Keeping this information current ensures you actually receive critical messages.

> **Important:** The page warns: *"You may use an email address on a domain that this server hosts. However, we do not recommend this, because you may fail to receive messages when the server encounters problems. For example, if your mailbox exceeds its quota, you will not receive any new email, including notices."*

---

## Why Use an External Email

Using an email address **on the same server** (e.g., `info@yourdomain.com` hosted here) is convenient, but risky:

- If the server has a problem, or the mailbox is over quota, **you won't receive notices** — including the notices telling you something is wrong
- If the domain's DNS or mail service fails, you lose the channel you'd use to be alerted

> **Tip:** Use an **external** email address (e.g., a Gmail, Outlook, or another provider's address) for contact information. That way, if the server has an issue, you can still receive alerts about it.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Name** | Your full name. | Required. |
| **Mobile** | Your mobile number. | Required. Must start with `+` followed by at least 9 digits (e.g., `+20100000000`). |
| **Email** | Your contact email. | Required. Must be a valid email address. |

> **Note:** The **Email** field is pre-filled with the account's current contact email (e.g., `info@emamazoz.com`). Change it if needed.

---

## Update Contact Information

1. Log in to the **User Panel**.
2. Navigate to **Domains → Contact Information**.
3. Update the **Name**, **Mobile**, and **Email** fields.
4. Click **Save Changes**.

---

## Field Notes

### Name
Your full name. Used in notifications and to identify you in the panel.

### Mobile
Your mobile number, in international format: `+` followed by at least 9 digits (e.g., `+20100000000`, `+14155552671`). Used for urgent alerts where SMS is configured.

### Email
The primary contact email for your account. This is where account notices, expiry warnings, and security alerts are sent.

> **Tip:** Prefer an **external** email provider (not hosted on this server) so that you can still receive alerts if the server or its mail service is down.

---

## Contact Information vs. Customer Profile

GoAdmio stores contact details in two related places:

| Location | Page | Purpose |
|---|---|---|
| **Per-account contact** | **Contact Information** (this page, User Panel) | Your operational contact — used for panel and server notices. |
| **Customer profile** | [Web Hosting Customers](Web-Hosting-Customers) → Edit (Admin Panel) | The billing/renewal contact, including **expiry date** and **description**. |

> **Note:** Both can be updated independently. The **Contact Information** page is about *reaching you*; the **Customer Profile** (managed by the admin) is about *the hosting customer relationship* (renewals, notes, expiry).

---

## Related

- [Web Hosting Customers](Web-Hosting-Customers) — customer profiles and expiry dates (Admin Panel)
- [Password Modification](Password-Modification) — account password
- [Command Reference](Command-Reference)

---

*Need to script contact updates? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*