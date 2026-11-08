# Basic GoAdmio Setup

This page explains the **Basic GoAdmio Setup** page in the Admin Panel. It is the first configuration screen after installation and controls the core contact details for the server administrator.

Location: **Admin Panel → Server Management → Basic GoAdmio Setup**

---

## Overview

The **Basic GoAdmio Setup** page holds the administrator's contact information. GoAdmio uses these details for:

- System notifications and alerts (disk usage, service failures, security events)
- Password reset and account recovery for the admin account
- Cron job output and scheduled task reports
- Support and diagnostic messages sent from the server

These values should be set immediately after installation and kept up to date.

---

## Fields

### Contact Information

| Field | Description | Example |
|---|---|---|
| **Administrator Email** | Primary email address for the server administrator. All critical system notifications are sent here. | `m@cairohost.com` |
| **Administrator Mobile** | Mobile number for the administrator. Used for SMS alerts if an SMS gateway is configured. | `+20100000000` |
| **Cron Email** | Email address that receives output from scheduled cron jobs. If left empty, cron output is sent to the Administrator Email. | `cron@cairohost.com` |

> **Note:** The **Administrator Email** must be a valid, monitored address. GoAdmio sends security alerts, backup results, and service failure notifications here. Use a mailbox you check regularly — not a no-reply address.

> **Tip:** The **Cron Email** can be set to a separate address to keep cron output out of your main inbox. If you run many scheduled jobs, a dedicated mailbox is recommended.

---

## How to Update

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Server Management → Basic GoAdmio Setup**.
3. Update the fields:
   - Administrator Email
   - Administrator Mobile
   - Cron Email
4. Click **Save**.

Changes take effect immediately. No service restart is required.

---

## Related Settings

- [Notification Settings](Notification-Settings) — control which events trigger alerts and where they are delivered
- [Change Admin Password](Change-Admin-Password) — update the admin panel password
- [Change Root Password](Change-Root-Password) — update the server root password
- [Server Information](Server-Information) — view hostname, OS, and server details
- [Cron Jobs](Cron-Jobs) — manage scheduled tasks that send output to the Cron Email

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| Not receiving system alerts | Administrator Email is invalid or filtered | Verify the address and check spam filters |
| Cron output not arriving | Cron Email empty and Administrator Email unmonitored | Set a valid Cron Email or check the admin inbox |
| SMS alerts not delivered | No SMS gateway configured | Configure an SMS provider under [Notification Settings](Notification-Settings) |

---

*Last updated: 2026-11-08*