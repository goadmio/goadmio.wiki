# Autoresponders

This page explains the **Autoresponders** feature in GoAdmio. It lets you configure an email account to automatically reply to incoming messages — commonly used for out-of-office notices, vacation replies, or standard acknowledgements.

Location: **Admin Panel → Email → Autoresponders**  
Location (User Panel): **Email → Autoresponders**

---

## Overview

An **autoresponder** sends an automatic reply to anyone who emails a specific address. GoAdmio's feature set includes auto-responders for vacation and out-of-office messages [citation:11].

Key behaviors:

- The original message is still delivered to the inbox as usual; the sender also receives the automatic reply [citation:2]
- Only **one autoresponder** can exist per email address [citation:2]
- The autoresponder runs on the server, so it works even when the account owner's devices are offline
- Messages flagged as spam (score 5 or higher) are ignored by the autoresponder [citation:1][citation:2]

> **Note:** Autoresponders require an existing email account. Create the mailbox first via [Email Accounts](Email-Accounts), then add the autoresponder.

---

## How to Create an Autoresponder

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Email → Autoresponders**.
3. Select the **domain** from the Managing menu.
4. Click **Add Autoresponder**.
5. Configure the fields below.
6. Click **Create**.

### Fields

| Field | Description |
|---|---|
| **Character Set** | Message encoding. Leave as `utf-8` unless there is a specific reason to change it [citation:2]. |
| **Interval** | Hours to wait before replying again to the **same sender**. `24` = one reply per day per sender; `0` = reply to every message [citation:2][citation:5]. |
| **Email** | The address that will auto-reply (e.g., `info` @ `example.com`). |
| **From** | The name shown in the reply's From field [citation:2]. |
| **Subject** | The subject line of the automatic reply. |
| **Body** | The message text. Supports tags: `%subject%`, `%from%`, `%email%` [citation:2]. |
| **HTML** | Check if the body contains HTML tags. |
| **Start** | `Immediately` or `Custom` (specific date/time) [citation:2]. |
| **Stop** | `Never` or `Custom` (must be later than Start) [citation:2]. |

> **Tip:** For out-of-office replies, a 24-hour interval is typical. Use 48–72 hours for longer vacation notices to avoid flooding senders with repeated replies [citation:5].

---

## Managing Autoresponders

The **Current Autoresponders** table lists existing autoresponders for the selected domain.

| Action | How |
|---|---|
| **Search** | Enter a keyword and click Go |
| **Edit** | Click **Edit** next to the autoresponder, change settings, click **Modify** [citation:2] |
| **Delete** | Click **Delete**, then confirm **Delete Autoresponder** [citation:2] |

> **Note:** You cannot create multiple autoresponders for the same email address. To change the message, edit the existing one [citation:2].

---

## Combining with Forwarders

You can use an autoresponder and a **forwarder** on the same address simultaneously. The autoresponder replies to the sender while the forwarder copies the message to another inbox [citation:6][citation:9].

See [Forwarders](Forwarders) for setup details.

---

## Via CLI

GoAdmio does not currently document a dedicated `/go/autoresponder` command. For scripted creation, use the [GoAdmio API](GoAdmio-API). For related email management:

```bash
# Identify active email accounts
/go/mailtop

# Manage undelivered mail
/go/undelivered