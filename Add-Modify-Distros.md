# Add/Modify Distros

This page manages the **OS templates** — called *distros* — available when creating VPS instances on registered Proxmox servers. Every VPS created in [Add/Modify VPS(s)](Add-Modify-VPS) is built from one of the templates listed here.

Location: **Admin Panel → Virtualization → Add/Modify Distros**

> **Hardware requirement:** This feature is supported **only on physical server hardware** and **will not function on VPS (Virtual Private Server) or cloud-based environments**.

---

## Overview

A **distro** is a named OS template that GoAdmio deploys on a Proxmox node when a VPS is created. Two template formats are supported, matching the two Proxmox virtualization types:

| Format | Proxmox type | File extension | Purpose |
|---|---|---|---|
| **LXC** | Container | `.tar.zst` | Lightweight OS container — shares the host kernel |
| **KVM** | Virtual machine | `.vma.zst` | Full hardware-virtualized VM — runs its own kernel |

Each distro record binds:

- **Distro Name** — the label customers see when they choose an OS (e.g. `Debian 12 [LXC]`).
- **File Name** — the template file that Proxmox actually deploys (e.g. `debian-12.tar.zst`).
- **Active** — whether the distro is offered when creating VPSs.

Use this page to:

- Register a new template that has been uploaded to the Proxmox nodes.
- Toggle a distro **on or off** without deleting it.
- Edit the label of an existing distro.
- Delete obsolete templates.
- **Restore Default** — re-populate the default distro set (see below).

---

## What the Page Shows

### Header actions

| Element | Description |
|---|---|
| **Restore Default** | Re-populates the built-in distro list. See *Restore Default* below before using it — it can duplicate entries. |
| **Info banner** | States that the feature requires physical server hardware — VPS and cloud environments are not supported. |

### Add Distro form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Distro Name** | Text | Max **255** characters | The label shown when choosing an OS |
| **File Name** | Text | Max **100** characters | The actual template file name on the Proxmox node — e.g. `debian-12.tar.zst` |
| **Create** | Button | — | Adds the distro to the table |

> **Note:** The **File Name** must exactly match the template file that has already been uploaded to the Proxmox node(s). GoAdmio does **not** upload the file — it only records the reference. Upload the template to each Proxmox node first (via the Proxmox web UI or `pvesm`/`pveam`).

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `distro.php`) |
| **Clear the field** | Restores the full list |

The search matches against **Distro Name** and **File Name**.

### Distros table

| Column | Description |
|---|---|
| **Distro Name** | The label shown when choosing an OS. |
| **Distro File** | The template file deployed on the Proxmox node. |
| **Active** | Toggle switch — **on** means the distro is offered when creating VPSs; **off** hides it. |
| **Edit** | Opens the distro for editing (name, file). |
| **Delete** | Removes the distro record. See *Deleting a Distro* below. |

The **Active** toggle acts immediately — clicking it reloads the page with the new state.

### Pagination

The footer shows:

```
Showing 20 of 35 records.
```

With page navigation (`1`, `2`, `<`, `>`) at the bottom right. Default page size is **20** rows.

---

## Default Distros

GoAdmio ships with **35** built-in distros, covering LXC container templates and KVM virtual-machine images across the major Linux families.

### LXC container templates (`.tar.zst`)

| Distro Name | File |
|---|---|
| **AlmaLinux 8 [XLC]** | `almalinux-8.tar.zst` |
| **AlmaLinux 9** | `almalinux-9.2.tar.zst` |
| **Arch Linux** | `archlinux.tar.zst` |
| **CentOS 7 [XLC]** | `centos-7.tar.zst` |
| **CentOS 8** | `centos-8.5.tar.zst` |
| **CentOS Stream 9** | `centos-stream-9.tar.zst` |
| **Debian 10** | `debian-10.tar.zst` |
| **Debian 11 [LXC]** | `debian-11.tar.zst` |
| **Debian 12 [LXC]** | `debian-12.tar.zst` |
| **Fedora 37** | `fedora-37.tar.zst` |
| **Fedora 38** | `fedora-38.tar.zst` |
| **GoPanel (AlmaLinux 9)** | `almalinux-9-gopanel.tar.zst` |
| **Rocky Linux 8** | `rockylinux-8.tar.zst` |

