# Welcome to the GoAdmio Wiki

**GoAdmio** is a free, open-source Linux hosting control panel.
No license fees. No account limits. Full control.

> A drop-in alternative to cPanel & WHM — same workflows, no per-account billing.

---

## Quick Start

| I want to… | Go here |
|---|---|
| Install GoAdmio on a fresh server | [Installation](Installation) |
| Move my accounts from cPanel | [Migrate from cPanel](Migrate-from-cPanel) |
| Create my first hosting account | [Create New Account](Create-New-Account) |
| Set up email for a domain | [Email Accounts](Email-Accounts) |
| Point a domain to my server | [DNS Manager](DNS-Manager) |
| Get a free SSL certificate | [Install Free SSL Certificate](Install-Free-SSL) |
| Use the command line | [Command Reference](Command-Reference) |

---

## Supported Operating Systems

- AlmaLinux 9.x / 10.x *(primary recommended)*
- Rocky Linux 9.x / 10.x
- Debian 11 / 12 / 13
- Ubuntu 22 / 23 / 24 / 25 / 26

---

## Two Panels, One Control Plane

- **GoAdmio Admin Panel** — server administration (WHM equivalent), port 2020
- **GoAdmio User Panel** — per-account hosting controls (cPanel equivalent)

Every admin action is also scriptable via `/go/...` CLI commands — see [Command Reference](Command-Reference).

---

## Admin Panel — Full Feature Map

### Server Management
- [Basic GoAdmio Setup](Basic-GoAdmio-Setup)
- [Initial Quota Setup](Initial-Quota-Setup)
- [Change Root Password](Change-Root-Password)
- [Change Admin Password](Change-Admin-Password)
- [Server Time](Server-Time) (`/go/timezone`, `/go/dst`)
- [Service Status](Service-Status)
- [Apache Status](Apache-Status)
- [Apache Configuration](Apache-Configuration)
- [PHP Configuration](PHP-Configuration)
- [PHP Manager](PHP-Manager)
- [Install PHP Modules](Install-PHP-Modules)
- [Server Information](Server-Information)
- [Process Monitor](Process-Monitor)
- [Ports in Use](Ports-In-Use)
- [Notification Settings](Notification-Settings)
- [GoAdmio API](GoAdmio-API)

### Networking Setup
- [Change Hostname](Change-Hostname)
- [Resolver Configuration](Resolver-Configuration) (`/go/resolver`)
- [Nameservers](Nameservers) (`/go/nameservers`)

### Accounts & Plans
- [Create New Account](Create-New-Account)
- [Modify Account](Modify-Account)
- [Suspend Account](Suspend-Account)
- [Terminate Accounts](Terminate-Accounts)
- [Recover Terminated Accounts](Recover-Terminated-Accounts)
- [List Accounts](List-Accounts)
- [Change Primary Domain](Change-Primary-Domain)
- [Password Modification](Password-Modification)
- [Username Modification](Username-Modification)
- [Add/Modify Packages](Add-Modify-Packages)
- [Fix Permissions](Fix-Permissions)
- [Web Template Editor](Web-Template-Editor)
- [Skeleton Directory](Skeleton-Directory)
- [MultiPHP Manager](MultiPHP-Manager)
- [Web Hosting Customers](Web-Hosting-Customers)

### Domains
- [Create Subdomain](Create-Subdomain)
- [Addon Domains](Addon-Domains)
- [Make Primary](Make-Primary)
- [Domain Aliases](Domain-Aliases)
- [Change Document Root](Change-Document-Root)
- [Website Time](Website-Time)
- [Contact Information](Contact-Information)
- [DNS Manager](DNS-Manager) (`/go/zone`)
- [Cache Website](Cache-Website)

### Resellers
- [Create Reseller Account](Create-Reseller-Account)
- [Change Owner](Change-Owner)

### Virtualization
- [Add/Modify Servers](Add-Modify-Servers)
- [Add/Modify Distros](Add-Modify-Distros)
- [Add/Modify Plans](Add-Modify-Plans)
- [Add/Modify VPS(s)](Add-Modify-VPS)
- [VPS Customers](VPS-Customers)

### Email
- [Email Accounts](Email-Accounts)
- [Default Address](Default-Address)
- [Forwarders](Forwarders)
- [Autoresponders](Autoresponders)
- [Custom SMTP Relay](Custom-SMTP-Relay)
- [Roundcube Global SMTP](Roundcube-Global-SMTP)
- [Roundcube Custom SMTP](Roundcube-Custom-SMTP)
- [Undelivered Emails](Undelivered-Emails) (`/go/undelivered`)
- [Email Tracking](Email-Tracking)
- [Contacts](Contacts)
- [IP Spam Filter](IP-Spam-Filter)
- [Email Content Filtering](Email-Content-Filtering)
- [IMAP Configuration](IMAP-Configuration)
- [Global SMTP Relay](Global-SMTP-Relay)
- [Brevo API](Brevo-API)
- [Forward Email API](Forward-Email-API)
- [SPF / DKIM](SPF-DKIM) (`/go/dns`)
- [Auto-Delete Old Messages](Auto-Delete-Old-Messages)

