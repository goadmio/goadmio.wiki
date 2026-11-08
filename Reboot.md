# Reboot

This page explains the **Reboot** feature in GoAdmio. It lets you reboot the server immediately or schedule a reboot for a specific time, and it lets you set the **reboot password** — a separate credential used only for the reboot endpoint.

Location: **Admin Panel → Restart Services → Reboot**

---

## Overview

Rebooting the server stops **every** service, restarts the kernel, and brings everything back up. It is the most disruptive action on the panel — websites, email, FTP, SSH, databases, and DNS are all unavailable during the reboot.

GoAdmio's **Reboot** page provides:

- **Reboot now** — restart the server immediately
- **Delay / Schedule Time** — schedule a reboot for a specific time
- **Reboot Password** — a dedicated password for the reboot endpoint
- **Reboot URL** — a standalone URL for rebooting the server from outside the panel

> **Warning:** A reboot is a **last resort**. Before rebooting, try restarting the specific service that is failing — see [Restart Services](Restart-Apache). Reboot only when:
> - A service cannot be recovered by a restart
> - A kernel update requires it
> - The server is unresponsive
> - A reboot was scheduled for maintenance

---

## What the Page Shows

| Field / Element | Description |
|---|---|
| **Current Time** | The server's current time (e.g., `Sun 8 Nov 2026 11:19 pm`) |
| **Reboot Password** | The dedicated password for the reboot endpoint (e.g., `KtjeRhBRlc2CXEiX`) |
| **Immediately** | Reboot now |
| **Delay** | Add a delay before rebooting |
| **Schedule Time** | Reboot at a specific date and time |
| **Reboot** | Apply the action |

> **Tip:** The **Current Time** is the server's time — not your local time. Use it to calculate the schedule correctly, especially if the server is in a different timezone. See [Server Time](Server-Time).

---

## The Reboot Password

The **Reboot Password** is a **separate credential** used only for the reboot endpoint. It is not the root password, the panel admin password, or any account password.

### What it is for

The reboot endpoint is accessible at:
