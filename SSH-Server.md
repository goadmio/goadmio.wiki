# SSH Server

This page restarts the **SSH** (Secure Shell) daemon. It is a single-step confirmation screen: once you confirm, the SSH service is stopped and started again, and **all active SSH sessions are terminated** — including the one you may be using if you are connected over SSH.

Location: **Admin Panel → Restart Services → SSH Server**

> **Warning:** Restarting SSH drops **every SSH session** — interactive shells, SFTP transfers, SCP copies, and any terminal multiplexer sessions. If you are connected over SSH while using the panel, **you will be disconnected**. Have an out-of-band access path (console, KVM, or a second shell) before restarting on a remote server.

---

## Overview

SSH is the secure remote-access service. It provides:

- **Interactive shell access** — the command line used by administrators and developers.
- **SFTP** — file transfer over SSH, used by many clients instead of FTP.
- **SCP** — secure copy of files between hosts.
- **Port forwarding and tunnelling** — used by some applications and by the panel itself in certain setups.

GoAdmio's SSH daemon also serves the **Terminal** page in the panel, so restarting SSH briefly interrupts that feature as well.

Use this page when:

- SSH connections are **refused** or authentication fails across all users.
- You changed SSH configuration (`sshd_config`) and need it to take effect — for example, changing the port, disabling password login, or restricting users.
- You changed **SSH host keys** or rotated them as part of a security policy.
- You changed authentication settings (keys, PAM, two-factor) and the old settings are still being enforced.
- You are recovering from a hung `sshd` process or an exhausted connection limit (`MaxStartups`).

> **Prefer a reload when possible.** OpenSSH supports **`sshd -t`** to validate configuration and **`systemctl reload sshd`** to apply most changes without dropping active sessions. Use this page when the service is unhealthy or when the change requires a full restart (for example, changing host keys).

---

