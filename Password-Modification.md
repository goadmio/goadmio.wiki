# Password Modification

This page explains the **Password Modification** screen in the GoAdmio Admin Panel. It lets you change the password of a hosting account from the admin side, without needing the customer's current password.

Location: **Admin Panel → Accounts & Plans → Password Modification**

---

## Overview

The **Password Modification** page is the admin-side password reset tool for hosting accounts. Use it when:

- A customer has forgotten their User Panel password
- You need to reset an account password after a security incident
- You are provisioning an account and want to set a specific password
- A customer requests a password change during a support call

> **Note:** This page changes the **hosting account password** — used to log in to the User Panel and, depending on configuration, FTP and email. It is not the same as the [Change Admin Password](Change-Admin-Password) (panel admin) or [Change Root Password](Change-Root-Password) (server root). For individual email account passwords, see [Email Accounts](Email-Accounts).

---

## What the Page Shows

| Field | Description |
|---|---|
| **Account** | The hosting account whose password you want to change (search by domain or username) |
| **New Password** | The new password for the account |
| **Confirm Password** | Re-enter to confirm |
| **Notify Account Owner** | Whether to email the new password or a reset notice to the contact email |
| **Affected Services** | Which services will use the new password (panel, FTP, email — depending on configuration) |

> **Tip:** Use the built-in password generator for a strong password. Avoid reusing passwords across accounts.

---

## How to Change an Account Password

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Accounts & Plans → Password Modification**.
3. Select the account (search by domain or username).
4. Enter the **new password**, or click **Generate** for a strong one.
5. Re-enter the password to confirm.
6. Optionally enable **Notify Account Owner** to send the new password to the contact email.
7. Click **Save**.

The password is changed immediately. The customer can log in to the User Panel with the new password right away.

---

## Bulk Password Changes for Email Accounts

To change all email account passwords for a domain at once, use the CLI command:

```bash
/go/mailpwd domain.com newpassword