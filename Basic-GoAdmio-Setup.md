# Basic GoAdmio Setup

This page explains the **Basic GoAdmio Setup** screen in the GoAdmio Admin Panel. It covers the server's contact details and a set of global toggles that control email behavior, automatic recovery, root SSH access, remote database access, and the default welcome page.

Location: **Admin Panel → Server Management → Basic GoAdmio Setup**

---

## Overview

**Basic GoAdmio Setup** collects the administrator's contact information and the core on/off switches for the panel. It is one of the first screens to configure after installing GoAdmio.

Settings here fall into two groups:

- **Contact Information** — admin email, admin mobile, cron email
- **Feature toggles** — email notifications, junk filtering, auto-heal, root login, remote MariaDB, welcome page

Changes are applied when you click **Save**.

---

## Contact Information

| Field | Description | Example |
|---|---|---|
| **Administrator Email** | One or more email addresses that receive admin notifications. Separate multiple addresses with commas. Required. | `m@cairohost.com` |
| **Administrator Mobile** | One or more phone numbers for admin alerts. Separate with commas. Must start with `+` and digits. Required. | `+20100000000` |
| **Cron Email** | Email address that receives cron job output and scheduled-task reports. Optional. | *(blank)* |

> **Tip:** Use a **role address** (e.g., `admin@yourdomain.com`) rather than a personal mailbox for **Administrator Email**, so alerts keep reaching the right person if staff changes.

> **Note:** **Administrator Mobile** must match the pattern `+<digits>` and may list several numbers separated by commas — e.g., `+201006931666,+201111144055`.

---

## Feature Toggles

Each option below is a checkbox. A checked box means the feature is **enabled**.

| Option | Default | What it does |
|---|---|---|
| **Send IMAP Configuration to New Email Users** | ✅ On | Emails IMAP/SMTP client settings to each new mailbox owner, so they can configure Outlook, Thunderbird, or a phone without manual setup. |
| **Enable Junk Mail Filter** | ⬜ Off | Turns on server-side spam/junk filtering for incoming mail. See [Email Content Filtering](Email-Content-Filtering) and [IP Spam Filter](IP-Spam-Filter). |
| **Enable Auto-Heal** | ✅ On | Automatically recovers services from crashes, reducing downtime. See [Service Status](Service-Status). |
| **Enable PermitRootLogin** | ✅ On | Allows root SSH login. Turning it off forces admins to log in as a normal user and `su`/`sudo`. See [SSH Port](SSH-Port) and [Manage Shell Access](Manage-Shell-Access). |
| **Remote MariaDB Database Access** | ⬜ Off | Allows database connections from remote hosts. Enable only if you need external DB clients; leaving it off is safer. See [MySQL Databases](MySQL-Databases). |
| **Enable Welcome Page** | ✅ On | Serves GoAdmio's default welcome page for new or empty sites. Disable to avoid showing a placeholder page on live domains. |

> **Warning:** **Enable PermitRootLogin** is convenient but increases SSH attack surface. If your server is internet-facing, consider disabling it and using key-based SSH access as a normal user. See [Manage Shell Access](Manage-Shell-Access).

> **Warning:** **Remote MariaDB Database Access** exposes the database port to the network. Enable it only when required, and restrict access with a firewall — see [IP Blocker](IP-Blocker).

---

## How to Configure

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Server Management → Basic GoAdmio Setup**.
3. Fill in the **Contact Information** fields.
4. Tick or untick the feature toggles as needed.
5. Click **Save** to apply.

---

## Field Notes

### Administrator Email
Comma-separated list. Required. Used for admin alerts, expiry warnings, and system notices. Keep it valid — an unreachable address means missed alerts.

### Administrator Mobile
Comma-separated list of phone numbers in international format (`+<country><number>`). Required. Used for urgent alerts where SMS is configured.

### Cron Email
Optional. Where cron output is sent. Useful for catching failed scheduled jobs — see [Cron Jobs](Cron-Jobs).

### Junk Mail Filter vs. IP Spam Filter
**Enable Junk Mail Filter** is the global on/off for message-content spam filtering. For IP- and sender-based blocking, see [IP Spam Filter](IP-Spam-Filter). For message-content rules, see [Email Content Filtering](Email-Content-Filtering).

### Auto-Heal
When on, GoAdmio monitors services and restarts any that crash. This is the "Stability" behavior advertised on the GoAdmio site. Check current state under [Service Status](Service-Status).

### Welcome Page
When on, a domain with no content shows a GoAdmio placeholder page. Disable this once you start deploying real sites so visitors don't see the placeholder.

---

## Related

- [Server Information](Server-Information)
- [Notification Settings](Notification-Settings)
- [Service Status](Service-Status)
- [SSH Port](SSH-Port)
- [Manage Shell Access](Manage-Shell-Access)
- [MySQL Databases](MySQL-Databases)
- [Email Content Filtering](Email-Content-Filtering)
- [IP Spam Filter](IP-Spam-Filter)
- [Cron Jobs](Cron-Jobs)
- [Command Reference](Command-Reference)

---

*Need to script setup changes? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*