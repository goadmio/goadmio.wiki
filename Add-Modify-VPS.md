# Add/Modify VPS(s)

This page creates and manages the **VPS instances** that run on the Proxmox servers registered in GoAdmio. Each VPS is a combination of **one server + one plan + one distro**, assigned to a customer.

Location: **Admin Panel → Virtualization → Add/Modify VPS(s)**

> **Hardware requirement:** This feature is supported **only on physical server hardware** and **will not function on VPS (Virtual Private Server) or cloud-based environments**.

---

## Overview

A VPS is the actual virtual machine or container delivered to a customer. This page is the final step in the Virtualization workflow — it binds the three pieces defined elsewhere into a running instance:

- **Server** — the Proxmox node that hosts the VPS, from [Add/Modify Servers](Add-Modify-Servers).
- **Plan** — the resource package (disk, cores, memory, price), from [Add/Modify Plans](Add-Modify-Plans).
- **Distro** — the OS template deployed, from [Add/Modify Distros](Add-Modify-Distros).

Use this page to:

- Create a new VPS.
- Start, stop, reboot, or rebuild an existing VPS.
- Resize a VPS or change its plan.
- Renew an expired VPS.
- Generate a MAC address for a VPS that needs a new network interface.
- Delete a VPS that is no longer needed.

> **Note:** The page cannot create a VPS until **at least one server is registered**. See [Add/Modify Servers](Add-Modify-Servers) if the page shows the empty state described below.

---

## Prerequisites

Before this page can create or manage VPSs, all of the following must be in place:

| Requirement | Where |
|---|---|
| **A registered Proxmox server** | [Add/Modify Servers](Add-Modify-Servers) |
| **The server must have matching root password** as the GoAdmio control server | [Change Root Password](Change-Root-Password) or `/go/root` |
| **At least one active distro** | [Add/Modify Distros](Add-Modify-Distros) |
| **At least one in-stock plan** | [Add/Modify Plans](Add-Modify-Plans) |
| **The plan must be ticked in the server's Available Plans** | [Add/Modify Servers](Add-Modify-Servers) |
| **The distro template file must be uploaded to the Proxmox node** | Proxmox web UI, `pveam`, or `pvesm` |

If any of these is missing, the corresponding dropdown will be empty or the VPS creation will fail.

---

## What the Page Shows

### Header actions

| Element | Description |
|---|---|
| **Renew Expired VPS(s)** | Extends the expiry date of every VPS that has already passed its expiration — useful for bulk renewal of overdue accounts. |
| **Generate MAC** | Assigns a new MAC address to VPSs that need one — typically after a network reconfiguration or a rebuild. |
| **Info banner** | States that the feature requires physical server hardware — VPS and cloud environments are not supported. |

> **Note:** Both header actions operate on **all** matching VPSs, not a single selection. Confirm your intent before clicking them on a busy server.

### Empty state

When **no Proxmox server has been registered**, the page shows:

```
There are no servers.  Add/Modify Servers
```

The **Add/Modify Servers** link opens [Add/Modify Servers](Add-Modify-Servers) so you can register a Proxmox node.

> **Important:** This is the **only** reason the page is empty. Once a server is registered, the page becomes fully functional — VPS list, creation form, and per-VPS actions appear.

---

## Resolving the Empty State

1. Confirm the GoAdmio control server is running on **physical hardware** — not a VPS or cloud instance.
2. On the target server, confirm Proxmox is installed:

   ```bash
   pveversion
   ```

3. Confirm the target's **root password matches** the GoAdmio control server's password. If it differs, change it through **Server Management → Change Root Password** in the panel, or `/go/root <New Root Password>` from SSH on the control server.
4. Open [Add/Modify Servers](Add-Modify-Servers) and register the Proxmox node — Server Name, Server IP, Subnet / CIDR, Location, Hard Disk Type, Available Plans, Disk Space.
5. Return to **Add/Modify VPS(s)** — the empty state should be replaced by the VPS management view.

