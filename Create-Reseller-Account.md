# Create Reseller Account

This page explains how to create and manage **reseller accounts** in GoAdmio. A reseller is a panel user who can create and manage their own hosting accounts, within the disk space and account-creation limits you assign.

Location: **Admin Panel → Resellers → Create Reseller Account**

---

## Overview

A **reseller** is an intermediate user between the server administrator and hosting accounts. You give the reseller a **username**, a **password**, and a **quota** — disk space and a maximum number of accounts they may create. The reseller can then log in and create hosting accounts within those limits, without needing access to the full admin panel.

Use resellers when you want to:

- Delegate account creation to a sub-provider or reseller
- Give a business partner their own account-creation quota
- Separate customer groups under different reseller owners

> **Note:** The **root** reseller is always present (it is the main admin account). Additional resellers are added from this page. See **Existing Resellers** below.

---

## Create a Reseller Account

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Resellers → Create Reseller Account**.
3. Fill in the form:
   - **Username** — the reseller's login name.
   - **Password** — the reseller's password.
   - **Email** — the reseller's contact email. Required.
   - **Reseller Disk Space** — total disk space allocated to the reseller (e.g., `10240` for 10 GB, in MB — match your panel's unit).
   - **Account Creation Limits** — how many hosting accounts the reseller may create.
4. Click **Create**.

The reseller is created and appears in the list below the form.

> **Tip:** Give the reseller its own **email address** that is not hosted on the same server, so the reseller can still receive notices if the server has a problem. See [Contact Information](Contact-Information).

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Username** | The reseller's login name. | Must be unique. |
| **Password** | The reseller's password. | Set a strong password — the reseller can create accounts. |
| **Email** | The reseller's contact email. | Required. Used for notices. |
| **Reseller Disk Space** | Total disk space the reseller may allocate across all accounts they create. | A number in MB (match your panel's unit). |
| **Account Creation Limits** | Maximum number of hosting accounts the reseller may create. | A number. |

> **Warning:** **Reseller Disk Space** is the total quota the reseller can distribute. If a reseller's accounts together exceed this, further account creation will be blocked. Plan the quota to match the sum of the packages the reseller will offer.

---

## Existing Resellers

Below the form, a table lists all resellers on the server:

| Column | Description |
|---|---|
| **Username** | The reseller's login name. Click to sort. |
| **Reseller Accounts** | How many hosting accounts the reseller has created (or is allowed). Click to sort. |
| **Actions** | **Edit** or **Delete** the reseller. |

**Default entry:**

| Username | Reseller Accounts |
|---|---|
| `root` | `0` |

> **Note:** The **root** entry is the built-in primary reseller (the server administrator). Its account count shows the accounts owned directly by the admin. You can **Edit** or **Delete** it, but be careful — removing or altering `root` can lock you out of reseller-level management.

The footer shows how many resellers exist, e.g., *"Showing 1 of 1 records."*

---

## Search for a Reseller

Use the **Search** box at the top of the list:

1. Type part of a reseller username.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Edit a Reseller

1. Locate the reseller in the table.
2. Click **Edit** on the right.
3. Update the reseller's details (username, email, disk space, account limit — password if offered).
4. Save the changes.

> **Tip:** Use Edit to raise a reseller's disk space or account limit as their business grows.

---

## Delete a Reseller

1. Locate the reseller in the table.
2. Click **Delete**.
3. Confirm if prompted.

> **Warning:** Deleting a reseller does **not** necessarily delete the hosting accounts they created — those accounts may still exist on the server. Review and reassign or terminate them first. See [Terminate Accounts](Terminate-Accounts) and [Change Owner](Change-Owner).

---

## After Creating

- **Share credentials:** Provide the reseller with their panel URL, **username**, and **password**.
- **Assign packages:** Ensure the packages the reseller will offer are available. See [Add/Modify Packages](Add-Modify-Packages).
- **Communicate limits:** Tell the reseller their **disk space** and **account creation limit** so they plan within them.
- **Verify access:** Log in as the reseller (or test from a separate session) to confirm they can create accounts.

---

## Reseller vs. Hosting Account

| Feature | Reseller | Hosting Account |
|---|---|---|
| **Can create accounts** | ✅ Yes (within its limit) | ❌ No |
| **Own disk quota** | ✅ Yes (total across accounts) | ✅ Yes (per-account limit) |
| **Own websites / email** | ❌ (unless it also has a hosting account) | ✅ Yes |
| **Login area** | Reseller / admin view | User Panel |

> **Note:** A reseller is a **management role**, not a hosting account. If a reseller also needs a website and email, create a separate hosting account for them. See [Create Account](Create-Account).

---

## Related

- [Change Owner](Change-Owner) — reassign accounts between resellers
- [Add/Modify Packages](Add-Modify-Packages) — packages available to resellers
- [Create Account](Create-Account) — create hosting accounts
- [List Accounts](List-Accounts) — view all accounts on the server
- [Terminate Accounts](Terminate-Accounts) — remove accounts
- [Contact Information](Contact-Information)
- [Command Reference](Command-Reference)

---

*Need to script reseller management? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*