# Change Owner

This page explains the **Change Owner** screen in the GoAdmio Admin Panel. It lets you reassign a hosting account from one **reseller** (owner) to another — useful when moving accounts between resellers, consolidating ownership, or transferring an account to a different customer.

Location: **Admin Panel → Resellers → Change Owner**

---

## Overview

Every hosting account on the server has an **owner** — the reseller or admin account that created it and manages it. **Change Owner** lists every account with its current owner and lets you reassign the ownership to a different reseller.

Use this page when you want to:

- Move accounts from one reseller to another
- Consolidate accounts under a single reseller
- Transfer ownership when a reseller is decommissioned
- Reassign accounts that have no owner (unassigned)

> **Note:** Changing the owner changes **who manages** the account and which reseller quota the account counts against. It does **not** change the account's resource limits or content. For those, use [Modify Account](Modify-Account).

---

## What the Page Shows

The table lists every hosting account on the server:

| Column | Description |
|---|---|
| **Domain** | The account's primary domain (links to the live site). Click to sort. |
| **Disk Usage** | Disk used / limit (e.g., `31.07 MB / 0 B`, `13.37 GB / Unlimited`). Click to sort. |
| **Bandwidth Usage** | Bandwidth used / limit. Click to sort. |
| **Owner** | The current owner (reseller username), e.g., `root`. Click to sort. |
| **Change Owner** | Action link to reassign the account. |

**Example rows:**

| Domain | Disk Usage | Bandwidth Usage | Owner |
|---|---|---|---|
| `bedorandsheroq.net` | 31.07 MB / 0 B | 12.55 MB / 0 B | `root` |
| `download.goadmio.com` | 585.94 MB / Unlimited | 5 MB / Unlimited | `root` |
| `gateway.com.eg` | 13.37 GB / Unlimited | 59.89 MB / Unlimited | `root` |
| `masegypt.com.eg` | 8.62 GB / Unlimited | 6.2 MB / Unlimited | *(blank)* |
| `mls.eg` | 119.34 GB / Unlimited | 26.23 MB / Unlimited | `root` |

> **Note:** An **Owner** that appears blank means the account has **no owner assigned**. You can assign one via **Change Owner** — see below.

> **Tip:** Use the **Disk Usage** and **Bandwidth Usage** columns to spot accounts that are using a lot of resources before moving them between resellers — a reseller's quota must be able to absorb the account.

---

## Search for an Account

Use the **Search** box at the top of the list:

1. Type part of a domain name.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## Sorting

Click any column header to sort:

| Header | Sorts by |
|---|---|
| **Domain** | Domain name |
| **Disk Usage** | Disk space used |
| **Bandwidth Usage** | Bandwidth used |
| **Owner** | Owner username |

---

## Change the Owner of an Account

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Resellers → Change Owner**.
3. Locate the account (use **Search** if needed).
4. Click **Change Owner** on the right of the row.
5. A list of available owners opens — select the **new owner** (reseller).
6. Confirm the change.

The account is reassigned to the new owner. The change appears in the **Owner** column on this page and counts against the new reseller's quota.

> **Note:** Reassigning an account moves it into the new owner's **reseller disk space** and **account creation limit**. If the new owner doesn't have enough quota, the change may be blocked — raise the reseller's limits first (see [Create Reseller Account](Create-Reseller-Account)).

---

## Owner Rules

- **`root`** — the built-in primary reseller (the server administrator). Accounts owned by `root` are managed directly by the admin.
- **Custom resellers** — accounts owned by a custom reseller count against that reseller's disk space and account limit.
- **No owner (blank)** — the account is unassigned. Assign an owner so it is properly managed and counted.

> **Tip:** If an account is unassigned, it may not count against any reseller's quota — which can cause quota mismatches. Assign it to a reseller (or to `root`) to keep accounting accurate.

---

## After Changing the Owner

- **Verify:** Confirm the account's **Owner** column updates to the new reseller.
- **Check quotas:** Confirm the new owner's disk space and account limit still cover their assigned accounts. See [Create Reseller Account](Create-Reseller-Account).
- **Notify:** If applicable, inform the old and new owners that the account has been reassigned.
- **Account access:** The new owner can now manage the account according to their permissions.

---

## Related

- [Create Reseller Account](Create-Reseller-Account) — reseller accounts and quotas
- [List Accounts](List-Accounts) — all accounts and usage
- [Modify Account](Modify-Account) — account settings and limits
- [Terminate Accounts](Terminate-Accounts) — remove accounts
- [Web Hosting Customers](Web-Hosting-Customers) — customer profiles and expiry
- [Command Reference](Command-Reference)

---

*Need to script owner changes? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*