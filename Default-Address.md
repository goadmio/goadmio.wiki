# Default Address

This page explains the **Default Address** (catch-all) feature in GoAdmio. It lets you catch **all unrouted email** sent to a domain and forward it to a mailbox of your choice — so messages to invalid or misspelled addresses are not lost.

Location: **Admin Panel → Email → Default Address**  
Location (User Panel): **Email → Default Address**

---

## Overview

A **default address** (also called a **catch-all**) is a fallback mailbox for a domain. When a message arrives for an address that **does not exist** on that domain (e.g., `sales@example.com` when no `sales` mailbox was created), the default address catches it and forwards it to the mailbox you specify.

This is useful when:

- A sender mistypes an address (e.g., `suport@example.com` instead of `support@example.com`)
- A former employee's mailbox was deleted but people still email them
- You want a safety net for aliases you forgot to create

The page explains it simply: *"Catch any email that is sent to an invalid email address for your domain."*

> **Note:** The default address applies **per domain** and forwards to **one** mailbox. To forward **specific** addresses to **different** destinations, use [Forwarders](Forwarders) instead.

---

## What the Page Shows

The page has a single form with two fields:

| Field | Description |
|---|---|
| **Domain** | The domain whose unrouted mail you want to catch. Select the domain from the dropdown. |
| **Forward to Email Address** | The mailbox that will receive all unrouted mail for the selected domain. |

A **Save** button applies the setting.

> **Tip:** The heading on the page — *"Send all unrouted email for the following domain:"* — confirms that the setting is **per domain**. Changing the **Domain** dropdown lets you configure a different catch-all for each domain.

---

## Configure a Default Address

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Email → Default Address**.
3. From the **Domain** dropdown, select the domain to configure.
4. In **Forward to Email Address**, enter the mailbox that should receive the unrouted mail (e.g., `catchall@example.com`, or a personal address).
5. Click **Save**.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Email → Default Address**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## How It Works

When mail arrives for the domain:

| Scenario | What happens |
|---|---|
| **A real mailbox exists** (e.g., `info@example.com`) | Delivered to that mailbox normally. The default address is not involved. |
| **A forwarder exists** (e.g., `support@example.com` → `help@example.com`) | Follows the forwarder. The default address is not involved. |
| **No mailbox or forwarder exists** (e.g., `nonexistent@example.com`) | **Forwarded to the default address**, if one is set. If no default address is set, the message is **rejected/bounced**. |

> **Note:** The default address is a **last resort**. It only handles mail that no other mailbox or forwarder claims.

---

## Disable the Default Address

To stop catching unrouted mail for a domain:

1. Open **Email → Default Address**.
2. Select the **Domain**.
3. **Clear** the **Forward to Email Address** field.
4. Click **Save**.

Once cleared, unrouted mail for that domain is **rejected** and the sender receives a **bounce** — the same behavior as having no catch-all.

> **Tip:** Disable the catch-all if it starts collecting too much spam. See **Catch-all Risks** below.

---

## Catch-all Risks

A catch-all is convenient, but it has downsides:

| Risk | Why it happens |
|---|---|
| **Spam magnet** | Spammers often guess or randomly generate addresses. A catch-all accepts all of them, so spam that would have bounced now lands in your mailbox. |
| **Increased storage** | Every spam message and every typo goes to one mailbox. A single catch-all can consume a lot of disk space quickly. |
| **Harder to spot typos** | If a sender mistypes an address, the mail is silently caught — you never learn that your published address is wrong or that someone is emailing the wrong place. |
| **Phishing and malware** | A catch-all receives mail intended for non-existent addresses, which can include targeted phishing or malware. |

> **Warning:** On high-traffic or public-facing domains, a catch-all often collects **more spam than legitimate mail**. Monitor the catch-all mailbox regularly, and disable it if it becomes a spam sink.

---

## Best Practices

- **Use a dedicated mailbox** for the catch-all — e.g., `catchall@example.com` — rather than your personal or primary admin inbox.
- **Monitor the catch-all** regularly. Review and clean it, especially if you see spam growth.
- **Prefer specific forwarders** over a catch-all when you know which addresses matter. See [Forwarders](Forwarders).
- **Keep SPF/DKIM correct** so forwarded mail is not rejected downstream. See [SPF / DKIM](SPF-DKIM).
- **Combine with spam filtering** — see [IP Spam Filter](IP-Spam-Filter) and [Email Content Filtering](Email-Content-Filtering).
- **Re-check after migrations** — a catch-all left over from an old setup may collect mail that should be routed elsewhere.

---

## Default Address vs. Forwarders

| Feature | Default Address (Catch-all) | Forwarders |
|---|---|---|
| **Scope** | All unrouted mail for the domain | Specific addresses |
| **Destination** | One mailbox | One or more destinations, per address |
| **Trigger** | Mail to **non-existent** addresses | Mail to **specific** addresses you define |
| **Use case** | Safety net for typos | Routing a known address to another mailbox |

> **Tip:** Use **both**: specific forwarders for known addresses, and a default address as a safety net for everything else.

---

## Related

- [Email Accounts](Email-Accounts) — create and manage mailboxes
- [Forwarders](Forwarders) — route specific addresses to destinations
- [Autoresponders](Autoresponders) — automatic replies
- [Undelivered Emails](Undelivered-Emails) — inspect and clean bounced mail
- [IP Spam Filter](IP-Spam-Filter) — spam blocking
- [Email Content Filtering](Email-Content-Filtering) — content-based filtering
- [SPF / DKIM](SPF-DKIM) — mail authentication
- [Command Reference](Command-Reference)

---

*Need to script default-address changes? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*