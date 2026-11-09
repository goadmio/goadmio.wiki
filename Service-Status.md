# Service Status

This page explains the **Service Status** screen in the GoAdmio Admin Panel. It lists every system service on the server with its current state, so you can confirm what is running, spot failed services, and restart what needs attention.

Location: **Admin Panel → Server Management → Service Status**

---

## Overview

The **Service Status** page shows all services tracked by the init system (systemd) along with a short description of each. Each row reports the service name, its **Status**, and a **Description**.

Use this page to:

- Confirm core services are **Up** (web, DNS, database, mail, FTP, SSH, firewall)
- Identify services that are **Failed** or **Exited**
- Export the list to Excel for reporting or comparison
- Search for a specific service

> **Note:** Some rows are **oneshot** systemd units (e.g., `systemd-sysctl`, `kmod-static-nodes`). An **Exited** status on these is normal — they run once at boot and exit successfully.

---

## Controls

| Control | What it does |
|---|---|
| **Refresh** | Reloads the list with the latest service states. |
| **Export as Excel** | Downloads the current list as an Excel file. |
| **Search** | Filters the table by service name or description. |

---

## Status Values

| Status | Meaning |
|---|---|
| **Up** | The service is running. |
| **Exited** | The service ran and exited. Normal for oneshot units; may indicate a stopped daemon otherwise. |
| **Failed** | The service failed to start or crashed. Needs investigation. |
| **Loaded / active / mounted** | Lower-level systemd unit states (used for mount and target units). |

---

## Core Services

These are the services GoAdmio depends on. All should normally be **Up**:

| Service | Description | Purpose |
|---|---|---|
| `httpd` | The Apache HTTP Server | Serves websites |
| `named` | Berkeley Internet Name Domain (DNS) | Authoritative DNS |
| `mariadb` | MariaDB database server | Databases |
| `vsftpd` | Vsftpd FTP daemon | FTP access |
| `sshd` | OpenSSH server daemon | Remote SSH access |
| `dropbear` | Dropbear SSH Server Daemon | Lightweight SSH (rescue access) |
| `NetworkManager` | Network Manager | Network configuration |
| `postfix` | Postfix Mail Transport Agent | Sending/receiving mail (SMTP) |
| `dovecot` | Dovecot IMAP/POP3 email server | Mailbox access (IMAP/POP3) |
| `crond` | Command Scheduler | Cron jobs |
| `atd` | Deferred execution scheduler | `at` jobs |
| `firewalld` | Dynamic firewall daemon | Firewall |
| `fail2ban` | Fail2Ban Service | Intrusion prevention |
| `chronyd` | NTP client/server | Time synchronization |
| `dbus-broker` | D-Bus System Message Bus | Inter-process messaging |
| `polkit` | Authorization Manager | Privilege authorization |
| `rsyslog` | System Logging Service | System logs |
| `saslauthd` | SASL authentication daemon | Mail authentication |
| `opendkim` | DKIM Milter | DKIM signing for outgoing mail |
| `opendmarc` | DMARC Milter | DMARC policy enforcement |
| `postfwd` | Postfix firewall daemon | Mail rate limiting / policy |
| `php-fpm` | The PHP FastCGI Process Manager | Default PHP handler |
| `php74-php-fpm` | PHP 7.4 FPM | PHP 7.4 handler |
| `php85-php-fpm` | PHP 8.5 FPM | PHP 8.5 handler |
| `redis` | Redis key-value database | Caching / sessions |
| `systemd-journald` | Journal Service | Systemd logs |
| `systemd-logind` | User Login Management | Session/login handling |
| `systemd-udevd` | Device event manager | Hardware events |
| `irqbalance` | irqbalance daemon | IRQ balancing |
| `idrivecron` | idrive Scheduler | Remote backup scheduler |
| `user@0` | User Manager for UID 0 | Root user service manager |

> **Tip:** If `httpd`, `mariadb`, `postfix`, or `dovecot` is not **Up**, websites, databases, or email will be affected. Restart the service from the relevant section — see [Restart Apache](Restart-Apache), [Restart MySQL](Restart-MySQL), and [Restart Mail](Restart-Mail).

