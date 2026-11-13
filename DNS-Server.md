# DNS Server

This page restarts the **DNS Server** — the **BIND** (`named`) service that answers DNS queries for the zones hosted on the server. It is a single-step confirmation screen: once you confirm, the name server is stopped and started again, and **all DNS resolution for hosted domains is interrupted** for the duration.

Location: **Admin Panel → Restart Services → DNS Server**

> **Warning:** While the DNS server is down, **every domain whose zone it serves will fail to resolve**. Visitors get "server not found" errors, mail delivery is delayed, and any service that depends on those hostnames — including parts of the panel — may be affected. Restart during a low-traffic window where possible.

---

## Overview

The DNS server is the authoritative name server for the domains hosted on the machine. It publishes the records you edit in [DNS Manager](DNS-Manager) — A, AAAA, CNAME, MX, TXT, and so on — so the rest of the internet can find the websites and mailboxes on the server.

GoAdmio uses **BIND** (the `named` daemon) as the DNS server. It listens on **port 53** (UDP and TCP) and loads its zones from configuration files on disk at startup.

Use this page when:

- Domains on the server **fail to resolve** and other servers report `SERVFAIL` or timeouts.
- You changed a **zone file** and the change has not propagated — although a **reload** is usually sufficient for zone changes.
- You changed **`named.conf`** or a global option (forwarders, recursion policy, listen addresses) and need it applied.
- You changed **DNSSEC** keys or signing policy.
- You are recovering from a hung `named` process, a corrupted journal, or an exhausted file-descriptor limit.

> **Prefer a reload when possible.** BIND supports `rndc reload` (or `named-checkconf` + reload) to apply **zone and most configuration changes without downtime**. Use this page when the service is unhealthy or the change genuinely requires a full restart.

---

## What the Page Shows

| Element | Description |
|---|---|
| **Breadcrumb** | `Home » Restart Services » DNS Server` — links back to the section index. |
| **Title** | **DNS Server** with the service icon. |
| **Confirmation text** | *"Are you sure you wish to restart this service?"* |
| **Yes button** | Immediately sends the restart request. There is no separate **Cancel** button. |

To abort, navigate away using the breadcrumb, the sidebar, or the browser back button — nothing is sent until you click **Yes**.

---

## How to Restart the DNS Server

1. Open **Admin Panel → Restart Services → DNS Server**.
2. Confirm you are on the right page — the breadcrumb should read `Home » Restart Services » DNS Server`.
3. Click **Yes**.
4. The request is sent immediately; the page does not show a second confirmation or a progress indicator.
5. Verify the result on [Service Status](Service-Status) — see *After the Restart* below.

> **Note:** Clicking **Yes** restarts the service right away. There is no undo and no rollback — if a zone file or configuration is broken, BIND may fail to start and **every hosted domain will stop resolving** until the error is fixed.

---

## Before You Restart

Restarting is safe only if the configuration and every zone file are valid. BIND validates zones at load time; **one bad zone file can prevent the service from starting**, taking down domains that were not even part of the change.

1. **Check what changed.** Review recent edits in [DNS Manager](DNS-Manager) or any zone file or `named.conf` edit made directly.
2. **Validate the configuration** — if you have shell access, run from [Terminal](Terminal):
   - `named-checkconf` — validates `named.conf` and every file it includes.
   - `named-checkconf -z` — also loads and validates every zone.
   - `named-checkzone example.com /path/to/example.com.db` — validates a single zone file.
   Any of these reporting an error means **do not restart** until it is fixed.
3. **Check zone serial numbers.** If you edited a zone, confirm the SOA serial was incremented. BIND will load the new file on restart regardless, but secondaries and caches will **not** pick up the change unless the serial increases.
4. **Check for DNSSEC signing errors** if the zone is signed — a bad key or an expired signature can prevent the zone from loading.
5. **Check disk space** — BIND writes journals and logs; a full disk can prevent it from starting. See [Server Information](Server-Information).
6. **Note the current state** in [Service Status](Service-Status) — process ID and uptime — so you can confirm the restart actually happened.

