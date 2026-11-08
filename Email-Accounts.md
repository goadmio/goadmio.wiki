# Email Accounts

This page explains the **Email Accounts** screen in GoAdmio. It is the central place to create, manage, and delete email addresses for domains hosted on the server.

Location: **Admin Panel → Email → Email Accounts**  
Location (User Panel): **Email → Email Accounts**

---

## Overview

GoAdmio uses **Postfix** (SMTP) and **Dovecot** (IMAP/POP3) to provide full email hosting [citation:2]. The **Email Accounts** page lets you create mailboxes, set passwords and quotas, and manage the email addresses that belong to a domain.

Each email account in GoAdmio is a full mailbox with:
- An address (e.g., `info@example.com`)
- A password
- A mailbox quota
- Access via IMAP, POP3, and SMTP
- Access via webmail (Roundcube, SnappyMail, etc.)

> **Note:** Email hosting requires that the server's mail services (Postfix and Dovecot) are running and that the domain's MX records point to the server. See [Service Status](Service-Status) and [DNS Manager](DNS-Manager).

---

## What the Page Shows

| Column | Description |
|---|---|
| **Email Address** | The full email address (e.g., `info@example.com`) |
| **Domain** | The domain the address belongs to |
| **Quota** | The mailbox storage limit |
| **Used** | Current storage used by the mailbox |
| **Status** | Active or suspended |
| **Actions** | Change password, change quota, delete, access webmail |

---

## How to Create an Email Account

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Email → Email Accounts**.
3. Select the **domain** for the new address.
4. Enter the **username** (the part before `@`) and the full address will be shown.
5. Set a **password** (or use the generator).
6. Set a **quota** (or leave as unlimited/default).
7. Click **Create**.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Email → Email Accounts**.
3. Follow the same steps.

### Via CLI

Create an email address from the command line:

```bash
/go/mail info@gpanel.org mypassword