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
| **Encryption Key** | The key used by the encoder. | Required. Any key is accepted. |

The submit button runs the encoder for the selected domain using the provided key.

---

## Encrypt PHP Code

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Security → PHP Encryption**.
3. Select the **Website** (domain) to encode.
4. Enter an **Encryption Key**.
5. Click the submit button.

The encoder processes the PHP files in the domain and writes the encoded output.

> **Warning:** ALL PHP files in the selected domain will be encoded. This is irreversible without the key. Test on a staging domain first.

---

## CLI Syntax

The encoder is also available as a CLI command with more options than the panel form:

    /go/encoder <target>

| Target | Description |
|---|---|
| `domain.com` | Encode all PHP files for a **specific domain**. |
| `/home` | Encode all PHP files **across all domains** on the server. |
| `index.php` | Encode **just one PHP file**. |

### Examples

**Encode all PHP files for a specific domain:**

    /go/encoder goadmio.com

**Encode all PHP files across all domains on the server:**

    /go/encoder /home

**Encode just one PHP file (`index.php`):**

    /go/encoder index.php

> **Tip:** The CLI gives you finer control — you can target a single file, a single domain, or the entire server. Use `/go/encoder /home` with caution: it encodes every PHP file across every domain.

---

## Requirements

Before encoding PHP files:

1. **A valid domain** on the server with PHP files to protect.
2. **Backups of the original files** — encoding is one-way and irreversible. Keep the source files in a safe location.
3. **A staging test** — run the encoder on a staging copy first to confirm the encoded files still execute correctly.

> **Tip:** Never encode the only copy of your files. Always keep a plain-text backup so you can re-encode with a different key, update the code, or recover from an issue.

---

## After Encoding

- **Test the site:** Load every page and function of the site to confirm the encoded files execute normally.
- **Monitor logs:** Check the error log for any PHP errors caused by the encoding — see [Service Status](Service-Status).
- **Check permissions:** Ensure encoded files retain correct ownership and permissions — see [Fix Permissions](Fix-Permissions).

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| Site returns a blank page after encoding | PHP error or missing encoder extension | Check the PHP error log; confirm the encoder extension is installed |
| Encoded files do not run | PHP version incompatibility | Verify the target PHP version supports the encoder |
| Lost the encryption key | Key not stored securely | Restore the original files from backup and re-encode with a new key |
| Permission errors after encoding | File ownership or mode changed | Run `/go/fix domain.com` — see [Fix Permissions](Fix-Permissions) |

> **Tip:** If encoded files fail after an update, re-encode them with the current version of the encoder to ensure compatibility.

---

## Related

- [Manage Shell Access](Manage-Shell-Access) — manage shell access for accounts
- [Terminal](Terminal) — open a shell terminal in the panel
- [Fix Permissions](Fix-Permissions) — repair file and directory permissions
- [PHP Configuration](PHP-Configuration) — global PHP directives
- [PHP Manager](PHP-Manager) — install and manage PHP versions
- [Command Reference](Command-Reference)

---

*Need to script PHP encryption? See the [Command Reference](Command-Reference) — `/go/encoder <target>` encodes PHP files for a domain, a single file, or the entire server.*