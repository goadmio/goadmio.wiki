# Promote Addon Domain

This page lists the **addon domains** on the server that can be converted into **primary domains** for their owning accounts. It is the dedicated page for the addon → primary conversion flow — a structural change that swaps the account's identity from one domain to another.

Location: **Admin Panel → Domains → Promote Addon Domain**

> **Warning:** Promoting an addon domain to primary is a **structural change**. It can affect the account's username, home directory, mail identity, document root, and DNS zone. **Back up the account first** — see [Backup Wizard](Backup-Wizard). Read the *Before You Promote* section before using this page on a production account.

---

## Overview

Every hosting account has exactly **one primary domain** — the domain the account was created with. Any additional domains attached to the account are **addon domains** (see [Addon Domains](Addon-Domains)). This page lets you **swap** that identity: promote an addon domain so it becomes the account's primary domain.

The page lists **every addon domain on the server** that is eligible for promotion, with a per-row **Convert Now** button. Clicking it begins the conversion immediately — there is no separate confirmation step in the page markup.

Use this page when:

- A customer wants a different domain to be the "main" domain of their account.
- The original primary domain is being retired, and an addon domain should take its place.
- The account was created with a placeholder domain and the real domain was later added as an addon.
- A rebrand requires a new domain to own the account's identity.

> **Note:** The same conversion is also available as a shortcut from [Addon Domains](Addon-Domains) — open a row's **Action** menu and choose **Make Primary**. Both routes perform the same promotion.

---

## What the Page Shows

### Header

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Domains » Promote Addon Domain` — links back to the Domains section. |
| **Title** | **Promote Addon Domain** with the conversion icon (`addon-convert.svg`). |
| **Help link** | The `?` in the title opens `https://www.goadmio.com/docs/Promote-Addon-Domain`. |

There are **no action buttons** in the header — no bulk convert, no refresh. Every action is per-row.

### Addon domains table

| Column | Width | Description |
|---|---|---|
| **Domain** | 30% | The addon domain available for promotion. |
| **Owner** | 25% | The hosting account that currently owns this addon domain. |
| **Created Date** | 25% | When the addon domain was added to the account. |
| **Action** | 20% | Contains the **Convert Now** link. |

**Example row:**

| Domain | Owner | Created Date | Action |
|---|---|---|---|
| `goadmio.net` | `goadmio.com` | Sat 14 Nov 2026 12:55 am | **Convert Now** |

### The Convert Now link

Clicking **Convert Now** issues an immediate request to `promote.php?Action=Convert&Domain=<domain>&Owner=<owner>` — the conversion begins as soon as the link is clicked.

> **Note:** The markup shows **no confirmation dialog** on this page. Clicking **Convert Now** is the confirmation. Do not click it while reviewing the list — every click starts a promotion.

### Empty state

When no addon domains are available for promotion, the footer shows:

```
Showing 0 of 0 records.
```

The table renders **zero rows**. To create an addon domain that can be promoted, use [Addon Domains](Addon-Domains).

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

## How to Promote an Addon Domain

1. Confirm the addon domain appears in the table — check **Domain** and **Owner** to identify the right account.
2. Confirm you have a **recent backup** of the account — see [Backup Wizard](Backup-Wizard).
3. In the **Action** column, click **Convert Now**.
4. The conversion begins immediately — no confirmation step appears in the markup.
5. Wait for the operation to complete. Promotion may take **seconds to minutes** depending on the server, the number of mailboxes on the addon domain, and whether the panel needs to rebuild DNS or web configuration.
6. Reload the page — the promoted domain should **no longer appear** in the table (it is now the account's primary).
7. Verify the outcome — see *After Promotion* below.

> **Warning:** Do **not** interrupt the page while a promotion is in progress. If the browser shows a spinner or the page reloads, wait for it to finish — interrupting mid-operation can leave the account in a **half-converted state** (see *Troubleshooting*).

---

## Before You Promote

Promotion is safe only if the account is in a known-good state. Check the following **before** clicking **Convert Now**.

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
| **Promote the former primary back** | Open this page again — if the former primary now appears as an addon domain, promote it back. **Only works if your build lets you promote the account's own former primary**, which is not guaranteed. |
| **Recreate the account** | Back up the account, terminate it, recreate it with the desired primary domain — the most reliable but most disruptive method |
| **Manual reconfiguration** | Edit the account's identity directly (via panel config or server files) — risky and not officially supported |

> **Warning:** There is no **automatic undo** for a promotion. Plan carefully before promoting a production account — the only reliable recovery path is to recreate the account, which is destructive.

---

## Relationship to Other Domain Pages

| Page | Relationship |
|---|---|
| **[Addon Domains](Addon-Domains)** | The page where addon domains are created — the prerequisite for this page. Its **Action → Make Primary** shortcut leads here. |
| **[Domain Aliases](Domain-Aliases)** | Alias / parked domains — these are **not** promotable here; they share the primary domain's content |
| **Promote Addon Domain** (this page) | Promotes an addon domain to primary — the reverse operation |
| **[Create Subdomain](Create-Subdomain)** | Subdomains — these are not promotable to primary either |
| **[DNS Manager](DNS-Manager)** | The zone that carries the account's records — updated during promotion |
| **[Change Primary Domain](Change-Primary-Domain)** | **Different page** in Accounts & Plans — see below |

> **Important — two different pages:** There are **two** pages in GoAdmio related to changing the primary domain:
>
> - **Domains → Promote Addon Domain** (this page) — promotes an **addon domain** to be the account's primary. This is the **conversion** flow.
> - **Accounts & Plans → Change Primary Domain** — the **admin-only** page for changing a **hosting account's** primary domain from the account-level configuration. This is the **override** flow.
>
> The two pages are distinct. Use this page when you need to **convert** an addon domain; use [Change Primary Domain](Change-Primary-Domain) when you need to **directly change** an account's primary domain from the account configuration.

---

## Troubleshooting

### The page shows "Showing 0 of 0 records"

- There are no addon domains on the server — create one first on [Addon Domains](Addon-Domains).
- There are addon domains but none are eligible for promotion — for example, if the addon domain is already the account's primary domain (not possible), or if a server-side restriction blocks promotion.
- Reload the page — the list may be a snapshot.

### Clicking "Convert Now" does nothing / page reloads without change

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
| [Change Primary Domain](Change-Primary-Domain) | The **admin** page for directly changing an account's primary domain |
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
- **The conversion begins immediately when you click Convert Now** — no separate confirmation step in the page markup.
- **This is not the same as [Change Primary Domain](Change-Primary-Domain)** — that page is the admin override in Accounts & Plans. This page is the addon-promotion flow in Domains.
- **The primary domain controls** the account username (often), home directory, mail identity, document root, and DNS zone — the promotion may change several of these.
- **Back up before promoting** — there is **no automatic undo**. The only reliable recovery is recreate-the-account.
- **Test on staging first** — the extent of the change depends on your GoAdmio build.
- **The empty state is normal on a fresh server** — addon domains must exist first.
- **After promotion**, the former primary domain often appears as an addon — confirm in [Addon Domains](Addon-Domains).
- **Notify the customer** — mail addresses, FTP login, and panel access may all change.
- **Re-issue SSL** if the certificate was issued for the old primary only.
- **The same action is available from [Addon Domains](Addon-Domains)** — open a row's **Action** menu and choose **Make Primary** — both routes perform the same promotion.

---

**Last updated:** 2026-11-14