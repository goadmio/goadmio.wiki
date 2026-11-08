# Terminal

This page explains the **Terminal** feature in GoAdmio. It provides a web-based SSH client that lets you access the server's command line directly from the browser — no separate SSH client required.

Location: **Admin Panel → Security → Terminal**  
Direct URL: **http://<server-ip>:2222** (e.g., `http://161.97.154.191:2222`)  
Location (User Panel): **Security → Terminal** (if enabled for the account)

---

## Overview

The **Terminal** is a fully functional SSH client embedded in the GoAdmio panel. It connects to the server over SSH and gives you a shell session in the browser — useful for:

- **Quick command-line tasks** — check logs, restart services, run `/go/` commands
- **Troubleshooting** — when the panel's graphical tools are insufficient
- **File inspection** — view, edit, and manage files via `nano`, `vim`, or `cat`
- **Database work** — run `mariadb` or `mariadb-dump` directly
- **Script execution** — run shell scripts or PHP CLI commands
- **No local SSH client needed** — works from any browser, including mobile

> **Important:** The Terminal gives **full shell access** to the server. Anyone with access can run any command the connected user is allowed to run. Treat this like SSH itself — protect it with strong credentials and, ideally, 2FA.

---

## How to Access

### Via the panel

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Security → Terminal**.

The terminal opens in the browser with a shell session.

### Via the direct URL

GoAdmio exposes a standalone terminal at:
