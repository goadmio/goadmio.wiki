# Add/Modify Servers

This page registers **physical server hardware** in GoAdmio's Virtualization module. A registered server is the Proxmox host that will run VPS instances — every VPS action (create, resize, stop, start, destroy) is executed on the Proxmox node registered here.

Location: **Admin Panel → Virtualization → Add/Modify Servers**

> **Hardware requirement:** This feature is supported **only on physical server hardware** and **will not function on VPS (Virtual Private Server) or cloud-based environments**. The server you register here must be a dedicated bare-metal machine with Proxmox VE installed.

---

## Requirements Before Adding a Server

Every server added here **must** meet the following conditions. GoAdmio will reject the server, or fail on every subsequent action, if any is missing.

### 1. Physical hardware, not a VPS or cloud instance

The target must be **bare-metal physical hardware**. GoAdmio's Virtualization module does not work when GoAdmio itself — or the Proxmox node — runs inside a VPS or a cloud environment. The page displays this constraint as an info banner at the top:

> This feature is supported only on physical server hardware and will not function on VPS (Virtual Private Server) or cloud-based environments.

### 2. Proxmox VE must be installed

The target host must be a working **Proxmox VE** node. GoAdmio communicates with it over the **Proxmox API**, not raw SSH.

Verify on the target:

```bash
pveversion
```

If the command is not found, Proxmox is not installed — the server **cannot** be added.

### 3. The root password must match the GoAdmio control server

Every Proxmox server must use the **same root password** as the GoAdmio control server. GoAdmio authenticates to each node with that password; if it differs, registration and every subsequent action fail.

### 4. Change the root password through GoAdmio — never with `passwd`

Because the password is shared across all servers, it must be changed through GoAdmio so the change propagates:

| Method | ✅ / ❌ | Result |
|---|---|---|
| **Server Management → Change Root Password** (panel) | ✅ Correct | Propagates to every registered Proxmox server |
| `/go/root <New Root Password>` (SSH) | ✅ Correct | Same propagation as the panel |
| `passwd` (SSH) | ❌ **Forbidden** | Changes only the local server — breaks the integration |

> **Warning:** Running `passwd` on any registered server causes GoAdmio to lose authentication against it. Every Virtualization action on that node will fail with an authentication error. Fix by running `/go/root <password>` on the control server.

---

## What the Page Shows

### Header actions

| Element | Description |
|---|---|
| **Update Disk Usage** | Refreshes the **Disk Usage** column for every registered server — re-reads the current usage from each Proxmox node and updates the table. |
| **Info banner** | States that the feature requires physical server hardware — VPS and cloud environments are not supported. |

### Add Server form

| Field | Type | Rules | Notes |
|---|---|---|---|
| **Server Name** | Text | Max **100** characters | A display label for the Proxmox node |
| **Server IP** | Text | Max **100** characters | The address GoAdmio uses to reach the Proxmox API |
| **Subnet** | Text | Max **15** characters | IPv4 subnet mask (e.g. `255.255.255.0`) |
| **CIDR** | Text | Max **2** characters | CIDR prefix length (e.g. `24`) — combined with Subnet as `Subnet / CIDR` |
| **Location** | Text | Max **50** characters | Free-form label for physical location (e.g. `Frankfurt DC1`) |
| **Hard Disk Type** | Dropdown | — | **SATA HDD**, **SSD**, or **NVMe SSD** — placeholder is **Select Harddisk Type** |
| **Available Plans** | Checkboxes | — | The plans the server is allowed to host — see [Add/Modify Plans](Add-Modify-Plans). Defaults list `DE-VPS XS` through `DE-VPS-NVME XXL`. |
| **Disk Space** | Number | **1 – 1,000,000** GB | The total storage capacity of the Proxmox host, in GB |
| **Add Server** | Button | — | Registers the server and verifies connectivity |

> **Note:** There is **no API-port field** and **no password field** on this page. The Proxmox API is reached on the default port **8006**, and authentication uses the shared root password configured through **Server Management → Change Root Password**.

### Search

A full-width search bar sits above the table, right-aligned.

| Action | Effect |
|---|---|
| **Type** | Filters the visible rows as you type |
| **Press Enter** (or click the magnifier) | Submits the search to the server (`POST` to `server.php`) |
| **Clear the field** | Restores the full list |

### Servers table

Every column header is a **sort link** — clicking it re-orders the table by that column.

| Column | Sortable | Description |
|---|---|---|
| **Server Name** | Yes | The display label for the Proxmox node. |
| **Server IP** | Yes | The address of the Proxmox API. |
| **Hard Disk Type** | Yes | The storage type — SATA HDD, SSD, or NVMe SSD. |
| **Disk Usage** | Yes | Current disk usage on the node. |
| **Memory Usage** | Yes | Current memory usage on the node. |
| **Assigned VPS** | Yes (sorts by Memory Usage) | The number of VPS instances running on the node. |
| *(Action column)* | — | Reserved — currently empty. |

> **Note:** The **Assigned VPS** column sorts by **Memory Usage**, not by the VPS count — this is a copy-paste error in the current build (`OrderBy=MemoryUsage` is used in both column headers). Sorting by **Assigned VPS** therefore produces a memory-ordered result, not a count-ordered one.

### Empty state

When no servers exist (or the search matches nothing), the footer shows:

```
Showing 0 of 0 records.
```

The table renders **zero rows**. No placeholder row is shown.

---

## How to Add a Server

1. On the **target server**, confirm it is **physical hardware** — not a VPS or cloud instance.
2. On the **target server**, verify Proxmox is installed:

   ```bash
   pveversion
   ```

3. Confirm the target's root password **matches the GoAdmio control server**. If it differs, change it through **Server Management → Change Root Password** in the panel or `/go/root <New Root Password>` from the control server — **never** with `passwd`.
4. In GoAdmio, open **Admin Panel → Virtualization → Add/Modify Servers**.
5. Fill the form:

   | Field | Example |
   |---|---|
   | **Server Name** | `pve-fra-01` |
   | **Server IP** | `10.0.0.11` |
   | **Subnet / CIDR** | `255.255.255.0` / `24` |
   | **Location** | `Frankfurt DC1` |
   | **Hard Disk Type** | `NVMe SSD` |
   | **Available Plans** | Tick the plans the node may host |
   | **Disk Space** | `2000` (GB) |

6. Click **Add Server**.
7. Confirm the new server appears in the table with its current **Disk Usage**, **Memory Usage**, and **Assigned VPS** counts.
8. Click **Update Disk Usage** to refresh the disk figures if the initial read looks stale.

---

## Verifying Connectivity

From the **GoAdmio control server**, confirm the Proxmox API is reachable:

```bash
curl -k https://<server-ip>:8006/api2/json/version
```

A working Proxmox node responds with a JSON payload containing the version. If it times out or returns 401:

| Result | Cause | Fix |
|---|---|---|
| Timeout | Firewall blocks port 8006 | Open the port between control server and Proxmox node |
| `401 Unauthorized` | Root password mismatch | Re-sync the password with `/go/root` from the control server |
| `404` | Wrong path or Proxmox not installed | Confirm `pveversion` on the target |
| TLS error | Self-signed certificate | Confirm `-k` is being used; the panel uses `--insecure` internally for Proxmox |

---

## Modifying a Server

