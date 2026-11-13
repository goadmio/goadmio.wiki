# Make Primary Domain

This page promotes an **addon domain** to become the **primary domain** of its hosting account. The primary domain is the account's main identity — the domain the control panel, mail server, and website treat as *the* domain for that account. Converting an addon domain to primary changes that identity.

Location: **Admin Panel → Domains → Make Primary Domain**

---

## Overview

Each hosting account has exactly **one primary domain** — the domain the account was created with. Any additional domains attached to the same account are **addon domains** (also called *secondary* or *parked* domains, depending on how they are configured).

An addon domain shares the account's resources — disk space, bandwidth, mailboxes, databases — but it is not the account's identity. This page lets you **swap** that identity: promote an addon domain so it becomes the account's primary domain.

Use this page when:

- A customer wants a different domain to be the "main" domain of their account.
- The original primary domain is being retired, and an addon domain should take its place.
- The account was created with a placeholder domain and the real domain was later added as an addon.
- A rebrand requires a new domain to own the account's identity.

> **Important:** Promoting an addon domain to primary is a **structural change**. It affects which domain owns the account's mail, website root, DNS zone, and — depending on the server configuration — the account's username and home directory path. **Test on a staging account first** before doing this on a production account.

---

## What the Page Shows

### Header

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Domains » Make Primary Domain` — links back to the Domains section. |
| **Title** | **Make Primary Domain** with the conversion icon (`addon-convert.svg`). |
| **Help link** | The `?` in the title opens `https://www.goadmio.com/docs/Make-Primary-Domain`. |

There are **no action buttons** on the page — no refresh, no bulk convert. The page lists the addon domains available for promotion and (once rows exist) provides a per-row action.

### Conversion form

The page wraps its content in a `<form name="CheckForm">` with a hidden **`Action`** field. This is the same pattern used on other panel pages — the form submits a bulk or per-row action to `primary.php` when a row's button is clicked.

| Field | Purpose |
|---|---|
| **`CheckForm`** | The form wrapper — no visible fields |
| **`Action`** | Hidden field set by the per-row action buttons |

> **Note:** In the current empty state, no rows exist, so the form contains only the hidden field and does nothing. Once at least one addon domain exists, the form drives the conversion.

### Addon domains table

| Column | Width | Description |
|---|---|---|
| **Domain** | 30% | The addon domain that can be promoted to primary. |
| **Owner** | 25% | The hosting account that currently owns this addon domain. |
| **Created Date** | 25% | When the addon domain was added to the account. |
| **Action** | 20% | Reserved — the conversion button appears here once rows exist. |

### Empty state

When there are **no addon domains** on the server (or no addon domains are eligible for promotion), the footer shows:

```
Showing 0 of 0 records.
```

The table renders **zero rows**. No placeholder row is shown.

> **Note:** The empty state is common on a fresh server — addon domains must be created first on [Addon Domains](Addon-Domains) before they can be promoted here.

---

## Why "Addon → Primary" Matters

The primary domain is more than a label — it is the account's identity across the server:

| What the primary domain controls | Where it appears |
|---|---|
| **Account username** | Often derived from the primary domain (`example` from `example.com`) |
| **Home directory path** | Typically `/home/<username>/` or `/home/<primary-domain>/` |
| **Mail identity** | The default mail domain and the address used for system notifications |
| **Website document root** | The account's main web root — `/public_html/` is the primary domain's root |
| **DNS zone** | The zone that carries the account's system records |
| **SSL configuration** | The certificate the panel tries to install first |
| **Panel login URL** | Some configurations use the primary domain as the panel URL |

When you promote an addon domain, several of these **change** — or they **stay the same**, depending on how your GoAdmio build handles promotion. This is why testing is essential.

---

## How to Promote an Addon Domain to Primary

Once addon domains exist on the server:

1. Open **Admin Panel → Domains → Make Primary Domain**.
2. Locate the addon domain you want to promote — check **Domain** and **Owner** columns to confirm the right account.
3. In the **Action** column, click the conversion button (once rows exist).
4. Confirm the change if the panel prompts you — many builds require a confirmation because the change is structural.
5. Wait for the operation to complete — promotion may take **seconds to minutes** depending on the server, the number of mailboxes on the addon domain, and whether the panel needs to rebuild DNS or web configuration.

> **Warning:** Do **not** interrupt the page while a promotion is in progress. If the browser shows a spinner or the page reloads, wait for it to finish — interrupting mid-operation can leave the account in a **half-converted state** (see *Troubleshooting*).

---

## Before You Promote

Promotion is safe only if the account is in a known-good state. Check the following **before** clicking the conversion button.

