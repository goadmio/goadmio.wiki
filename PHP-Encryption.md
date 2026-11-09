# PHP Encryption

This page explains the **PHP Encryption** feature in GoAdmio. It uses the built-in GoAdmio Encoder to encode PHP source code, making it difficult to read or modify without authorization.

Location: **Admin Panel → Security → PHP Encryption**

---

## Overview

GoAdmio includes a proprietary **GoAdmio Encoder** for protecting PHP source code. It is used to encode PHP files so their logic is not easily readable or modifiable by anyone with file access.

This feature serves two main purposes:

- **Protecting commercial PHP applications** — if you distribute or host paid PHP scripts, encoding prevents customers from reading or redistributing the source.
- **Protecting GoAdmio's own security-critical utilities** — some privileged command-line tools are distributed as encoded binaries rather than plain-text source, to prevent attackers from crafting exploits that bypass authentication or manipulate system-level commands.

> **Warning:** The GoAdmio Encoder is **one-way**. There is no easy way to decode encoded files. Always keep backups of your original PHP files before encoding them.

---

## How It Works

The GoAdmio Encoder transforms readable PHP code into an encoded form that PHP can still execute but humans cannot easily read. The encoded file runs normally on a GoAdmio server, but its source code is obfuscated.

> **Note:** The encoder is designed to be secure, and the encoded output is not trivially reversible. However, no obfuscation is unbreakable — determine how sensitive your code is before relying on this as a sole protection.

---

## Form Fields

| Field | Description | Notes |
|---|---|---|
| **Website** | The domain whose PHP files will be encoded. | Select from the dropdown of domains on the server. |
| **Encryption Key** | The key used by the encoder. | Required. Must be at least **8 characters**, with **one number**, **one uppercase letter**, and **one lowercase letter**. |

The submit button runs the encoder for the selected domain using the provided key.

---

## Encrypt PHP Code

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Security → PHP Encryption**.
3. Select the **Website** (domain) to encode.
4. Enter a strong **Encryption Key**.
5. Click the submit button.

The encoder processes the PHP files in the domain and writes the encoded output.

> **Warning:** ALL PHP files in the selected domain will be encoded. This is irreversible without the key. Test on a staging domain first.

---

## Encryption Key Requirements

The encryption key must match the following pattern:

- At least **8 characters**
- Contains at least **one number** (`0–9`)
- Contains at least **one uppercase letter** (`A–Z`)
- Contains at least **one lowercase letter** (`a–z`)

> **Note:** If the key does not meet these rules, the form rejects it with an error message.

> **Tip:** Store the encryption key in a password manager or secure vault. Without it, you cannot decode or manage the encoded files.

---

## CLI Syntax

The encoder is also available as a CLI command:

```bash
/go/encoder <target>