### KVM virtual-machine images (`.vma.zst`)

| Distro Name | File |
|---|---|
| **AlmaLinux 8 [KVM]** | `vzdump-qemu-100-2023_08_27-16_27_07.vma.zst` |
| **AlmaLinux 8 [KVM GPT]** | `vzdump-qemu-100-2023_12_25-00_59_07.vma.zst` |
| **CentOS 7 [KVM]** | `vzdump-qemu-111-2023_08_22-04_32_14.vma.zst` |
| **Debian 11 [KVM]** | `vzdump-qemu-100-2023_08_26-17_39_28.vma.zst` |
| **Debian 12 [KVM GPT]** | `vzdump-qemu-100-2023_10_03-05_38_22.vma.zst` |
| **NethServer 7.9 [KVM]** | `vzdump-qemu-100-2023_08_28-04_48_32.vma.zst` |
| **Oracle Linux 8 [KVM]** | `vzdump-qemu-100-2023_08_30-03_44_02.vma.zst` |

> **Tip:** The `[XLC]` and `[LXC]` markers in the names identify the container type — they are cosmetic labels, not functional. `vzdump-qemu-*` files are Proxmox VM backups created with `vzdump` and are valid KVM templates.

> **Note:** **GoPanel (AlmaLinux 9)** is a pre-built template with the GoAdmio-compatible control stack pre-installed — useful for VPS customers who need a ready-to-use hosting environment.

---

## How to Add a Distro

1. **Upload the template file** to each Proxmox node where it will be used — via the Proxmox web UI (*local storage → CT Templates → Upload*, or *local storage → Backups → Upload* for `.vma.zst`), or with `pveam`/`pvesm` from the node's shell.
2. Open **Admin Panel → Virtualization → Add/Modify Distros**.
3. **Distro Name** — enter the label customers will see (e.g. `Ubuntu 24.04 [LXC]`).
4. **File Name** — enter the exact filename of the uploaded template (e.g. `ubuntu-24.04.tar.zst`).
5. Click **Create**.
6. The distro appears in the table. By default it is **Active** — toggle it off if it should not be offered yet.

> **Note:** GoAdmio records the file **reference**, not the file itself. If a distro is Active but the file is missing on a Proxmox node, VPS creation on that node fails with a template-not-found error.

---

## Editing a Distro

Click **Edit** on any row to open the distro in the form.

| Field | Can change? | Effect |
|---|---|---|
| **Distro Name** | Yes | Updates the label shown to customers. Existing VPSs are **not** renamed — the change affects only future VPS creation and the label shown in this table. |
| **File Name** | Yes | Changes which template file is deployed. Existing VPSs continue running with their original template — the change affects only future VPSs. |
| **Active** | Separately (toggle) | Turn the distro on or off without editing the form. |

> **Note:** Editing a distro does **not** rebuild or migrate existing VPSs. Changing the file name affects only **new** VPSs created from this distro after the change.

---

## Activating and Deactivating a Distro

The **Active** toggle is the safest way to retire a distro:

1. Click the toggle next to the distro.
2. The page reloads with the new state — no confirmation is required.
3. **Inactive** distros do not appear in the OS choice when creating a VPS.

Use **Inactive** instead of **Delete** when:

- You want to hide an OS from customers without losing the record.
- You want to keep the mapping intact for existing VPSs.
- You may re-enable the distro later without re-entering the file name.

> **Tip:** Deactivating is **reversible**; deleting is not. Hide first, delete later once no VPS uses the distro.

---

## Deleting a Distro

Click **Delete** on any row.

> **Warning:** Deleting a distro removes the **record** from GoAdmio but does **not** delete the template file from the Proxmox node, and does **not** affect running VPSs already created from it. However:
>
> - The distro no longer appears when creating new VPSs.
> - To restore it, you must re-create the record with the exact same file name.
> - If a VPS **customer** later needs a rebuild from this distro, it will be unavailable.

Delete only when no future VPS will need the template. Otherwise, **deactivate** it.

---

## Restore Default

Click **Restore Default** at the top of the page to re-populate the built-in distro list.

