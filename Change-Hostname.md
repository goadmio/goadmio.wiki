# Change Hostname

This page explains how to change the server's **hostname** in GoAdmio. The hostname is the fully qualified domain name (FQDN) that identifies the server — for example, `mail.gopanel.org` or `server1.example.com`.

Location: **Admin Panel → Networking Setup → Change Hostname**

---

## Overview

The **hostname** is the name the server uses to identify itself on the network. It appears in:

- The shell prompt (`root@hostname`)
- Mail headers (the `HELO`/`EHLO` name that mail servers see)
- Log entries
- Reverse DNS lookups

GoAdmio recommends a hostname that looks like a **mail hostname** — typically `mail.yourdomain.com` or `server.yourdomain.com` — because it is used by the mail server when identifying itself to other mail servers.

> **Important:** Before changing the hostname, the hostname's **A record must point to your server's IP address**. If it does not, mail may be marked as spam and other services may misbehave.

---

## Prerequisites

Before changing the hostname:

1. The **A record** for the new hostname points to this server's public IP. See [DNS Manager](DNS-Manager).
2. The **reverse DNS (PTR)** for the server IP points back to the same hostname. Most hosting providers let you set rDNS in their control panel.
3. You have **root access** to the server.

> **Note:** The info banner on this page reminds you: *"Before changing hostname, make sure that hostname A record is pointed to your server IP address."* This is not just advice — mail deliverability depends on it.

---

## Form Fields

| Field | Description | Example |
|---|---|---|
| **Hostname** | The server's fully qualified hostname. Must contain at least two dots (e.g., `smtp.example.com`). | `mail.gopanel.org` |

> **Note:** The hostname must match the validation pattern — a valid FQDN with at least two dots. Invalid values are rejected.

---

## Change the Hostname

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Networking Setup → Change Hostname**.
3. Enter the new **Hostname** (e.g., `mail.example.com`).
4. Confirm the A record and reverse DNS are correct (see Prerequisites).
5. Click **Save**.

The hostname is changed on the server. Services that depend on it (mail, logs) may need a restart — see [Restart Mail](Restart-Mail).

---

## Restore Default

The **Restore Default** button resets the hostname to GoAdmio's built-in default.

> **Warning:** This may set a generic hostname that does not match your domain or reverse DNS. Only use it if you intend to return to the panel's default, and verify reverse DNS afterward.

---

## Reverse DNS Mismatch

The page may show a red warning such as:
