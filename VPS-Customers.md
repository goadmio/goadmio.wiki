# VPS Customers

This page manages the **end users** who own VPS instances in GoAdmio's Virtualization module. A VPS customer is the billing and identity record for a person or company — it holds their contact details, login credentials, and prepaid balance, and it is the record that VPS instances are assigned to.

Location: **Admin Panel → Virtualization → VPS Customers**

> **Hardware requirement:** This feature is supported **only on physical server hardware** and **will not function on VPS (Virtual Private Server) or cloud-based environments**.

---

## Overview

A **VPS customer** is the person or business that buys VPS plans. The customer record is separate from the VPS itself:

- A **VPS** is a running instance on a Proxmox node — see [Add/Modify VPS(s)](Add-Modify-VPS).
- A **Customer** is the account that owns one or more VPS instances and pays for them.

Each customer record stores:

- **Identity** — name, company.
- **Contact** — email, mobile.
- **Billing address** — address, city, zip code, country.
- **Login credentials** — email and password used to access the customer area.
- **Balance** — prepaid credit the customer can spend on VPS orders and renewals.

Use this page to:

- Register a new customer before assigning them a VPS.
- Search the customer base by name or email.
- Review a customer's current **Balance**.
- Edit a customer's contact details or credentials.

---

## What the Page Shows

### Add Customer form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Customer Name** | Text | Max **100** characters | The person's or company's display name |
| **Email** | Text | Max **100** characters | Also used as the customer login — must be unique |
| **Password** | Text | Max **100** characters | Initial password for the customer area. **Displayed in plain text** in the form — see *Security Notes* below. |
| **Company** | Text | Max **100** characters | Optional — a business name for invoices |
| **Address** | Text | Max **100** characters | Street address |
| **City** | Text | Max **100** characters | |
| **Zip Code** | Text | Max **100** characters | |
| **Country** | Text | Max **100** characters | |
| **Mobile** | Text | Max **100** characters | Phone number for contact |
| **Add Customer** | Button | — | Creates the customer record |

