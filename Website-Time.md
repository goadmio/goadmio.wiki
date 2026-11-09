# Website Time

This page explains how to set a **per-domain timezone** in GoAdmio. Unlike the server-wide timezone (see [Server Time](Server-Time)), this setting changes the timezone that PHP uses for a **specific website** — useful when a site's users or schedule live in a different timezone from the server.

Location: **Admin Panel → Domains → Website Time**  
Location (User Panel): **Domains → Website Time**

---

## Overview

The **Website Time** page lets you assign a timezone to an individual domain. This timezone is applied to that domain's **PHP runtime** (via its PHP-FPM pool), so PHP functions like `date()`, `time()`, and any script that relies on the default timezone use the value you set here — instead of the server's global timezone.

Use this page when:

- A website's audience, business hours, or scheduled content are in a different timezone from the server
- An application displays times in local time and you want that to match a specific region
- You need to test how a site behaves in another timezone without changing the whole server

> **Note:** This setting affects **PHP for the selected domain** only. It does **not** change the system clock, cron schedules, log timestamps, or other domains. For the server-wide timezone, see [Server Time](Server-Time).

---

## What the Page Shows

At the top of the page, the current time is displayed:
