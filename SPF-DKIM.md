# SPF / DKIM

This page checks and configures the **SPF** and **DKIM** records for a domain. These DNS records prove that your server is authorized to send email for the domain, which improves deliverability and reduces spoofing.

Location: **Admin Panel → Email → SPF / DKIM**

---

## Overview

**SPF (Sender Policy Framework)** lets domain owners publish a list of IP addresses or subnets authorized to send email on their behalf. This reduces spam and fraud by making it harder for malicious senders to disguise their identity.

**DKIM (DomainKeys Identified Mail)** adds a cryptographic signature to outgoing messages. Receivers verify the signature against a public key published in DNS to confirm the message was sent by an authorized server and was not altered in transit.

Use this page to:

- View the current **SPF status** for a domain
- Detect whether **DKIM** is present and valid
- Get the **TXT record** needed to fix a missing or invalid DKIM record

---

## What the Page Shows

Select a **Domain** from the dropdown. The page then displays status for that domain:

| Section | Description |
|---|---|
| **Domain** | The selected domain name. |
| **SPF Status** | Shows **PASS** (with the detected sending IP) or a failure message. |
| **DKIM Status** | Shows whether a DKIM record exists and whether it is valid. |
| **TXT Record** | If DKIM is missing or invalid, the required **TXT record** (Type, Host, Value) is shown so you can add or update it in DNS. |

**Example output (SPF passing, DKIM invalid):**

- **Domain:** `bedorandsheroq.net`
- **SPF:** ✅ **PASS with IP 161.97.154.191**
- **DKIM:** ❌ *DKIM record already exists but is not valid*
- **Required TXT record:**
  - **Type:** `TXT`
  - **Host:** `dkim._domainkey.bedorandsheroq.net`
  - **Value:** *Adding TXT Record for bedorandsheroq.net | An identical record already exists.*

> **Note:** The example value above is a placeholder. Use the exact value shown on your screen.

---

## Form Fields

| Field | Description |
|---|---|
| **Domain** | The domain to check. Selecting a domain updates the SPF and DKIM status below. |

---

## Status Meanings

### SPF

| Status | Meaning |
|---|---|
| **PASS with IP x.x.x.x** | An SPF record exists and authorizes the server's sending IP. |
| **FAIL / missing** | No SPF record, or the record does not authorize this server. |

### DKIM

| Status | Meaning |
|---|---|
| **Valid** | A DKIM record exists, is published at the correct host, and validates. |
| **Record exists but is not valid** | A DKIM record is present but incorrect (wrong key, wrong host, or malformed). Update it using the TXT record shown. |
| **Missing** | No DKIM record was found. Add the TXT record shown. |

---

## How to Fix DKIM

If DKIM is missing or invalid:

1. Copy the **TXT record** shown on the page (Type, Host, Value).
2. Log in to your DNS provider or use [DNS Manager](DNS-Manager).
3. Add or **update** the TXT record:
   - **Type:** `TXT`
   - **Host:** `dkim._domainkey.yourdomain.com`
   - **Value:** the exact value shown on the page.
4. Save the record and wait for DNS propagation (minutes to hours).
5. Return to this page and reload the domain to confirm DKIM now validates.

> **Tip:** Some DNS providers require the host to be entered **without** the domain suffix (e.g., `dkim._domainkey` instead of `dkim._domainkey.example.com`). Check your provider's documentation.

---

## How to Fix SPF

If SPF fails or is missing:

1. Add a **TXT record** at the domain root (`@` or `example.com`).
2. The value should authorize your server's sending IP. A typical record is:
