# Web Hosting Customers

This page explains the **Web Hosting Customers** screen in the GoAdmio Admin Panel. It provides a customer-centric view of the hosting accounts on the server, grouped by the customer or reseller who owns them.

Location: **Admin Panel → Accounts & Plans → Web Hosting Customers**

---

## Overview

The **Web Hosting Customers** page is a management view that focuses on the **people** behind the hosting accounts, rather than just the domains. While [List Accounts](List-Accounts) shows every account in a flat table, Web Hosting Customers organizes accounts by their owner — useful for resellers, agencies, and hosting providers who manage multiple accounts per customer.

Use this page to:

- See all accounts belonging to a specific customer or reseller
- Review resource usage aggregated per customer
- Quickly locate a customer's accounts before making changes
- Manage customer-level relationships (e.g., reseller ownership)

> **Note:** The exact layout depends on your GoAdmio version. Some versions show customers as a list with expandable account groups; others use a filterable table with a **Customer** column.

---

## What the Page Shows

| Column / Field | Description |
|---|---|
| **Customer** | The customer or reseller who owns the account(s) |
| **Accounts** | The hosting accounts belonging to that customer |
| **Primary Domain** | The main domain for each account |
| **Package** | The assigned hosting package |
| **Status** | Active or Suspended |
| **Disk / Bandwidth** | Usage per account, aggregated per customer where applicable |
| **Actions** | Quick actions (log in as user, modify, suspend) |

> **Tip:** Use the customer view to identify customers who are approaching resource limits across multiple accounts, rather than checking accounts one by one.

---

## How to Use Web Hosting Customers

### View a Customer's Accounts

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Accounts & Plans → Web Hosting Customers**.
3. Locate the customer in the list.
4. Expand or click the customer to see their accounts.

### Search for a Customer

Use the search box (if available) to find a customer by:

- **Customer name**
- **Primary domain**
- **Account username**

### Perform Actions on an Account

From the customer's account list, you can typically:

| Action | Description |
|---|---|
| **Log in as account owner** | Open the User Panel for that account |
| **Modify** | Open [Modify Account](Modify-Account) |
| **Suspend** | Open [Suspend Account](Suspend-Account) |
| **View usage** | See disk and bandwidth details |

> **Warning:** "Log in as account owner" grants full access to the customer's panel. Use it only for support and with the customer's knowledge.

---

## Customer vs. Account

It is important to distinguish between a **customer** and an **account**:

| Concept | Meaning | Managed in |
|---|---|---|
| **Customer** | A person or organization that owns one or more hosting accounts | **Web Hosting Customers** |
| **Account** | A single hosting environment with a domain, username, and resources | [List Accounts](List-Accounts), [Create New Account](Create-New-Account) |

A customer may own multiple accounts (e.g., an agency hosting sites for several clients). The **Web Hosting Customers** view groups those accounts under the customer, while **List Accounts** shows them all together.

> **Note:** In GoAdmio, the customer relationship is often tied to reseller ownership. See [Create Reseller Account](Create-Reseller-Account) and [Change Owner](Change-Owner) to manage which reseller or customer owns an account.

---

## Related Pages

- [List Accounts](List-Accounts) — flat list of every account on the server
- [Create New Account](Create-New-Account) — create a new hosting account
- [Modify Account](Modify-Account) — change account settings
- [Suspend Account](Suspend-Account) — temporarily disable an account
- [Create Reseller Account](Create-Reseller-Account) — create a reseller who can own accounts
- [Change Owner](Change-Owner) — reassign an account to a different customer or reseller
- [Add/Modify Packages](Add-Modify-Packages) — define the packages customers can use
- [Show Accounts Over Quota](Accounts-Over-Quota) — identify accounts over limits

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| A customer's account does not appear under their name | Account owner not set correctly | Use [Change Owner](Change-Owner) to reassign the account |
| Cannot find a customer | Search term mismatch, or customer name differs from domain | Search by domain or username instead |
| Customer view shows no accounts | Customer exists but owns no accounts, or accounts are owned by another reseller | Check [List Accounts](List-Accounts) and the account's owner |
| "Log in as account owner" fails | Account is suspended | Unsuspend first via [Suspend Account](Suspend-Account) |
| Usage totals look wrong | Statistics not refreshed | Wait for the next usage recalculation, or run a manual disk usage check |
| Cannot reassign an account to a customer | Account is owned by a reseller with restrictions | Check reseller privileges; see [Create Reseller Account](Create-Reseller-Account) |

---

*Last updated: 2026-11-08*