> **Tip:** The most common cause of a DNS outage after a restart is a **single malformed zone file**. `named-checkconf -z` catches it before the service goes down.

---

## What Happens During a Restart

| Phase | Effect |
|---|---|
| **Stop** | `named` stops answering queries on port 53. Authoritative answers for hosted zones are unavailable; cached answers held by resolvers upstream continue to be served until their TTL expires. |
| **Start** | A new `named` process is spawned and reads `named.conf`. |
| **Zone load** | Every configured zone is parsed and loaded. If any zone fails to load, `named` may refuse to start — depending on configuration — or may start with that zone unavailable. |
| **Listening** | The server begins answering DNS queries again on port 53. |

**Key point:** DNS is heavily cached. Because resolvers cache answers for the record's TTL, a short restart may be **invisible** to most users — their resolver still holds a valid cached answer. The domains that suffer are those whose answers are not cached, or which are being queried for the first time.

Compared with a **graceful reload**:

| | **Restart** (this page) | **Reload** (`rndc reload`) |
|---|---|---|
| **Process ID** | Changes | Stays the same |
| **Query answering** | Interrupted for the duration | Continuous |
| **Zone files** | Re-read from disk | Re-read from disk |
| **Configuration** | Fully re-read | Most options re-read; some require restart |
| **Picks up config errors** | Fails to start if invalid | Fails to reload; old config keeps running |
| **Use when** | Service is unhealthy, or a change requires a full restart | You changed zones or most options and the service is healthy |

> **Note:** Because a failed restart leaves DNS **down**, every hosted domain stops resolving until the configuration is fixed and a restart succeeds. Unlike HTTP, there is no fallback — clients simply get no answer.

---

## After the Restart

1. Open [Service Status](Service-Status) and confirm the DNS server is **running** with a **new start time**.
2. Confirm the **process ID has changed** — use [Process Monitor](Process-Monitor) to inspect the `named` process.
3. **Query the server directly** — use [Track DNS](Track-DNS) or [Nameserver Lookup](Nameserver-Lookup) to confirm it answers for a hosted zone.
4. **Test a specific record** — use [MX Lookup](MX-Lookup), [TXT Lookup](TXT-Lookup), or [CNAME Lookup](CNAME-Lookup) to confirm the records you changed are served.
5. **Check the log for zone load errors** — a zone that failed to load is reported at startup and usually makes that domain unresolvable while the rest work.
6. If DNS still fails:
   - **Connection refused on port 53** → `named` is not running; check the log for a startup error. One bad zone can stop the entire service.
   - **`SERVFAIL` for every domain** → the service is up but has no valid zones loaded; check `named.conf` and the zone directory.
   - **`SERVFAIL` for one domain** → that zone file is malformed or its SOA serial is invalid; run `named-checkzone` on it.
   - **`REFUSED`** → the query came from an address not permitted by the `allow-query` / `allow-recursion` ACLs.
   - **Stale answers after a change** → the SOA serial was not incremented, or a downstream resolver is still caching. Check the serial and wait for the TTL to expire.
   - **DNSSEC validation failures** → signatures are expired or the key changed without updating the DS record at the registrar.
   - **Port 53 already in use** → another resolver (systemd-resolved, dnsmasq) is bound to port 53; stop it or reconfigure the listen addresses. See [Ports in Use](Ports-In-Use).

---

## Zone Changes and Propagation

Restarting the server makes it **load the current zone files from disk**. It does **not** push the change to the rest of the internet — that happens through DNS propagation.

| What you changed | What makes it take effect |
|---|---|
| A record inside a zone | Zone reload (or restart) — the server serves the new record immediately |
| A zone's SOA serial | Must increase for secondaries and caches to notice the change |
| A nameserver for the domain | Must be updated at the **domain registrar** — the server restart has no effect on delegation |
| A DNS provider or nameserver IP | Registrar delegation plus time for the old NS TTL to expire |

> **Tip:** If a change appears to "not work" after a restart, check propagation with [Track DNS](Track-DNS) and [Nameserver Lookup](Nameserver-Lookup) before restarting again — the server is often already serving the correct answer and an upstream cache is the reason the change is not visible.