---

## Services That Commonly Show Exited

These are **oneshot** units. They run once at boot and exit successfully — **Exited** is the expected state:

| Service | Description |
|---|---|
| `dracut-shutdown` | Restore `/run/initramfs` on shutdown |
| `kdump` | Crash recovery kernel arming |
| `kmod-static-nodes` | Create list of static device nodes |
| `lm_sensors` | Hardware monitoring sensors |
| `NetworkManager-wait-online` | Network Manager wait-online |
| `nis-domainname` | Read and set NIS domainname |
| `systemd-boot-update` | Automatic boot loader update |
| `systemd-journal-flush` | Flush journal to persistent storage |
| `systemd-network-generator` | Generate network units from kernel command line |
| `systemd-quotacheck` | File system quota check |
| `systemd-random-seed` | Load/save OS random seed |
| `systemd-remount-fs` | Remount root and kernel file systems |
| `systemd-sysctl` | Apply kernel variables |
| `systemd-tmpfiles-setup-dev` | Create static device nodes in `/dev` |
| `systemd-tmpfiles-setup` | Create volatile files and directories |
| `systemd-udev-trigger` | Coldplug all udev devices |
| `systemd-update-utmp` | Record system boot/shutdown in UTMP |
| `systemd-user-sessions` | Permit user sessions |
| `user-runtime-dir@0` | User runtime directory `/run/user/0` |

> **Note:** Seeing many of these as **Exited** is normal and does not indicate a problem.

---

## Mount Units

These rows are **mount units**, not services. They are shown with the systemd state `loaded / active / mounted`:

| Unit | Path |
|---|---|
| `run-credentials-systemdx2dsysctl` | `/run/credentials/systemd-sysctl` |
| `run-credentials-systemdx2dtmpfilesx2dsetup` | `/run/credentials/systemd-tmpfiles-setup` |
| `run-credentials-systemdx2dtmpfilesx2dsetupx2ddev` | `/run/credentials/systemd-tmpfiles-setup-dev` |

> **Note:** `x2d` in these names is the systemd-escaped form of `-` (hyphen). The units are active and mounted — no action needed.

---

## Failed Services

A **Failed** status means the service did not start or crashed. Two services in a typical GoAdmio install may show **Failed** while a replacement is in use:

| Service | Description | Note |
|---|---|---|
| `quotaon` | Enable file system quotas | May fail if quotas are managed elsewhere or the filesystem doesn't support them. Check [Initial Quota Setup](Initial-Quota-Setup). |
| `valkey` | Valkey key-value database | Valkey is the Redis fork. If `redis` is **Up**, `valkey` is unused and its failure is harmless. |

> **Tip:** If `quotaon` is failed and you rely on disk quotas, verify that the filesystem is mounted with quota support and that quota is enabled — otherwise accounts will not be limited. See [Initial Quota Setup](Initial-Quota-Setup).

> **Note:** If both `redis` and `valkey` are installed, only one is expected to run. A failed `valkey` while `redis` is **Up** is not a problem.

---

## How to Use This Page

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Server Management → Service Status**.
3. Review the list. Use **Search** to find a specific service.
4. To restart a service, go to the relevant **Restart Services** page (e.g., [Restart Apache](Restart-Apache)).
5. Click **Refresh** after a restart to confirm the new state.
6. Click **Export as Excel** to save a snapshot for reporting.

---

## Related

- [Restart Apache](Restart-Apache)
- [Restart MySQL](Restart-MySQL)
- [Restart Mail](Restart-Mail)
- [Restart FTP](Restart-FTP)
- [Restart SSH](Restart-SSH)
- [Restart DNS](Restart-DNS)
- [Apache Status](Apache-Status)
- [Initial Quota Setup](Initial-Quota-Setup)
- [Command Reference](Command-Reference)

---

*Need to script service checks? See the [Command Reference](Command-Reference) — `/go/apache`, `/go/checkmail`, and `/go/help` cover common service checks.*