| Check | Why |
|---|---|
| **Back up the account** | Use [Backup Wizard](Backup-Wizard) or [Copy Files and Folders](Copy-Files-Folders) — a promotion that goes wrong may need a restore |
| **Back up the DNS zone** | Use [DNS Manager](DNS-Manager) to record the current records — the zone may change during promotion |
| **Confirm the addon domain's mailboxes** | If the addon domain has mailboxes, note their names — some builds require you to re-create them |
| **Confirm the addon domain's databases** | If the addon domain has databases, note their names — some builds rename them during promotion |
| **Confirm the addon domain's SSL** | If the addon domain has a certificate, the promotion may re-issue it for the new name — see [Check SSL Certificate](Check-SSL-Certificate) |
| **Confirm the customer is informed** | The change affects what their mail client, FTP client, and control panel show — notify them first |
| **Confirm the DNS at the registrar** | The domain's NS records must already point to the server — see [Nameserver Lookup](Nameserver-Lookup) |
| **Test on a staging account** | If possible, run the promotion on a test account with the same structure |

> **Tip:** The safest time to promote is during a **maintenance window** with the customer's mail and web traffic at its lowest — the promotion may briefly interrupt service.

---

## What Happens During Promotion

The exact steps depend on the GoAdmio build and the server configuration, but a typical promotion involves:

| Phase | Effect |
|---|---|
| **Validation** | The panel confirms the addon domain exists, the owner account is healthy, and the domain's DNS points to the server |
| **Account re-key** | The account's identity is updated — if the build derives the username from the primary domain, the username may change |
| **Home directory** | If the home directory is named after the primary domain, it may be renamed — this is the most disruptive part |
| **Mail reconfiguration** | The mail domain changes — mailboxes may be re-created with the new primary domain in their addresses |
| **DNS zone update** | The zone that carries the account's system records may be updated |
| **Web configuration** | NGINX/Apache config and the panel's `public_html` mapping are updated |
| **SSL** | If a certificate exists, the panel may attempt to re-issue it — automatic if Let's Encrypt is configured |

> **Note:** Not every step happens in every build. Some GoAdmio configurations **preserve** the username and home directory and only change the "primary domain" label in the panel. Others **rebuild** the account completely. Confirm which behaviour your build uses before promoting a production account.

---

## After Promotion

Once the promotion completes:

1. **Confirm the primary domain changed** — reload this page — the promoted domain should no longer appear in the table (it is now primary, not addon).
2. **Confirm the old primary domain appears as an addon** — open [Addon Domains](Addon-Domains) and confirm the former primary is now listed there.
3. **Test website resolution** — visit the new primary domain — it should load the account's site.
4. **Test mailboxes** — check whether the addon domain's mailboxes survived the promotion, and whether the new primary domain's default mailbox works.
5. **Test FTP / SFTP** — the FTP account's home path and login may have changed — see [FTP Accounts](FTP-Accounts).
6. **Check the SSL certificate** — see [Check SSL Certificate](Check-SSL-Certificate) — the certificate may need re-issuing for the new primary domain.
7. **Check the DNS zone** — see [DNS Manager](DNS-Manager) — confirm the records still point where they should.
8. **Notify the customer** — send them the new primary domain, updated login details (if the username changed), and confirmation that their mail and FTP still work.

> **Important:** If the promotion changed the account's username, the customer's panel login, FTP login, and possibly mail client configuration may need to be updated. Send clear instructions.

---

## Undoing a Promotion

There is **no "make addon again" button** in GoAdmio. Once a domain is promoted to primary, demoting it requires one of:

| Method | Effect |
|---|---|
| **Promote the former primary back** | Open this page again and promote the old primary (now an addon) — **only works if your build lets you promote the account's own former primary**, which is not guaranteed |
| **Recreate the account** | Back up the account, terminate it, recreate it with the desired primary domain — the most reliable but most disruptive method |
| **Manual reconfiguration** | Edit the account's identity directly (via panel config or server files) — risky and not officially supported |

> **Warning:** There is no **automatic undo** for a promotion. Plan carefully before promoting a production account — the only reliable recovery path is to recreate the account, which is destructive.

---

## Relationship to Other Domain Pages

| Page | Relationship |
|---|---|
| **[Addon Domains](Addon-Domains)** | The page where addon domains are created — the prerequisite for this page. |
| **[Domain Aliases](Domain-Aliases)** | Alias / parked domains — these are **not** promotable here; they share the primary domain's content |
| **Make Primary Domain** (this page) | Promotes an addon domain to primary — the reverse operation |
| **[Create Subdomain](Create-Subdomain)** | Subdomains — these are not promotable to primary either |
| **[DNS Manager](DNS-Manager)** | The zone that carries the account's records — updated during promotion |
| **[Change Primary Domain](Change-Primary-Domain)** | **Different page** in Accounts & Plans — see below |

> **Important — two different pages:** There are **two** pages in GoAdmio related to changing the primary domain:
>
> - **Domains → Make Primary Domain** (this page) — promotes an **addon domain** to be the account's primary.
> - **Accounts & Plans → Change Primary Domain** — the **admin-only** page for changing a **hosting account's** primary domain from the account-level configuration.
>
> The two pages may overlap in effect. Confirm which one is the right tool for your scenario before proceeding. In general:
>
> - **Make Primary Domain** is the **self-service** version — a customer or reseller can promote their own addon domain.
> - **Change Primary Domain** is the **admin override** — used when the change needs to be forced from the server side.

---

## Troubleshooting

### The page shows "Showing 0 of 0 records"

