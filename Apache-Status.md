# Apache Status

This page explains the **Apache Status** screen in the GoAdmio Admin Panel. It provides a real-time view of the Apache web server's activity, worker processes, and request handling.

Location: **Admin Panel → Server Management → Apache Status**

---

## Overview

The **Apache Status** page displays live information about the Apache HTTP server (`httpd`) running on your GoAdmio server. It uses Apache's `mod_status` module to report on traffic, active requests, worker states, and overall server load.

GoAdmio provides this interface as part of its **Server Status & Monitoring** feature set, giving administrators visibility into how the web server is performing [citation:1].

> **Note:** This page reflects Apache only. If you are running NGINX as your web server, Apache Status will show no data or will be unavailable.

---

## What the Page Shows

### Header Information

| Item | Description |
|---|---|
| **Server Version** | The version of Apache running on the server |
| **Server Built** | The date Apache was compiled/installed |
| **Current Time** | The current server time |
| **Restart Time** | When Apache was last restarted |
| **Server uptime** | How long Apache has been running since the last restart |
| **Total accesses** | Total number of HTTP requests served |
| **Total Traffic** | Total data transferred, in MB |
| **CPU Usage** | Current CPU load percentage and total CPU time used |

### Scoreboard (Worker Status)

The scoreboard shows each Apache worker process and its current state. This is the most useful section for diagnosing performance issues.

| Column | Description |
|---|---|
| **Srv** | Worker slot number |
| **PID** | Operating system process ID |
| **Acc** | Requests served (connection / child / slot) |
| **M** | Mode of operation |
| **CPU** | CPU usage by this worker |
| **SS** | Seconds since the most recent request started |
| **Req** | Milliseconds taken to process the most recent request |
| **Conn** | KB transferred to the client for this connection |
| **Child** | Total KB transferred by this child process |
| **Slot** | Total MB transferred by this slot |
| **Client** | IP address of the requester |
| **VHost** | Domain being accessed |
| **Request** | HTTP request line (e.g., `GET /index.php`) |

### Mode of Operation (M Column)

| Symbol | Meaning |
|---|---|
| `_` | Waiting for a connection |
| `S` | Starting up |
| `R` | Reading the request |
| `W` | Sending the reply |
| `K` | Keep-alive (read) |
| `D` | DNS lookup |
| `C` | Closing the connection |
| `I` | Idle worker cleanup |
| `.` | Idle worker (open slot, no process) |

> **Tip:** A scoreboard full of `W` (Sending reply) workers indicates the server is actively busy. Many `_` (Waiting) or `.` (Idle) workers indicate the server is underutilized.

---

## Real-Time Request Monitoring via CLI

For a dynamic, interactive view of active HTTP requests (similar to the Linux `top` command), GoAdmio provides the `httptop` command:

```bash
/go/httptop