---

## Secondary and Recursive Servers

Depending on the server's role, a restart has different blast radius:

- **Authoritative only** — the restart affects only the zones this server hosts.
- **Also a recursive resolver** — any client configured to use this server for resolution loses DNS entirely during the restart.
- **Secondary for external zones** — the server stops answering for those zones too, but the primary continues to serve; secondaries retry automatically.
- **Forwarding to upstream resolvers** — forwarder configuration is re-read on restart; a broken forwarder entry makes recursion fail even though `named` is running.

> **Tip:** If clients on the server itself use `127.0.0.1` for DNS, the restart also breaks **their** name resolution — including package installs, mail delivery lookups, and any panel feature that resolves a hostname.

---

## Restarting Other Services

The DNS server is only one of the services on this page. The same confirmation flow applies to each:

| Service | Page |
|---|---|
| NGINX | [HTTP Server (NGINX)](HTTP-Server-NGINX) |
| Apache (if installed) | [HTTP Server (Apache)](HTTP-Server-Apache) |
| PHP-FPM for Apache | [PHP-FPM Service for Apache](PHP-FPM-Service-Apache) |
| MySQL / MariaDB | [MySQL Server](MySQL-Server) |
| Mail (Postfix/Dovecot) | [Mail Server (Postfix/Dovecot)](Mail-Server-Postfix-Dovecot) |
| FTP (VSFTPD) | [FTP Server (VSFTPD)](FTP-Server-VSFTPD) |
| SSH | [SSH Server](SSH-Server) |
| Whole server | [Reboot](Reboot) |

> **Tip:** Restart only the service that needs it. A [Reboot](Reboot) takes every service down and should be a last resort.

---

## Related Pages

| Page | Why |
|---|---|
| [Service Status](Service-Status) | Confirm the DNS server is running and see its start time. |
| [Process Monitor](Process-Monitor) | Inspect the `named` process. |
| [Ports in Use](Ports-In-Use) | Confirm port 53 is listening after the restart. |
| [DNS Manager](DNS-Manager) | Edit zone records — changes need a reload or restart to take effect. |
| [Nameservers](Nameservers) | Configure the nameservers this server advertises. |
| [Change Hostname](Change-Hostname) | The server's own hostname must resolve — affected by this service. |
| [Resolver Configuration](Resolver-Configuration) | Configure which resolvers the server itself uses. |
| [Track DNS](Track-DNS) | Trace resolution for a domain after the restart. |
| [Nameserver Lookup](Nameserver-Lookup) | Confirm the NS records being served. |
| [MX Lookup](MX-Lookup) | Confirm mail routing records after the restart. |
| [TXT Lookup](TXT-Lookup) | Confirm SPF/DKIM/verification records are served. |
| [CNAME Lookup](CNAME-Lookup) | Confirm alias records are served. |
| [Ping](Ping) | End-to-end check that a hostname resolves and responds. |
| [Server Information](Server-Information) | Check disk usage before restarting. |
| [Terminal](Terminal) | Run `named-checkconf -z` and `named-checkzone` to validate before restarting. |
| [Command Reference](Command-Reference) | Script the restart instead of using the panel. |

---

## Notes

- This page performs a **full restart** of the DNS server, not a graceful reload.
- **All hosted domains stop resolving** for the duration — though upstream caches may mask a short restart.
- **One malformed zone file can prevent the service from starting** and take down domains unrelated to the change.
- **A restart does not update registrar delegation** — nameserver changes at the registrar are a separate step.
- **SOA serials must be incremented** for zone changes to reach secondaries and caches.
- The action is sent as soon as you click **Yes**; there is no progress bar. Verify the outcome in [Service Status](Service-Status).
- The button issues a request to the panel's `named.php` handler with the restart action.
- If the DNS server fails to start, resolution stays **down** for every hosted zone until the configuration is fixed and a restart succeeds. There is no automatic rollback.
- **Run `named-checkconf -z` before restarting.** It catches the zone errors that would otherwise turn a routine restart into a DNS outage.
- Check the BIND log from [Terminal](Terminal) if the service fails to start — the error names the offending file and line.