- There are no addon domains on the server — create one first on [Addon Domains](Addon-Domains).
- There are addon domains but none are eligible — for example, if the addon domain is already the primary of another account (which is not possible), or if a server-side restriction blocks promotion.
- Reload the page — the list may be a snapshot.

### Promotion button does nothing / page reloads without change

- The browser may have blocked the action — check for console errors (`F12`).
- The server may have rejected the change — check the panel logs or the error displayed at the top of the page.
- The addon domain may not be eligible — confirm it exists on [Addon Domains](Addon-Domains) and that the account is healthy.

### Account is stuck in a "half-converted" state

Symptoms include:

- The panel shows the new primary domain, but the website still serves the old one.
- Mailboxes accept mail for the old domain but not the new one.
- FTP login fails or points to the wrong path.
- The account appears twice or has conflicting records.

This happens if the promotion was **interrupted** or **failed mid-way**. Recovery:

1. **Check the account's state** in [List Accounts](List-Accounts) — is the account healthy?
2. **Check the DNS zone** in [DNS Manager](DNS-Manager) — does it match the intended primary?
3. **Check the web configuration** in [Apache Configuration](Apache-Configuration) or [Rebuild Web Config](Rebuild-Config) if available.
4. **Re-run the promotion** — sometimes re-running completes the interrupted operation.
5. **Restore from backup** — if you backed up before promoting, restore via [Restore Full Backup](Restore-Full-Backup).
6. **Recreate the account** — last resort — back up data first, terminate the broken account, recreate it with the desired primary domain, restore data.

### Mailboxes stopped working after promotion

- Some builds re-create mailboxes under the **new primary domain** — the old addresses may bounce.
- Check [Email Accounts](Email-Accounts) — the mailbox list may now show `<name>@<new-primary-domain>` instead of `<name>@<old-primary-domain>`.
- Notify the customer of the new addresses — they must update their mail client.

### FTP login fails after promotion

- The FTP username may have changed if it was derived from the primary domain.
- The FTP home directory path may have changed.
- Check [FTP Accounts](FTP-Accounts) and confirm the current credentials.
- Notify the customer of any change.

### SSL certificate stopped working

- If the certificate covered the old primary domain only, it no longer matches the new one.
- Re-issue via [Install Free SSL Certificate](Install-Free-SSL-Certificate) or [Install Paid SSL Certificate](Install-Paid-SSL-Certificate).
- Test with [Check SSL Certificate](Check-SSL-Certificate).

### The old primary domain does not appear as an addon

- Some builds do not automatically convert the former primary into an addon — it may simply be removed from the account.
- Add it back via [Addon Domains](Addon-Domains) if the customer still needs it.

### "Domain is already primary" error

- The domain you selected is already the primary of its account — nothing to change.
- Confirm the correct domain and account in the table before retrying.

---

## Related Pages

| Page | Why |
|---|---|
| [Addon Domains](Addon-Domains) | Create the addon domain this page promotes |
| [Domain Aliases](Domain-Aliases) | Alias / parked domains — not promotable here |
| [Create Subdomain](Create-Subdomain) | Subdomains — not promotable to primary |
| [Change Primary Domain](Change-Primary-Domain) | The **admin** page for changing an account's primary domain |
| [DNS Manager](DNS-Manager) | The zone that carries the account's system records — updated during promotion |
| [Email Accounts](Email-Accounts) | Confirm mailboxes after promotion |
| [FTP Accounts](FTP-Accounts) | Confirm FTP credentials after promotion |
| [Check SSL Certificate](Check-SSL-Certificate) | Confirm the certificate after promotion |
| [Install Free SSL Certificate](Install-Free-SSL-Certificate) | Re-issue a certificate for the new primary |
| [Backup Wizard](Backup-Wizard) | Back up the account before promotion |
| [Restore Full Backup](Restore-Full-Backup) | Restore the account if promotion fails |
| [List Accounts](List-Accounts) | Check the account's health before and after promotion |
| [Nameserver Lookup](Nameserver-Lookup) | Confirm the domain's DNS points to the server before promotion |

---

## Notes

- **Promotes one addon domain to primary** — the account's identity changes from the old primary to the new one.
- **This is not the same as [Change Primary Domain](Change-Primary-Domain)** — that page is the admin override in Accounts & Plans. This page is the addon-promotion flow in Domains.
- **The primary domain controls** the account username (often), home directory, mail identity, document root, and DNS zone — the promotion may change several of these.
- **Back up before promoting** — there is **no automatic undo**. The only reliable recovery is recreate-the-account.
- **Test on staging first** — the extent of the change depends on your GoAdmio build.
- **The empty state is normal on a fresh server** — addon domains must exist first.
- **The conversion button lives in the Action column** — the exact label depends on your build; the hidden `Action` field in the form indicates the button sets it before submitting.
- **After promotion**, the former primary domain often appears as an addon — confirm in [Addon Domains](Addon-Domains).
- **Notify the customer** — mail addresses, FTP login, and panel access may all change.
- **Re-issue SSL** if the certificate was issued for the old primary only.

---

**Last updated:** 2026-11-13