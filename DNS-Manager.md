# DNS Manager

This page explains the **DNS Manager** in GoAdmio. It is the central interface for viewing and editing DNS zones for domains hosted on the server.

Location: **Admin Panel → Domains → DNS Manager**  
Location (User Panel): **Domains → DNS Manager**

---

## Overview

The DNS Manager in GoAdmio corresponds to the **Zone Editor** feature. It allows you to manage DNS records for any domain on the server, including A, AAAA, CNAME, MX, TXT, and other record types [citation:3][citation:8].

DNS zones are created automatically when a new account is created. The DNS Manager lets you inspect and modify those zones without editing zone files directly.

---

## What You Can Do

- View all DNS zones on the server
- Add, edit, and delete individual DNS records
- Reset a zone to its default record set
- Manage records for multiple domains from one screen
- Integrate with Cloudflare for external DNS management

---

## Managing Records

### Add a Record

1. Open **DNS Manager**.
2. Select the domain (zone) you want to edit.
3. Click **Add Record**.
4. Choose the record type (A, AAAA, CNAME, MX, TXT, etc.).
5. Fill in the required fields (name, value, TTL, priority for MX).
6. Click **Save**.

### Edit a Record

1. Locate the record in the zone list.
2. Click **Edit** next to the record.
3. Modify the value or TTL.
4. Click **Save**.

### Delete a Record

1. Locate the record.
2. Click **Delete**.
3. Confirm the deletion.

> **Warning:** Deleting essential records (A, MX) can break website access or email delivery. Export or note the current values before making changes.

---

## Reset a DNS Zone

The DNS Manager includes a reset option that removes all custom records and recreates the standard default set for the domain.

**Via panel:**  
Use the **Reset Zone** action in DNS Manager.

**Via CLI:**
```bash
# Reset a single domain
/go/zone domain.com reset

# Reset all domains
/go/zone all reset