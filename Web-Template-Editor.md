# Web Template Editor

This page explains the **Web Template Editor** in the GoAdmio Admin Panel. It lets you customize the HTML pages that GoAdmio shows to visitors when a website is **not** available — for example, when an account is suspended, over quota, or expired.

Location: **Admin Panel → Accounts & Plans → Web Template Editor**

---

## Overview

When a hosting account cannot serve its website, GoAdmio displays a **system page** instead of the customer's content. These pages are shown for common statuses:

- Default Web Page (when no site is configured yet)
- Account Suspended
- Disk Quota Exceeded
- Bandwidth Limit Exceeded
- Account Unpublished
- Hosting Expired

The **Web Template Editor** lets you replace the default system pages with your own branded HTML. This is useful for hosters who want consistent branding, support links, or billing instructions across all customer sites.

> **Note:** These templates are **server-level defaults**. They are not per-account. If you want to customize the message for a specific customer, edit the template and include dynamic placeholders where GoAdmio supports them.

---

## Templates Available

The editor exposes one tab or field per status page. Each one is a full HTML document or fragment.

| Template | Shown when |
|---|---|
| **Default Website Page** | The domain is configured but no `index` file exists |
| **Account Suspended** | The account has been suspended (see [Suspend Account](Suspend-Account)) |
| **Disk Quota Exceeded** | The account has exceeded its disk quota (see [Show Accounts Over Quota](Accounts-Over-Quota)) |
| **Bandwidth Limit Exceeded** | The account has exceeded its monthly bandwidth limit |
| **Account Unpublished** | The account exists but is not published / not live |
| **Hosting Expired** | The hosting plan has expired |

> **Tip:** If you offer reseller hosting, consider making the suspension page include a support link and payment instructions to help customers resolve the issue quickly.

---

## What Each Template Contains

### Default Website Page

Shown when a domain is reachable but no `index` file is present in its document root.

Default content is a centered message like:

```html
Default Web Page www.goadmio.com