### Files & FTP
- [File Manager](File-Manager)
- [FTP Accounts](FTP-Accounts)
- [Directory Privacy](Directory-Privacy)
- [GitHub Downloader](GitHub-Downloader)
- [FTP Logs](FTP-Logs)

### Databases
- [MySQL Databases](MySQL-Databases)
- [phpMyAdmin](phpMyAdmin)
- [Adminer](Adminer)
- [Repair MySQL Database](Repair-MySQL-Database)
- [MySQL Root Password](MySQL-Root-Password)
- [Database Map Tool](Database-Map-Tool)
- [Import SQL File](Import-SQL-File)
- [SQLite](SQLite)
- [Mobile API](Mobile-API)
- [Copy MySQL Database](Copy-MySQL-Database) (`/go/copydatabase`)
- [Auto-Add Missing Indexes](Add-Missing-Indexes) (`/go/index`)
- [MyISAM → InnoDB](MyISAM-to-InnoDB) (`/go/myisam2innodb`)

### Metrics
- [Show Accounts Over Quota](Accounts-Over-Quota)
- [View Bandwidth Usage](View-Bandwidth-Usage)

### Security
- [IP Blocker](IP-Blocker)
- [Bot Blocker](Bot-Blocker) (`/go/bottop`)
- [Bot Manager](Bot-Manager) (`/go/bots`)
- [Country Whitelist](Country-Whitelist)
- [Install Free SSL Certificate](Install-Free-SSL)
- [Check SSL Certificate](Check-SSL-Certificate) (`/go/checkssl`)
- [Install Paid SSL Certificate](Install-Paid-SSL)
- [Redirect HTTP to HTTPS](Redirect-HTTP-HTTPS)
- [PHP Encryption](PHP-Encryption) (`/go/encoder`)
- [Two-Factor Authentication](Two-Factor-Auth)
- [DDoS Attack](DDoS-Attack) (`/go/iptop`)
- [Change WordPress Password](Change-WordPress-Password)
- [Manage Shell Access](Manage-Shell-Access)
- [Terminal](Terminal)
- [Open Basedir Settings](Open-Basedir-Settings)
- [PHP Disable Functions](PHP-Disable-Functions)
- [Enable/Disable FPM](Enable-Disable-FPM)
- [Spammers](Spammers) (`/go/mailtop`)
- [Outgoing Email Sending Limits](Outgoing-Email-Limits)
- [ClamAV Antivirus](ClamAV-Antivirus)
- [SSH Port](SSH-Port)
- [FTP Permissions](FTP-Permissions)

### DNS Tools
- [Whois](Whois)
- [Track DNS](Track-DNS)
- [Nameserver Lookup](Nameserver-Lookup)
- [CNAME Lookup](CNAME-Lookup)
- [MX Lookup](MX-Lookup)
- [TXT Lookup](TXT-Lookup)
- [Ping](Ping)

### Domain API
- [Cloudflare API](Cloudflare-API) (`/go/dns`)
- [Cloudflare Proxy](Cloudflare-Proxy)
- [Dynadot API](Dynadot-API)
- [Spaceship API](Spaceship-API)
- [Reseller Club API](Reseller-Club-API)
- [API Ignore Domains](API-Ignore-Domains)

### Scripts (One-Click Installers)
- [WordPress](WordPress)
- [Joomla](Joomla)
- [Drupal](Drupal)
- [phpBB](phpBB)
- [myBB](myBB)
- [MediaWiki](MediaWiki)
- [LiteCart](LiteCart)
- [osCommerce](osCommerce)
- [Zen Cart](Zen-Cart)
- [Open Cart](Open-Cart)
- [Piwigo](Piwigo)
- [Espo CRM](Espo-CRM)
- [osTicket](osTicket)
- [More Scripts](More-Scripts)

### Backup
- [Backup Wizard](Backup-Wizard)
- [Restore Full Backup](Restore-Full-Backup) (`/go/restore`)
- [Schedule Snapshot](Schedule-Snapshot)
- [Snapshots](Snapshots)
- [Schedule Backup](Schedule-Backup)
- [Copy Files and Folders](Copy-Files-Folders)
- [Copy MySQL Database](Copy-MySQL-Database)
- [Server-to-Server Sync](Server-Sync) (`/go/serversync`)
- [Backup to Remote Server](Backup-Migration) (`/go/backup`)

