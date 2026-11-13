# Add/Modify Plans

This page manages the **VPS plans** sold through GoAdmio's Virtualization module. A plan defines the resources a customer receives — disk space, CPU cores, memory — and the price they pay. Every VPS created in [Add/Modify VPS(s)](Add-Modify-VPS) is built from exactly one plan.

Location: **Admin Panel → Virtualization → Add/Modify Plans**

> **Hardware requirement:** This feature is supported **only on physical server hardware** and **will not function on VPS (Virtual Private Server) or cloud-based environments**.

---

## Overview

A **plan** is the resource package — the bill of materials — for a VPS. When a customer orders a plan, GoAdmio provisions a VPS of exactly the size defined here on a server whose **Available Plans** include it.

Each plan defines:

- **Plan Name** — the label customers see when ordering (e.g. `DE-VPS-NVME M`).
- **Location** — a free-form location label (e.g. `Frankfurt DC1`).
- **Hard Disk Type** — the storage class (SATA HDD, SSD, or NVMe SSD).
- **Disk Space** — the storage allocation in GB.
- **Cores** — the number of virtual CPU cores.
- **Memory** — the RAM allocation in GB.
- **Price** — the price shown to the customer.
- **In Stock** — whether the plan is currently orderable.

Use this page to:

- Define a new plan before it can be offered on any server.
- Adjust the resources or price of an existing plan.
- Toggle a plan **In Stock** or out of stock without deleting it.
- Delete a plan that is no longer sold.

---

## What the Page Shows

### Add Plan form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Plan Name** | Text | Max **100** characters | The label customers see when ordering |
| **Location** | Text | Max **100** characters | Free-form location label (e.g. `Frankfurt DC1`) |
| **Hard Disk Type** | Text + datalist | Max **100** characters; required | Suggestions: **SATA HDD**, **SSD**, **NVMe SSD** — free text is accepted |
| **Disk Space** | Number | **1 – 64,000** GB | Storage allocated to the VPS |
| **Cores** | Number | **1 – 64** | Virtual CPU cores |
| **Memory** | Number | **1 – 256** GB | RAM allocated to the VPS |
| **Price** | Number | **1 – 10,000**, step **0.01** | The price shown to the customer |
| **Add** | Button | — | Creates the plan and adds it to the table |