> **Note:** Only **Customer Name**, **Email**, and **Password** are functionally essential — the rest are optional billing/contact fields, though filling them is recommended for invoicing and support.

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `customer.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Name** and **Email**.

### Customers table

| Column | Sortable | Description |
|---|---|---|
| *(checkbox)* | — | Selection column — used when bulk actions are enabled |
| **Name** | Yes | The customer's display name. Click to sort alphabetically. |
| **Email** | Yes | The customer's login email. Click to sort alphabetically. |
| **Balance** | Yes | The customer's current prepaid balance. Click to sort numerically. |
| *(Action column)* | — | Reserved — Edit and Delete actions appear here once customers exist. |

### Empty state

When no customers exist (or the search matches nothing), the footer shows:

```
Showing 0 of 0 records.
```

The table renders **zero rows**. No placeholder row is shown.

---

## How to Add a Customer

1. Open **Admin Panel → Virtualization → VPS Customers**.
2. **Customer Name** — enter the person's or company's name.
3. **Email** — enter a **unique** email address. This is the customer's login.
4. **Password** — enter an initial password. **Set a strong one now** — it is shown in plain text on this page, so change it after creation if you want it to remain confidential.
5. **Company**, **Address**, **City**, **Zip Code**, **Country**, **Mobile** — fill in the billing details. These appear on invoices and are used for support contact.
6. Click **Add Customer**.
7. The customer appears in the table below with a **Balance** of `0`.

> **Tip:** Set a customer's **Balance** before assigning them a VPS — the balance is what allows them to order and renew VPS plans without a separate payment step.

---

## Assigning a VPS to a Customer

Creating a customer does not automatically give them a VPS. The assignment happens on the VPS itself:

1. Create the VPS — see [Add/Modify VPS(s)](Add-Modify-VPS).
2. Assign it to the customer — either during VPS creation or via the VPS's edit screen, depending on the build.
3. The customer can now see and manage their VPS from their customer area.

> **Note:** A customer can own **multiple VPS instances**. The relationship is one customer → many VPSs, not one-to-one.

---

## Editing a Customer

Click **Edit** on any row (once customers exist) to open the customer in the form.

| Field | Can change? | Effect |
|---|---|---|
| **Customer Name** | Yes | Updates the display name on invoices and in the customer area. |
| **Email** | Yes | Changes the customer's login. Confirm with the customer before changing — the old email stops working immediately. |
| **Password** | Yes | Resets the customer's password. The current password is **not** shown — enter a new one to change it. |
| **Company, Address, City, Zip Code, Country, Mobile** | Yes | Updates billing and contact details. Affects future invoices only — past invoices are unchanged. |
| **Balance** | No | Balance is **not editable** here — it is adjusted by payments, orders, and renewals. See *Balance Management* below. |

> **Note:** Editing a customer does **not** affect their VPS instances — VPSs keep running with their current resources, plan, and expiry date.

---

## Balance Management

Every customer has a **Balance** — prepaid credit held on their account. The balance column is sortable so you can find:

- **Customers with zero balance** — likely to fail on renewal.
- **Customers with credit** — safe from expiry.
- **Customers with a negative balance** (if the build allows it) — need immediate attention.

| Balance behaviour | What happens |
|---|---|
| **Positive balance** | VPS orders and renewals are paid from the balance |
| **Zero balance** | New orders require payment; renewals may be skipped or expired |
| **Negative balance** | The customer owes money — VPSs may be suspended |

> **Note:** This page **displays** the balance but does not provide a form to top it up. Balance adjustments happen through **payments** or **manual credit** — check whether your build has a separate billing page, or use the customer area on the customer's side.

---

## Deleting a Customer

Click **Delete** on any row (once customers exist) to remove the customer record.

> **Warning:** **Deleting a customer does not delete their VPS instances.** The VPSs keep running on the Proxmox node but lose their owner — they become orphaned records that no customer can see or manage. Before deleting a customer:
>
> 1. Transfer their VPSs to another customer, **or**
> 2. Terminate their VPSs first — see [Add/Modify VPS(s)](Add-Modify-VPS).

---

## Security Notes

### The password field is plain text

The **Password** field is a plain `<input type="text">` — **not** a password field. Characters are **visible on screen** as you type, and if the form is auto-filled or saved by the browser, they remain visible.

| Risk | Mitigation |
|---|---|
| Shoulder surfing in a shared office | Create customers from a private screen |
| Browser autofill retaining the password | Use a private/incognito window for customer creation |
| Screenshots or screen sharing during setup | Avoid sharing the screen while creating customers |
| Password managers storing the field as plain text | Prompt customers to change their password on first login |

> **Tip:** Set a **temporary password** at creation and instruct the customer to change it on their first login. This limits the exposure of whatever you type here.

### Email is the login identity

The **Email** field doubles as the customer's login. A change to it — even a typo correction — changes the customer's login immediately.

- Confirm the email **before** saving.
- The customer is not notified automatically of a change — send a manual notice.
- The email must be **unique** — the form does not prevent duplicates in the markup, but the backend should reject them. If it does not, notify your administrator.

---

## Relationship to Other Virtualization Pages

| Page | Relationship |
|---|---|
| **[Add/Modify Servers](Add-Modify-Servers)** | The Proxmox nodes a customer's VPS runs on. |
| **[Add/Modify Distros](Add-Modify-Distros)** | The OS templates a customer's VPS is deployed from. |
| **[Add/Modify Plans](Add-Modify-Plans)** | The resource packages a customer buys. |
| **[Add/Modify VPS(s)](Add-Modify-VPS)** | The VPS instances a customer owns. |

A typical flow:

1. Register a server — [Add/Modify Servers](Add-Modify-Servers).
2. Create a plan — [Add/Modify Plans](Add-Modify-Plans).
3. Register a distro — [Add/Modify Distros](Add-Modify-Distros).
4. **Register a customer** — **VPS Customers** (this page).
5. Create and assign a VPS to the customer — [Add/Modify VPS(s)](Add-Modify-VPS).

---

## Troubleshooting

### A customer cannot log in

- Confirm the **Email** matches what the customer is typing — it is the login identity and is case-sensitive in most builds.
- Reset the **Password** via **Edit** on the customer record.
- Confirm the customer is not suspended or has a negative balance that restricts login.

### A customer cannot order a VPS

- Confirm the customer has a **positive Balance** — orders are paid from the balance.
- Confirm there is an **In Stock** plan — see [Add/Modify Plans](Add-Modify-Plans).
- Confirm a **registered server** has that plan ticked in its **Available Plans** — see [Add/Modify Servers](Add-Modify-Servers).

### "Email already exists" when adding a customer

- The email is already registered to another customer. Either use a different address, or merge/edit the existing customer.
- If two records with the same email exist (a duplicate that slipped through), delete one and confirm with the customer which they use.

### A deleted customer's VPS is orphaned

- The VPS continues to run on the Proxmox node but has no owner.
- Re-create the customer and re-assign the VPS, **or** terminate the VPS via [Add/Modify VPS(s)](Add-Modify-VPS).

### Customer balance shows incorrectly

- The balance is updated by payments, orders, and renewals — not editable on this page.
- Refresh the page to confirm the value.
- If the balance is genuinely wrong, check the payments/orders that affected it — do not edit the database directly.

---

## Related Pages

| Page | Why |
|---|---|
| [Virtualization](Virtualization) | Module overview, requirements, and root-password rules. |
| [Add/Modify Servers](Add-Modify-Servers) | The Proxmox nodes a customer's VPS runs on. |
| [Add/Modify Distros](Add-Modify-Distros) | The OS templates a customer's VPS uses. |
| [Add/Modify Plans](Add-Modify-Plans) | The resource packages a customer buys. |
| [Add/Modify VPS(s)](Add-Modify-VPS) | Create and assign VPSs to customers. |
| [Web Hosting Customers](Web-Hosting-Customers) | Equivalent customer management for **shared hosting** accounts — separate from VPS customers. |
| [Change Root Password](Change-Root-Password) | The supported way to change the shared root password. |
| [Server Information](Server-Information) | Confirm the control server's hostname and IP. |
| [Terminal](Terminal) | Run `/go/root` and `pveversion` when troubleshooting. |

---

## Notes

- **Physical hardware only** — the feature does not work on a VPS or cloud instance.
- **A customer is a billing and identity record** — it is not the VPS itself. Assigning a VPS to a customer happens on [Add/Modify VPS(s)](Add-Modify-VPS).
- **The Password field is plain text** — characters are visible as you type. Use a temporary password and instruct the customer to change it on first login.
- **Email is the login identity** — changing it changes the customer's login immediately. Confirm before saving.
- **The email must be unique** — the backend should reject duplicates; if it does not, do not create duplicates manually.
- **Balance is displayed but not editable here** — it is adjusted by payments, orders, and renewals, not by this form.
- **Deleting a customer does not delete their VPSs** — VPSs become orphaned unless transferred or terminated first.
- **The customers table is sortable by Name, Email, and Balance** — Balance sorting is useful to find customers who are likely to fail on renewal.
- **The Action column shows Edit and Delete once customers exist** — the page starts empty until the first customer is created.
- **A customer can own multiple VPS instances** — the relationship is one customer → many VPSs.