> **Tip:** Add **one server first** and create a test VPS on it. Confirm every action (create, start, stop, reboot, resize, destroy) works before registering more servers.

---

## Header Actions Explained

### Renew Expired VPS(s)

Extends the expiry date of every VPS that has passed its expiration date.

| Use case | Why |
|---|---|
| Customer paid late and the VPS expired | Bulk-renew their VPS back to service |
| Grace-period recovery | Restore access without recreating the VPS |
| Mass extension after a billing gap | One click re-extends every overdue VPS |

> **Warning:** This action affects **every expired VPS** on the server, not one at a time. Confirm your intent — a mass renewal changes the expiry date of all overdue VPSs at once.

### Generate MAC

Assigns a **new MAC address** to VPSs that need one.

| Use case | Why |
|---|---|
| Network reconfiguration | The old MAC conflicts with another device |
| VPS rebuild | A new interface is needed after a template change |
| MAC-based DHCP reservations | The customer's DHCP server expects a fresh MAC |

> **Note:** Generating a new MAC typically changes the VPS's network identity. If the customer has static DHCP reservations or firewall rules tied to the old MAC, they must be updated.

---

## Creating a VPS

Once a server is registered, the page provides a VPS creation form. It typically asks for:

| Field | Notes |
|---|---|
| **Server** | The Proxmox node that will host the VPS |
| **Plan** | The resource package — disk, cores, memory |
| **Distro** | The OS template to deploy |
| **Name / Domain** | A label for the VPS |
| **Customer** | Optional — assign to a VPS customer |

After submission, GoAdmio instructs the Proxmox node to clone the template and provision the VPS. Provisioning time depends on the template size and the server's disk speed.

> **Tip:** If you see **"no plans"** or **"no distros"** in the form, one of those has not been set up yet — create it on [Add/Modify Plans](Add-Modify-Plans) or [Add/Modify Distros](Add-Modify-Distros) first, then reload this page.

---

## Managing an Existing VPS

Once VPSs exist, the page lists them and provides per-VPS actions. The typical set is:

| Action | What it does |
|---|---|
| **Start** | Boots a stopped VPS |
| **Stop** | Gracefully shuts down a running VPS |
| **Reboot** | Restarts a running VPS |
| **Resize** | Changes the plan — more disk, cores, or memory |
| **Rebuild** | Re-deploys the VPS from its distro template — **wipes data** |
| **Renew** | Extends a single VPS's expiry date |
| **Delete** | Destroys the VPS — **irreversible** |

> **Warning:** **Rebuild** and **Delete** are destructive. **Rebuild** overwrites the VPS filesystem; **Delete** destroys the instance entirely. Confirm the VPS is not in active use before either action.

---

## Resizing a VPS

To change a VPS's resources:

1. Open **Add/Modify VPS(s)** and select the VPS.
2. Choose **Resize**.
3. Select the new plan (or enter new resource values, depending on the build).
4. Confirm the change.

> **Note:** Resizing typically requires the VPS to be **stopped**. Attempting to resize a running VPS may be refused, or the change may not take effect until the VPS is restarted. Check the current build's behaviour on a test VPS first.

> **Tip:** Shrinking disk is rarely supported — most Proxmox configurations only allow growing disk. Plan resource changes carefully before provisioning.

---

## Relationship to Other Virtualization Pages

| Page | Relationship |
|---|---|
| **[Add/Modify Servers](Add-Modify-Servers)** | The Proxmox nodes VPSs run on. Must be registered before this page works. |
| **[Add/Modify Plans](Add-Modify-Plans)** | The resource packages a VPS is built from. |
| **[Add/Modify Distros](Add-Modify-Distros)** | The OS templates a VPS is deployed from. |
| **[VPS Customers](VPS-Customers)** | The end users who own the VPSs created here. |