Select the server in the table (via the row's action) and change:

- **Server Name** — label only, no functional impact.
- **Server IP** — if the node's address changes, update it here. Existing VPSs continue running on the node; the panel just needs the new address.
- **Subnet / CIDR** — if the node's network configuration changed.
- **Location** — free-form label.
- **Hard Disk Type** — if the storage hardware was upgraded or replaced.
- **Available Plans** — tick or untick the plans the node may host.
- **Disk Space** — if the node's total storage changed.

> **Note:** The **root password** is **not** editable on this page. It is shared across every server and is changed only through **Server Management → Change Root Password** or `/go/root`.

---

## Refreshing Disk Usage

Click **Update Disk Usage** at the top of the page to re-read the current disk usage from every registered node.

| When to use it | Why |
|---|---|
| After adding a new server | Confirm the initial disk figure was read correctly |
| After a large VPS is created or deleted | The displayed usage is a cached snapshot, not a live gauge |
| After moving storage between pools | The usage figures need to be re-read from Proxmox |
| When the panel and Proxmox disagree | Confirms whether the panel is stale or the node has changed |

> **Tip:** **Disk Usage** and **Memory Usage** are **snapshots** — they are not updated continuously. Click **Update Disk Usage** whenever you need accurate figures.

---

## Removing a Server

Removing a server from GoAdmio **does not** stop, delete, or modify the VPS instances running on that Proxmox node. It only removes the panel's ability to manage them.

Before removing:

1. Confirm no VPS customers still own instances on that node — see [VPS Customers](VPS-Customers).
2. Migrate or back up any VPSs that must be preserved — see [Add/Modify VPS(s)](Add-Modify-VPS).
3. Only then remove the server from the panel.

> **Warning:** Removing a server with active VPS customers leaves those customers with instances that GoAdmio can no longer manage — reboots, resizes, and backups all fail once the server is gone.

---

## Troubleshooting

### Server shows unreachable after adding

- Confirm the target is **physical hardware**, not a VPS or cloud instance — this is a hard requirement.
- Check `pveversion` on the target — Proxmox must be installed.
- Confirm the root password matches the GoAdmio control server's password.
- Verify port **8006** is open between the control server and the node.

### Server was reachable, now authentication fails

The root password changed on the node — most likely because `passwd` was used locally. Re-sync from the control server:

```bash
/go/root '<current root password>'
```

### VPS actions fail with API errors

The Proxmox API is returning an error. Check:

- The server is still reachable.
- The Proxmox node has enough free resources for the requested action.
- The Proxmox node is not in maintenance mode.

### Disk Usage does not update

Click **Update Disk Usage** — the values are snapshots, not live gauges. If the figure still does not change, confirm the Proxmox node responds to the API (see *Verifying Connectivity*).

### Cannot change the root password from the server's SSH

Correct — do not use `passwd`. Change it from the **GoAdmio Admin Panel** (Server Management → Change Root Password) or with `/go/root <New Root Password>` from the **control server**.

---

## Related Pages

| Page | Why |
|---|---|
| [Virtualization](Virtualization) | Overview of the module, requirements, and password rules. |
| [Add/Modify Distros](Add-Modify-Distros) | Upload the OS templates used when creating VPSs on this server. |
| [Add/Modify Plans](Add-Modify-Plans) | Define the plans listed in the **Available Plans** checkboxes on this page. |
| [Add/Modify VPS(s)](Add-Modify-VPS) | Create and manage VPS instances on this server. |
| [VPS Customers](VPS-Customers) | Assign VPS instances to end users. |
| [Change Root Password](Change-Root-Password) | The supported way to change the shared root password. |
| [Ports in Use](Ports-In-Use) | Confirm port 8006 is listening on the Proxmox node. |
| [Server Information](Server-Information) | Confirm the GoAdmio control server's hostname and IP. |
| [Terminal](Terminal) | Run `/go/root` and `pveversion` when troubleshooting. |

---

## Notes

- **Physical hardware only** — the feature does not work on a VPS or cloud instance. This is enforced by the module and stated in the info banner on the page.
- **Proxmox VE must be installed** on every server added here — `pveversion` must succeed on the target.
- **The root password must match the GoAdmio control server's password** — divergence breaks every action.
- **Never use `passwd`** on a registered server — use **Server Management → Change Root Password** in the panel, or `/go/root <New Root Password>` from SSH on the control server.
- **The root password is not editable on this page** — it is changed through the panel or `/go/root` so the change propagates.
- **No API-port field** — the Proxmox API is reached on the default port **8006**.
- **`Subnet` + `CIDR`** are two separate fields combined as `Subnet / CIDR` — both must be filled to describe the node's network.
- **Available Plans** are the plans defined in [Add/Modify Plans](Add-Modify-Plans) — a plan must exist before it can be ticked here.
- **Disk Usage and Memory Usage are snapshots** — click **Update Disk Usage** to refresh them.
- **The Assigned VPS column sorts by Memory Usage**, not by VPS count — a copy-paste error in the current build.
- **Removing a server does not affect the VPS instances** — they keep running on the Proxmox node, but GoAdmio can no longer manage them.
- **Test one server first** — add a single Proxmox node, create a test VPS, confirm create/stop/start/destroy all work before adding more.