### Advanced
- [Cron Jobs](Cron-Jobs)
- [Rebuild Web Config](Rebuild-Config) (`/go/conf`)
- [Server Help & Diagnostics](Server-Help) (`/go/help`)

### Restart Services
- [HTTP Server (Apache)](Restart-Apache) (`/go/apache`)
- [PHP-FPM Service for Apache](Restart-PHP-FPM)
- [MySQL Server](Restart-MySQL)
- [Mail Server (Postfix/Dovecot)](Restart-Mail) (`/go/checkmail`)
- [FTP Server (VSFTPD)](Restart-FTP)
- [SSH Server](Restart-SSH)
- [DNS Server](Restart-DNS)
- [Reboot](Reboot)

### GoAdmio (Panel)
- [Upgrade to Latest Version](Upgrade) (`/go/update`)
- [Change Log](Change-Log)
- [Disk Usage](Disk-Usage)
- [Memory Usage](Memory-Usage)

---

## User Panel — Full Feature Map

Per-account controls, available to every hosting account owner.

### Email
- [Email Accounts](Email-Accounts)
- [Default Address](Default-Address)
- [Forwarders](Forwarders)
- [Autoresponders](Autoresponders)
- [Custom SMTP Relay](Custom-SMTP-Relay)
- [Undelivered Emails](Undelivered-Emails)
- [Email Tracking](Email-Tracking)
- [Contacts](Contacts)
- [IP Spam Filter](IP-Spam-Filter)
- [SPF / DKIM](SPF-DKIM)
- [Auto-Delete Old Messages](Auto-Delete-Old-Messages)

### Files & FTP
- [File Manager](File-Manager)
- [FTP Accounts](FTP-Accounts)
- [Directory Privacy](Directory-Privacy)
- [FTP Logs](FTP-Logs)

### Databases
- [MySQL Databases](MySQL-Databases)
- [phpMyAdmin](phpMyAdmin)
- [Adminer](Adminer)
- [Repair MySQL Database](Repair-MySQL-Database)
- [SQLite](SQLite)
- [Mobile API](Mobile-API)

### Backup
- [Backup Wizard](Backup-Wizard)

### Accounts & Plans
- [Password Modification](Password-Modification)
- [Fix Permissions](Fix-Permissions)
- [MultiPHP Manager](MultiPHP-Manager)

### Domains
- [Create Subdomain](Create-Subdomain)
- [Addon Domains](Addon-Domains)
- [Domain Aliases](Domain-Aliases)
- [Change Document Root](Change-Document-Root)
- [Website Time](Website-Time)
- [Contact Information](Contact-Information)
- [DNS Manager](DNS-Manager)
- [Cache Website](Cache-Website)

### Metrics
- [View Bandwidth Usage](View-Bandwidth-Usage)

### Domain API
- [Cloudflare Proxy](Cloudflare-Proxy)

### Security
- [IP Blocker](IP-Blocker)
- [Install Free SSL Certificate](Install-Free-SSL)
- [Check SSL Certificate](Check-SSL-Certificate)
- [Install Paid SSL Certificate](Install-Paid-SSL)
- [PHP Encryption](PHP-Encryption)
- [Two-Factor Authentication](Two-Factor-Auth)
- [Change WordPress Password](Change-WordPress-Password)

### DNS Tools
- [Whois](Whois)
- [Track DNS](Track-DNS)
- [Nameserver Lookup](Nameserver-Lookup)
- [CNAME Lookup](CNAME-Lookup)
- [MX Lookup](MX-Lookup)
- [TXT Lookup](TXT-Lookup)
- [Ping](Ping)

### Scripts (One-Click Installers)
- [WordPress](WordPress)
- [Joomla](Joomla)
- [Drupal](Drupal)
- [phpBB](phpBB)
- [myBB](myBB)
- [MediaWiki](MediaWiki)
- [LiteCart](LiteCart)
- [osCommerce](osCommerce)
- [Zen Cart](Zen-Cart)
- [Open Cart](Open-Cart)
- [Piwigo](Piwigo)
- [Espo CRM](Espo-CRM)
- [osTicket](osTicket)
- [More Scripts](More-Scripts)

---

## CLI Command Reference (`/go`)

All admin actions are scriptable. See the full [Command Reference](Command-Reference).

```bash
# Install (Full)
curl -s -o latest -L https://download.goadmio.com && chmod +x latest && ./latest

# Install (Lite — for 1–2 GB VPS)
curl -s -o latest -L https://download.goadmio.com && chmod +x latest && ./latest lite

# Update
/go/update

# Force update
curl -s -o latest -L https://download.goadmio.com && chmod +x latest && ./latest update