A typical flow:

1. Register a server — [Add/Modify Servers](Add-Modify-Servers).
2. Create a plan — [Add/Modify Plans](Add-Modify-Plans).
3. Register a distro — [Add/Modify Distros](Add-Modify-Distros).
4. **Create the VPS** — **Add/Modify VPS(s)** (this page).
5. Assign it to a customer — [VPS Customers](VPS-Customers).

---

## Troubleshooting

### The page shows "There are no servers"

- No Proxmox server has been registered. See *Resolving the Empty State* above.
- Alternatively, the registered server was removed — re-add it via [Add/Modify Servers](Add-Modify-Servers).

### VPS creation fails with a template-not-found error

- The distro's **File Name** does not match an actual template on the Proxmox node.
- Upload the template to the node first — see [Add/Modify Distros](Add-Modify-Distros).
- Confirm the exact filename, case-sensitive.

### VPS creation fails with an authentication error

- The Proxmox server's **root password** no longer matches the GoAdmio control server's password.
- Re-sync from the control server:

  ```bash
  /go/root '<current root password>'
  ```

- Do **not** use `passwd` — it breaks the integration.

### VPS creation hangs or times out

- The Proxmox node has insufficient **free disk space** for the plan's disk allocation.
- The Proxmox API is unreachable — check port **8006** between the control server and the node.
- The Proxmox node is in maintenance mode.

### Renew Expired VPS(s) did nothing

- There are no expired VPSs to renew — the action only affects VPSs whose expiry date has passed.
- Confirm the VPS list includes items with an expired status.

### Generate MAC changed the customer's network identity

- Expected — a new MAC means the customer's DHCP reservation, firewall rules, or MAC-based access lists must be updated on their side.
- If the change was a mistake, notify the customer of the new MAC.

### Resize is refused

- Most Proxmox configurations require the VPS to be **stopped** before resizing.
- Disk can usually only be **grown**, not shrunk. Confirm the target size is larger than the current size.

---

## Related Pages

| Page | Why |
|---|---|
| [Virtualization](Virtualization) | Module overview, requirements, and root-password rules. |
| [Add/Modify Servers](Add-Modify-Servers) | Register the Proxmox nodes a VPS runs on. |
| [Add/Modify Plans](Add-Modify-Plans) | Define the resource packages a VPS is built from. |
| [Add/Modify Distros](Add-Modify-Distros) | Register the OS templates a VPS is deployed from. |
| [VPS Customers](VPS-Customers) | Assign VPSs to end users. |
| [Change Root Password](Change-Root-Password) | The supported way to change the shared root password. |
| [Ports in Use](Ports-In-Use) | Confirm port 8006 is reachable between the control server and Proxmox nodes. |
| [Process Monitor](Process-Monitor) | Inspect GoAdmio workers that talk to Proxmox. |
| [Terminal](Terminal) | Run `/go/root` and `pveversion` when troubleshooting. |

---

## Notes

- **Physical hardware only** — the feature does not work on a VPS or cloud instance.
- **The page is empty until at least one server is registered** — the message *"There are no servers"* is the only reason this page has no VPS list.
- **A VPS requires three things**: a registered server, an in-stock plan, and an active distro whose template exists on the node.
- **Renew Expired VPS(s) affects every expired VPS** — not a single one. Confirm before clicking.
- **Generate MAC changes the VPS's network identity** — customers with MAC-based DHCP or firewall rules must update them.
- **Rebuild and Delete are destructive** — Rebuild overwrites the filesystem; Delete destroys the instance. There is no undo.
- **Resize usually requires the VPS to be stopped** — and disk can typically only grow, not shrink.
- **The shared root password must stay in sync** — use **Server Management → Change Root Password** or `/go/root`, never `passwd`.
- **Test with one VPS first** — create a test VPS on a single server and confirm start / stop / reboot / resize / destroy all work before provisioning customer VPSs.