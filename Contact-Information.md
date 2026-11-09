# Contact Information

This page explains the **Contact Information** screen in GoAdmio. It lets you set or update the contact details — **Name**, **Mobile**, and **Email** — associated with a hosting account, so the panel and server can reach the account owner with important notices.

Location: **Admin Panel → Domains → Contact Information**  
Location (User Panel): **Domains → Contact Information**

---

## Overview

The **Contact Information** page stores the account owner's contact details. GoAdmio uses these details for:

- Account and expiry notifications
- Password recovery and security alerts
- Server notices (e.g., quota warnings, service issues)

Keeping this information current ensures the account owner actually receives critical messages.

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
| **Name** | The account owner's full name. | Required. |
| **Mobile** | The account owner's mobile number. | Required. Must start with `+` followed by at least 9 digits (e.g., `+20100000000`). |
| **Email** | The account owner's contact email. | Required. Must be a valid email address. |

> **Note:** The **Email** field is pre-filled with the account's current contact email (e.g., `info@emamazoz.com`). Change it if needed.

---

## Update Contact Information

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Domains → Contact Information**.
3. Update the **Name**, **Mobile**, and **Email** fields.
4. Click **Save Changes**.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Domains → Contact Information**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## Field Notes

### Name
The account owner's full name. Used in notifications and to identify the account owner in the panel.

### Mobile
The account owner's mobile number, in international format: `+` followed by at least 9 digits (e.g., `+20100000000`, `+14155552671`). Used for urgent alerts where SMS is configured — see [Notification Settings](Notification-Settings).

### Email
The primary contact email for the account. This is where account notices, expiry warnings, and security alerts are sent.

> **Tip:** Prefer an **external** email provider (not hosted on this server) so that you can still receive alerts if the server or its mail service is down.

---

## Contact Information vs. Customer Profile

GoAdmio stores contact details in two related places:

| Location | Page | Purpose |
|---|---|---|
| **Per-account contact** | **Contact Information** (this page) | The account's operational contact — used for panel and server notices. |
| **Customer profile** | [Web Hosting Customers](Web-Hosting-Customers) → Edit | The billing/renewal contact, including **expiry date** and **description**. |

> **Note:** Both can be updated independently. The **Contact Information** page is about *reaching the account owner*; the **Customer Profile** is about *managing the hosting customer relationship* (renewals, notes, expiry).

---

## Related

- [Web Hosting Customers](Web-Hosting-Customers) — customer profiles and expiry dates
- [Notification Settings](Notification-Settings) — where notifications are sent
- [Password Modification](Password-Modification) — account password
- [Modify Account](Modify-Account) — account settings and limits
- [Command Reference](Command-Reference)

---

*Need to script contact updates? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*