> **Warning:** **Restore Default does not de-duplicate.** If the distro records already exist (as they do on a fresh install), clicking **Restore Default** creates a **second copy** of every default distro — you will see `AlmaLinux 8 [KVM]` twice, and so on. Use it only when:
>
> - The default distro records have been deleted and you need them back.
> - You are recovering from a corrupted distro table.

On a system where the defaults are already present, **do not** click **Restore Default** unless you intend to clean up duplicates afterward.

---

## Relationship to Other Virtualization Pages

| Page | Relationship |
|---|---|
| **[Add/Modify Servers](Add-Modify-Servers)** | The Proxmox nodes where the distro templates must be uploaded. |
| **[Add/Modify Plans](Add-Modify-Plans)** | Plans define CPU/RAM/disk; distros define the OS. A VPS is a **plan + distro**. |
| **[Add/Modify VPS(s)](Add-Modify-VPS)** | Creates VPSs — one plan, one distro, one server. |
| **[VPS Customers](VPS-Customers)** | End users who receive the VPSs. |

---

## Troubleshooting

### A distro is Active but VPS creation fails

- Confirm the **File Name** matches the exact template filename on the Proxmox node — case-sensitive.
- Confirm the template is in the node's **CT Templates** storage (for `.tar.zst`) or **Backups** storage (for `.vma.zst`).
- Confirm the node has enough free disk space to clone the template.

### Default distros appear twice after Restore Default

This is expected — Restore Default does not de-duplicate. Delete the duplicate records (keep one of each) and leave Restore Default untouched.

### Distro does not appear when creating a VPS

- Confirm the distro is **Active** (toggle is on).
- Confirm the **Available Plans** of the target server in [Add/Modify Servers](Add-Modify-Servers) are compatible with the plan the VPS is using.

### Template file missing on one node but present on another

Each Proxmox node must have its **own copy** of every template it hosts. Uploading to one node does not propagate to the others. Either upload the missing template to the affected node, or restrict VPS creation to nodes that have the template.

### `pveversion` fails on the node

The node is not a working Proxmox host — see [Add/Modify Servers](Add-Modify-Servers) → *Requirements Before Adding a Server*.

---

## Related Pages

| Page | Why |
|---|---|
| [Virtualization](Virtualization) | Module overview, requirements, and root-password rules. |
| [Add/Modify Servers](Add-Modify-Servers) | The Proxmox nodes the templates are deployed on. |
| [Add/Modify Plans](Add-Modify-Plans) | Define the resource packages that pair with distros. |
| [Add/Modify VPS(s)](Add-Modify-VPS) | Create VPSs from a plan + distro combination. |
| [VPS Customers](VPS-Customers) | Assign VPSs to end users. |
| [Server Information](Server-Information) | Check disk usage on the control server before uploading large templates. |
| [Terminal](Terminal) | Upload templates with `pveam`/`pvesm` on each Proxmox node. |
| [Ports in Use](Ports-In-Use) | Confirm the Proxmox API port (default 8006) is reachable. |

---

## Notes

- **Physical hardware only** — the feature does not work on a VPS or cloud instance.
- **Two formats supported** — **LXC** container templates (`.tar.zst`) and **KVM** virtual-machine images (`.vma.zst`).
- **The `[XLC]` / `[LXC]` / `[KVM]` markers are labels**, not functional switches — the file extension is what determines the type.
- **GoAdmio does not upload templates** — the file must already exist on each Proxmox node. The **File Name** is a reference, not a copy.
- **The Active toggle is immediate** — no confirmation dialog; the page reloads with the new state.
- **Deactivating is reversible; deleting is not** — prefer **Active: off** over **Delete** when unsure.
- **Editing a distro affects only future VPSs** — existing VPSs are not rebuilt or renamed.
- **Restore Default does not de-duplicate** — clicking it on a system where the defaults already exist creates duplicate records.
- **The default set includes 35 distros** — 13 LXC templates and 7 KVM images listed here, plus additional entries on page 2 of the table.
- **GoPanel (AlmaLinux 9)** ships as a pre-built template with the GoAdmio-compatible stack — useful for VPS customers who need a ready hosting environment.