> **Note:** **Hard Disk Type** accepts **free text** — the datalist is a suggestion list, not a constraint. Typing `NVMe SSD (Gen4)` is accepted. The three standard values match the options shown in [Add/Modify Servers](Add-Modify-Servers).

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `plan.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Plan Name**.

### Plans table

Every column header in the table is a **sort link** — clicking it re-orders the table.

| Column | Sortable | Description |
|---|---|---|
| **Plan Name** | Yes | The label customers see. |
| **Disk Space** | Yes | Storage allocation in GB. |
| **Cores** | Yes | Number of virtual CPU cores. |
| **Memory** | Yes | RAM allocation in GB. |
| **Price** | Yes | Price shown to the customer. |
| **In Stock** | Yes | Toggle — **on** means the plan is orderable; **off** hides it. |
| **Edit / Delete** | — | Per-row actions. |

The **In Stock** toggle acts immediately — clicking it reloads the page with the new state.

### Pagination

When more than **20** plans exist, the footer shows pagination controls. With the default set of plans (12), all rows are shown on one page and the footer reads:

```
Showing 12 of 12 records.
```

---

## Default Plans

GoAdmio ships with **12** pre-defined plans across two families — **DE-VPS** (standard storage) and **DE-VPS-NVME** (NVMe storage).

### DE-VPS (standard storage)

| Plan Name | Disk (GB) | Cores | Memory (GB) | Price |
|---|---|---|---|---|
| **DE-VPS XS** | 3,000 | 1 | 1 | 10.00 |
| **DE-VPS S** | 4,000 | 2 | 2 | 15.00 |
| **DE-VPS M** | 6,000 | 3 | 4 | 25.00 |
| **DE-VPS X** | 10,000 | 4 | 6 | 40.00 |
| **DE-VPS XL** | 20,000 | 5 | 8 | 50.00 |
| **DE-VPS XXL** | 25,000 | 6 | 16 | 75.00 |

### DE-VPS-NVME (NVMe storage)

| Plan Name | Disk (GB) | Cores | Memory (GB) | Price |
|---|---|---|---|---|
| **DE-VPS-NVM XS** | 50 | 1 | 1 | 5.99 |
| **DE-VPS-NVME S** | 100 | 2 | 2 | 10.99 |
| **DE-VPS-NVME M** | 250 | 4 | 4 | 15.99 |
| **DE-VPS-NVME X** | 500 | 6 | 8 | 24.99 |
| **DE-VPS-NVME XL** | 800 | 8 | 16 | 39.99 |
| **DE-VPS-NVME XXL** | 1,000 | 12 | 32 | 59.99 |

> **Note:** The **DE-VPS-NVM XS** plan name contains a typo — it should be `DE-VPS-NVME XS` to match the rest of the NVMe family. Rename it via **Edit** once no customer depends on the exact string.

> **Tip:** The **DE-VPS** family uses very large disk allocations (thousands of GB) — it is designed for traditional HDD/SSD servers where storage is cheap. The **DE-VPS-NVME** family uses smaller, faster NVMe allocations at a lower price per GB. Assign plans to servers according to their **Hard Disk Type**.

---

## How to Add a Plan

1. Open **Admin Panel → Virtualization → Add/Modify Plans**.
2. **Plan Name** — enter a short, distinct label. Follow the existing naming convention (`DE-VPS-<tier>`) so customers can compare plans easily.
3. **Location** — enter the physical location (e.g. `Frankfurt DC1`). This is informational and does not restrict which server can host the plan — see *Available Plans* on [Add/Modify Servers](Add-Modify-Servers).
4. **Hard Disk Type** — pick **SATA HDD**, **SSD**, or **NVMe SSD** from the suggestions, or type a custom value.
5. **Disk Space** — enter storage in **GB** (1 to 64,000).
6. **Cores** — enter the number of virtual CPU cores (1 to 64).
7. **Memory** — enter RAM in **GB** (1 to 256).
8. **Price** — enter the price (1 to 10,000, two decimal places).
9. Click **Add**.
10. The plan appears in the table. By default it is **In Stock** — toggle it off if it should not be orderable yet.

> **Note:** The plan's **Location** is a label only. What actually controls where a plan can be provisioned is the **Available Plans** checklist on each server in [Add/Modify Servers](Add-Modify-Servers). A plan with `Location: Frankfurt` can still be assigned to a server in another location if you tick it in that server's checklist.

---

## Editing a Plan

Click **Edit** on any row to open the plan in the form.

| Field | Effect of change |
|---|---|
| **Plan Name** | Updates the label shown to customers. Existing VPSs are **not** renamed — the change affects only future orders and the label shown in this table. |
| **Location** | Label only — does not migrate or re-home any VPS. |
| **Hard Disk Type** | Informational — affects only how the plan is presented. The actual storage on a VPS depends on the server's physical hardware. |
| **Disk Space** | Affects **new** VPSs created from this plan after the change. **Existing VPSs are not resized.** |
| **Cores** | Same — affects only **new** VPSs. |
| **Memory** | Same — affects only **new** VPSs. |
| **Price** | Affects future orders and the price shown to customers. Existing VPSs are **not** re-priced — confirm your billing policy before changing it. |

> **Warning:** Editing a plan does **not** modify existing VPSs. To resize a customer's VPS, use [Add/Modify VPS(s)](Add-Modify-VPS) — a plan change alone will not affect running instances.

---

## In Stock Toggle

The **In Stock** toggle controls whether the plan is currently orderable:

| State | Behaviour |
|---|---|
| **On** (checked) | The plan is offered when a customer orders a VPS. |
| **Off** (unchecked) | The plan is hidden from the order form but kept in the panel. |

Toggle the switch to change the state — the page reloads immediately with the new value. No confirmation is required.

Use **Off** instead of **Delete** when:

- You want to hide a plan temporarily (e.g. sold out, migrating hardware).
- You want to keep the plan's record intact for existing VPSs.
- You may re-enable it later without re-entering all fields.

> **Tip:** Deactivating is **reversible**; deleting is not. Hide first, delete later once no VPS uses the plan.

---

## Deleting a Plan

Click **Delete** on any row.

> **Warning:** Deleting a plan removes the **record** from GoAdmio but does **not** affect VPSs already created from it. However:
>
> - The plan no longer appears when ordering a new VPS.
> - To restore it, you must re-create it with the **exact same name and resources**.
> - If the plan was assigned to a server's **Available Plans** checklist, that assignment is silently dropped.

Delete only when no future VPS will use the plan. Otherwise, **set In Stock to Off**.

---

## Relationship to Other Virtualization Pages

| Page | Relationship |
|---|---|
| **[Add/Modify Servers](Add-Modify-Servers)** | Each server has an **Available Plans** checklist that selects which plans it can host. A plan must exist here before it can be ticked on a server. |
| **[Add/Modify Distros](Add-Modify-Distros)** | The **OS templates** available for new VPSs. A VPS is **plan + distro + server**. |
| **[Add/Modify VPS(s)](Add-Modify-VPS)** | Creates VPSs — one plan, one distro, one server. |
| **[VPS Customers](VPS-Customers)** | End users who receive the VPSs. |

---

## Troubleshooting

### A plan exists but cannot be used to create a VPS

- Confirm the plan is **In Stock** (toggle on).
- Confirm the plan is ticked in the target server's **Available Plans** checklist — see [Add/Modify Servers](Add-Modify-Servers).
- Confirm the target server has enough **free disk space** for the plan's disk allocation.

### Changing a plan did not resize an existing VPS

Expected — plan edits affect only **new** VPSs. Use [Add/Modify VPS(s)](Add-Modify-VPS) to resize an existing VPS.

### A plan deleted by mistake

Re-create it with the **exact same name and resources** — this restores the record. Then re-tick it in each server's **Available Plans** checklist. Existing VPSs are not affected.

### The DE-VPS-NVM XS plan name looks wrong

It is — this is a typo in the default data. Rename it to **DE-VPS-NVME XS** via **Edit** for consistency with the rest of the NVMe family.

### Cannot add a plan with more than 64,000 GB disk

The form enforces a maximum of **64,000** GB. For larger allocations, create multiple VPSs or adjust the plan strategy.

---

## Related Pages

| Page | Why |
|---|---|
| [Virtualization](Virtualization) | Module overview, requirements, and root-password rules. |
| [Add/Modify Servers](Add-Modify-Servers) | The servers a plan can be offered on, via the **Available Plans** checklist. |
| [Add/Modify Distros](Add-Modify-Distros) | The OS templates that pair with plans when creating VPSs. |
| [Add/Modify VPS(s)](Add-Modify-VPS) | Create and manage VPSs from a plan + distro + server combination. |
| [VPS Customers](VPS-Customers) | Assign VPSs to end users. |
| [Server Information](Server-Information) | Confirm the control server has adequate resources before defining large plans. |

---

## Notes

- **Physical hardware only** — the feature does not work on a VPS or cloud instance.
- **A plan must exist here before it can be ticked in a server's Available Plans checklist** — the two pages are linked.
- **Editing a plan does not resize existing VPSs** — it affects only new VPSs and the price shown to future orders.
- **In Stock toggle is immediate** — no confirmation; the page reloads with the new state.
- **Deactivating is reversible; deleting is not** — prefer **In Stock: Off** over **Delete** when unsure.
- **The plan's Location is a label only** — it does not restrict which server can host the plan. Assignment is controlled by the **Available Plans** checklist on each server.
- **Hard Disk Type accepts free text** — the datalist suggests SATA HDD / SSD / NVMe SSD, but any string up to 100 characters is accepted.
- **Limits:** Disk 1–64,000 GB · Cores 1–64 · Memory 1–256 GB · Price 1–10,000.
- **Default plans:** 12 — six **DE-VPS** (standard storage) and six **DE-VPS-NVME** (NVMe storage).
- **The `DE-VPS-NVM XS` plan name is a typo** — rename it to `DE-VPS-NVME XS` via **Edit** for consistency.
- **The default set fits on one page** — no pagination controls appear until more than 20 plans exist.