## What the Page Shows

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Restart Services » SSH Server` — links back to the section index. |
| **Title** | **SSH Server** with the service icon. |
| **Confirmation text** | *"Are you sure you wish to restart this service?"* |
| **Yes button** | Immediately sends the restart request. There is no separate **Cancel** button. |

To abort, navigate away using the breadcrumb, the sidebar, or the browser back button — nothing is sent until you click **Yes**.

---

## How to Restart SSH

1. Open **Admin Panel → Restart Services → SSH Server**.
2. Confirm you are on the right page — the breadcrumb should read `Home » Restart Services » SSH Server`.
3. **Confirm you have an out-of-band access path** if you are connected over SSH. If not, open a second SSH session or arrange console access before proceeding.
4. Click **Yes**.
5. The request is sent immediately; the page does not show a second confirmation or a progress indicator.
6. Verify the result on [Service Status](Service-Status) — see *After the Restart* below.

> **Note:** Clicking **Yes** restarts the service right away. There is no undo and no rollback — if the configuration is broken, SSH will fail to start and remote access will be lost until the issue is fixed **through a console or another service**.

---

## Before You Restart

Restarting is safe only if the configuration is valid. A restart **re-reads `sshd_config` and the host keys from disk**, so a syntax error that was tolerated by a running instance will prevent the service from starting.

1. **Check what changed.** Review recent edits to `sshd_config`, PAM configuration, `authorized_keys` files, or SSH host keys.
2. **Validate the configuration first** — if you have shell access, run `sshd -t` from [Terminal](Terminal). It reports syntax errors and misconfigured options without touching the running service.
3. **Confirm host keys exist and are readable.** If you are rotating host keys, make sure the new keys are in place and correctly permissioned **before** restarting.
4. **Verify authentication will work.** If you disabled password login, confirm your public key is already in `authorized_keys` for every account you need to access.
5. **Confirm you have an out-of-band access path** — console, KVM, or a second SSH session from a different source IP, **before** clicking **Yes**.
6. **Note the current state** in [Service Status](Service-Status) — process ID and uptime — so you can confirm the restart actually happened.

> **Tip:** The most common cause of lockout is a typo in `sshd_config` that `sshd -t` would catch. Always run it before restarting.

---

## What Happens During a Restart

| Phase | Effect |
|---|---|
| **Stop** | The SSH daemon stops accepting new connections. All active sessions — interactive shells, SFTP, SCP, forwards — are terminated. |
| **Start** | A new `sshd` process is spawned and reads `sshd_config` plus the host keys. |
| **Listening** | The server begins accepting SSH connections again on the configured port (default **22**). |

Compared with a **graceful reload**:

| | **Restart** (this page) | **Graceful reload** |
|---|---|---|
| **Process ID** | Changes | Stays the same |
| **Active SSH sessions** | Terminated | Preserved |
| **New connections during restart** | Refused | Accepted after reload |
| **Host keys** | Re-read from disk | Re-read from disk |
| **Picks up config errors** | Fails to start if invalid | Fails to reload; old config keeps running |
| **Use when** | Service is unhealthy, host keys changed, or a reload is insufficient | You changed config and the service is healthy |

> **Note:** Because a failed restart leaves SSH **down**, **you may lose all remote access** to the server until the issue is fixed through a console. This is the riskiest restart in the panel for a remote administrator.

---

## After the Restart

1. **Reconnect over SSH** immediately and confirm the login works.
2. Open [Service Status](Service-Status) and confirm SSH is **running** with a **new start time**.
3. Confirm the **process ID has changed** — use [Process Monitor](Process-Monitor) to inspect the `sshd` process.
4. **Test key-based login** if you disabled password authentication. Locking yourself out of key login while password login is disabled is the most common post-restart failure.
5. **Test SFTP** if users rely on SFTP for file transfer — connect with an SFTP client and confirm the directory listing works.
6. **Test the panel's Terminal** — open [Terminal](Terminal) and confirm it connects to the shell.
7. If SSH still fails:
   - **Connection refused on port 22** → `sshd` is not running; check its log for a startup error. Access the server through a **console** or a **KVM** to fix it.
   - **Password rejected for all users** → PAM configuration is broken, or `PasswordAuthentication no` is set and no keys are present.
   - **Public key rejected** → `authorized_keys` permissions are wrong (must be `600`), the home directory is writable by group/others, or `StrictModes` is rejecting it.
   - **Host key verification failed on the client** → the host key changed. If you rotated keys deliberately, update the client's `known_hosts`. If not, this is a **security warning** and the server may have been compromised.
   - **Too many authentication failures** → the client is offering too many keys; use `-o IdentitiesOnly=yes` and specify the key.
   - **SSH port changed** → clients connecting to the old port will fail. Update the client and any firewall rules — see [Ports in Use](Ports-In-Use) to confirm the new port is listening.

---

## Lockout Recovery

If SSH fails to start after a restart, remote access is lost. Recovery options:

| Option | How |
|---|---|
| **Console access** | Use the provider's web console, KVM, or IPMI to log in locally and fix `sshd_config`. |
| **File Manager** | If the panel is still reachable (it does not depend on SSH), use [File Manager](File-Manager) to correct `sshd_config` directly. |
| **Terminal page** | If the panel's Terminal uses a persistent shell rather than a new SSH session, it may still work — but do not rely on this. |
| **Reboot to recovery** | Last resort — rebooting may not fix a broken config, and you will still need console access. |

> **Tip:** Test configuration changes **before** restarting. If `sshd -t` reports an error, do not restart — fix the error first. The panel is not a substitute for console access when SSH is the thing that broke.

---

## Changing the SSH Port

Changing the SSH port is a common reason to restart this service. If you do:

1. Update the port in `sshd_config` (or via [SSH Port](SSH-Port) if the panel exposes it).
2. **Open the new port in the firewall before restarting** — otherwise you will be locked out.
3. Restart the SSH service **from a session that will survive the change** — ideally a console or a second shell.
4. Test a **new** connection to the new port in a **separate terminal** before closing your existing session.
5. Confirm the old port is closed, and remove the firewall rule for it if it is no longer needed.

> **Warning:** Do not close your existing SSH session until the new connection is confirmed. If the new port is blocked or `sshd` fails to start, the existing session is your only way back in.

---

## Related SSH Features

The restart affects the SSH server itself. The following pages affect **SSH access and behaviour** and may need to be re-checked after a restart:

| Page | Effect |
|---|---|
| [Manage Shell Access](Manage-Shell-Access) | Enable or disable shell access per account — the setting is enforced by `sshd`; re-read on restart. |
| [Terminal](Terminal) | The panel's web terminal — depends on the SSH service in most configurations. |
| [SSH Port](SSH-Port) | Change the port `sshd` listens on — requires a restart to apply. |
| [Two-Factor Authentication](Two-Factor-Authentication) | If enabled for SSH, re-read by PAM on restart. |
| [FTP Permissions](FTP-Permissions) | Separate from SSH, but SFTP users may be affected by home directory permissions. |
| [Fix Permissions](Fix-Permissions) | Correct ownership and permissions — needed if `authorized_keys` or home directory permissions break SSH login. |

---

## Restarting Other Services

The SSH server is only one of the services on this page. The same confirmation flow applies to each:

| Service | Page |
|---|---|
| NGINX | [HTTP Server (NGINX)](HTTP-Server-NGINX) |
| Apache (if installed) | [HTTP Server (Apache)](HTTP-Server-Apache) |
| PHP-FPM for Apache | [PHP-FPM Service for Apache](PHP-FPM-Service-Apache) |
| MySQL / MariaDB | [MySQL Server](MySQL-Server) |
| Mail (Postfix/Dovecot) | [Mail Server (Postfix/Dovecot)](Mail-Server-Postfix-Dovecot) |
| FTP (VSFTPD) | [FTP Server (VSFTPD)](FTP-Server-VSFTPD) |
| DNS (BIND) | [DNS Server](DNS-Server) |
| Whole server | [Reboot](Reboot) |

> **Tip:** Restart only the service that needs it. A [Reboot](Reboot) takes every service down and should be a last resort.

---

## Related Pages

| Page | Why |
|---|---|
| [Service Status](Service-Status) | Confirm SSH is running and see its start time. |
| [Process Monitor](Process-Monitor) | Inspect the `sshd` process. |
| [Ports in Use](Ports-In-Use) | Confirm the SSH port is listening after the restart. |
| [Manage Shell Access](Manage-Shell-Access) | Enable or disable shell access per account. |
| [SSH Port](SSH-Port) | Change the port `sshd` listens on. |
| [Terminal](Terminal) | Confirm the panel's terminal still connects. |
| [Two-Factor Authentication](Two-Factor-Authentication) | Confirm 2FA still works for SSH if enabled. |
| [Fix Permissions](Fix-Permissions) | Resolve ownership issues that break key-based login. |
| [Server Information](Server-Information) | Check disk usage and resource state before restarting. |
| [Command Reference](Command-Reference) | Script the restart instead of using the panel. |

---

## Notes

- This page performs a **full restart** of the SSH daemon, not a graceful reload.
- **All active SSH sessions are terminated** — interactive shells, SFTP, SCP, and port forwards.
- **You may be disconnected from the server if you are connected over SSH** — arrange out-of-band access first.
- The action is sent as soon as you click **Yes**; there is no progress bar. Verify the outcome in [Service Status](Service-Status).
- The button issues a request to the panel's `sshserver.php` handler with the restart action.
- If SSH fails to start, remote access is **lost** until the configuration is fixed through a console or another service. There is no automatic rollback.
- **Run `sshd -t` before restarting.** A one-line typo in `sshd_config` is the most common cause of lockout.
- Check the SSH service log from [Terminal](Terminal) or the console if the service fails to start; the error is usually explicit (line number, option name, or missing file).