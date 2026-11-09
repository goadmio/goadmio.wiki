# Domain Aliases

This page explains how to create and manage **domain aliases** in GoAdmio. A domain alias (also called a **parked domain**) lets an additional domain name point to the same website as an existing domain — without creating a new hosting account or a separate document root.

Location: **Admin Panel → Domains → Domain Aliases**  
Location (User Panel): **Domains → Domain Aliases**

---

## Overview

A **domain alias** makes a second domain serve the exact same content as the primary domain. For example, if `example.com` is the primary domain, you can add `example.net` as an alias so that visitors to `example.net` see the same site.

Domain aliases are useful for:

- Protecting brand variations (e.g., `yourbrand.com` and `yourbrand.net`)
- Redirecting old domains to a new one
- Making a site reachable under multiple names

A domain alias **does not** get its own document root, email, or separate files — it simply points to the existing site.

> **Note:** A domain alias is different from a **subdomain** (which has its own document root) and an **addon domain** (which is a completely separate domain with its own content). See the comparison below.

---

## Domain Alias vs. Subdomain vs. Addon Domain

| Feature | Domain Alias (Parked) | Subdomain | Addon Domain |
|---|---|---|---|
| **Example** | `alias.com` → `example.com` | `blog.example.com` | `otherdomain.com` |
| **Own document root** | ❌ No (serves the primary site) | ✅ Yes | ✅ Yes |
| **Own email** | ❌ No | ⚠️ Sometimes | ✅ Yes |
| **Own DNS zone** | ❌ Points to primary | ❌ Part of primary zone | ✅ Yes |
| **Typical use** | Branding, alternate domains | Sections of a site, staging | Hosting a second domain |

---

## Prerequisites

Before adding a domain alias:

1. The **primary domain** exists on the account and is active.
2. The alias domain's **DNS** points to the server (or to the same IP as the primary domain).
3. The account's package allows **alias (parked) domains** — see **Max Alias Domains** in [Add/Modify Packages](Add-Modify-Packages) or [Modify Account](Modify-Account).
4. The account is **not suspended** — see [Suspend Account](Suspend-Account).

> **Tip:** If **Max Alias Domains** is set to `0` on the account's package, the alias will be rejected. Raise the limit first.

---

## Create a Domain Alias

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Domains → Domain Aliases**.
3. In **Domain Alias Name**, enter the alias domain (e.g., `myalias.com`).
4. From the **Domain** dropdown, select the existing domain the alias should point to (e.g., `bedorandsheroq.net`).
5. Click **Save**.

The alias is created and appears in the list below the form.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Domains → Domain Aliases**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Domain Alias Name** | The alias domain to add (e.g., `myalias.com`). | Must be a valid domain name. |
| **Domain** | The existing domain the alias will point to. | Select from the dropdown of domains on the account. |

> **Tip:** The alias domain should already have its DNS pointed at the server (or at the same IP as the primary domain). If DNS is not set up, the alias will not resolve.

---

## Existing Domain Aliases

Below the form, the page lists all aliases currently configured:

| Column | Description |
|---|---|
| **Domain Alias Name** | The alias domain (e.g., `myalias.com`). |
| **Domain** | The primary domain it points to. |
| **Created Date** | When the alias was created. |

The footer shows how many records exist, e.g., *"Showing 0 of 0 records."*

> **Note:** To remove an alias, use the action provided in the list (if available in your version).

---

## Search for an Alias

Use the **Search** box at the top of the list:

1. Type part of an alias or domain name.
2. The table filters as you type.
3. Press **Enter** or click the search icon to submit.

---

## After Creating

- **DNS:** Confirm the alias domain resolves to the server. See [DNS Manager](DNS-Manager).
- **SSL:** Install a certificate for the alias domain if you need HTTPS — see [Install Free SSL Certificate](Install-Free-SSL).
- **Redirects:** If you want the alias to redirect to the primary domain (rather than serve the same content), configure a redirect — see [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS) or use the alias's web configuration.

> **Warning:** A domain alias serves the **same content** as the primary domain. If you need different content, use an **addon domain** or a **subdomain** instead.

---

## Via CLI

GoAdmio provides command-line tools for domain management. See [Command Reference](Command-Reference) for the current command list.

---

## Related

- [Addon Domains](Addon-Domains)
- [Create Subdomain](Create-Subdomain)
- [DNS Manager](DNS-Manager)
- [Install Free SSL Certificate](Install-Free-SSL)
- [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS)
- [Add/Modify Packages](Add-Modify-Packages)
- [Modify Account](Modify-Account)
- [Command Reference](Command-Reference)

---

*Need to script alias creation? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*