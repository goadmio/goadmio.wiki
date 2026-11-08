# List Accounts

This page explains the **List Accounts** screen in the GoAdmio Admin Panel. It provides a searchable, sortable view of every hosting account on the server.

Location: **Admin Panel → Accounts & Plans → List Accounts**

---

## Overview

The **List Accounts** page is the central inventory of hosting accounts. From here you can see each account's domain, username, package, disk and bandwidth usage, and status (active or suspended). It is the fastest way to locate an account before modifying, suspending, terminating, or logging in as the account owner.

> **Note:** To create a new account, see [Create New Account](Create-New-Account). To change an existing account, see [Modify Account](Modify-Account).

---

## What the Page Shows

The exact columns depend on your GoAdmio version, but typically include:

| Column | Description |
|---|---|
| **Domain** | The account's primary domain |
| **Username** | The system username for the account |
| **Contact Email** | The account owner's contact address |
| **Package** | The assigned hosting package |
| **Disk Used / Limit** | Disk usage and quota |
| **Bandwidth Used / Limit** | Monthly bandwidth usage and limit |
| **IP Address** | The account's IP address |
| **Status** | Active or Suspended |
| **Actions** | Quick actions (login as user, modify, suspend) |

> **Tip:** Sort by **Disk Used** or **Bandwidth Used** to quickly find accounts approaching their limits.

---

## Search and Filter

The page provides a search box to locate accounts by:

- **Domain** — e.g., `example.com`
- **Username** — e.g., `example`
- **Contact Email** — e.g., `owner@example.com`

Additional filters may include:

| Filter | Purpose |
|---|---|
| **Status** | Show only active or only suspended accounts |
| **Package** | Show accounts on a specific package |
| **Over quota** | Show accounts that exceeded disk or bandwidth limits |

> **Tip:** To find accounts over quota across the whole server, see [Show Accounts Over Quota](Accounts-Over-Quota).

---

## Common Actions

From **List Accounts**, you can typically:

| Action | Description |
|---|---|
| **Log in as account owner** | Open the account's User Panel without asking for the password |
| **Modify** | Open [Modify Account](Modify-Account) for that account |
| **Suspend** | Open [Suspend Account](Suspend-Account) for that account |
| **Terminate** | Open [Terminate Accounts](Terminate-Accounts) for that account |
| **View details** | Show the account's full configuration |

> **Warning:** "Log in as account owner" grants you the same access the customer has. Use it only for support and diagnostics, and only with the customer's knowledge.

---

## Using the CLI

GoAdmio provides command-line tools for account management. See [Command Reference](Command-Reference) for the full list. Typical account inventory commands include:

```bash
# Create an account
/go/create

# Delete an account
/go/delete