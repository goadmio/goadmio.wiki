# Cache Website

### What this saves

| Resource | Without cache | With cache (hit) |
|---|---|---|
| **PHP execution** | Runs on every request | Skipped entirely |
| **MySQL queries** | 30–80+ per page load | Zero |
| **Time to first byte (TTFB)** | Slow (full render) | Fast (static file served) |
| **CPU / memory** | High under load | Minimal |

This is why caching is one of the highest-impact optimizations: it removes the two most expensive parts of serving a page — PHP and the database — for every cached hit.

> **Tip:** The effect is most visible on **high-traffic** pages. A page viewed 1,000 times per hour with a 1-hour TTL runs PHP/MySQL **once** instead of 1,000 times.

---

## What the Page Shows

| Column | Description |
|---|---|
| **Domain** | The domain whose cache is being configured |
| **Cache TTL** | Seconds a cached page is served before regeneration (e.g., `86400` = 24 hours) |
| **Length** | Minimum URL path length that must be **exceeded** for a page to be cached. `0` = no length restriction |
| **URL Exclude** | Paths excluded from caching (e.g., `admin`, `cart`, `login`, `checkout`) |
| **Active** | Whether caching is enabled for the domain (checkbox or toggle) |
| **Purge Cache** | Button to clear all cached pages for the domain |

---

## Fields Explained

### Cache TTL

Time-to-live for a cached page, in **seconds**.

| Value | Meaning |
|---|---|
| `0` | Caching disabled for the domain (or always regenerate) |
| `3600` | 1 hour |
| `86400` | 24 hours (default) |
| `604800` | 7 days |

> **Tip:** Start with `3600` (1 hour) for sites with frequent content updates. Use `86400` or higher for static sites where content rarely changes. Lower the TTL if visitors report stale content.

### Length

The **minimum URL path length** (in characters) that a page must **exceed** to be cached. The length is measured on the **path portion after the domain** — everything after `https://domain/`.

- A page whose path length is **greater than** the configured Length **will be cached**.
- A page whose path length is **less than or equal to** the configured Length **will not be cached**.

| URL | Path | Length | Cached if Length = 2? |
|---|---|---|---|
| `https://domain/` | *(empty)* | `0` | ❌ No (0 is not > 2) |
| `https://domain/en` | `en` | `2` | ❌ No (2 is not > 2) |
| `https://domain/blog` | `blog` | `4` | ✅ Yes (4 > 2) |
| `https://domain/blog/post` | `blog/post` | `9` | ✅ Yes (9 > 2) |
| `https://domain/category/subcategory/item` | `category/subcategory/item` | `26` | ✅ Yes (26 > 2) |

**How it applies:**

- **Length `0`** — no length restriction; every page is cached regardless of path length (subject to **URL Exclude**).
- **Length `2`** — only pages with a path **longer than 2 characters** are cached (e.g., `/blog` = 4 ✅), while `/en` (2) and the root `/` (0) are **not** cached.
- **Length `10`** — pages with a path **longer than 10 characters** are cached (e.g., `/category/item` = 13 ✅), while `/blog/post` (9) is **not** cached.

> **Tip:** Set **Length** to `0` (no restriction) for most sites. Use a positive value when you want to cache only **longer paths** and skip very short paths like the homepage or language roots.

> **Warning:** A high **Length** (e.g., `10`) may skip important short paths like `/`, `/en`, and `/blog/post`. If caching seems to have no effect, check that **Length** is not set too high.

### URL Exclude

A **space-separated** list of URL patterns that must **not** be cached. Separate each entry with a space (e.g., `admin login cart checkout my-account api`).

Common exclusions:

| Path | Why exclude |
|---|---|
| `admin` | Admin panel must always be fresh and user-specific |
| `wp-admin` | WordPress admin area |
| `wp-login.php` | Login pages must never be cached |
| `login`, `signin` | Authentication pages |
| `cart`, `checkout` | Per-user shopping cart |
| `my-account` | Logged-in customer area |
| `api` | API endpoints must return live data |
| `*` (or specific query strings) | Pages with query parameters that change content |

> **Warning:** Excluding too little can cause logged-in users to see another user's cached page — a serious privacy and security issue. Always exclude authentication, account, cart, and admin paths.

### Active

Enables or disables caching for the domain without deleting its cache configuration.

> **Tip:** You can temporarily disable caching to debug a content issue, then re-enable it once resolved.

### Purge Cache

Clears all cached pages for the domain. The next visitor triggers a fresh generation.

> **Tip:** Purge after publishing major content changes, changing the theme, or updating plugins that affect page output.

---

## How to Enable Caching for a Domain

1. Log in to the **GoAdmio Admin Panel** (or User Panel).
2. Navigate to **Domains → Cache Website**.
3. Locate the domain in the list.
4. Set **Cache TTL** (e.g., `86400` for 24 hours, `3600` for 1 hour).
5. Set **Length** — `0` for no restriction (recommended), or a positive value to cache only paths longer than that value.
6. Enter **URL Exclude** paths separated by spaces (`admin login cart checkout my-account api`).
7. Check **Active**.
8. Click **Save** (or the save icon).

The domain begins caching pages immediately.

---

## How to Purge the Cache

1. Open **Domains → Cache Website**.
2. Locate the domain.
3. Click **Purge Cache**.
4. Confirm if prompted.

The cached pages are deleted. New requests regenerate fresh pages.

> **Tip:** Consider purging after deploying code changes, changing the theme, or installing/updating plugins — otherwise visitors may see old HTML for up to one TTL period.

---

## Recommended Settings by Site Type

| Site type | Cache TTL | Length | URL Exclude |
|---|---|---|---|
| **Static brochure site** | `86400` (24 h) | `0` | `admin` |
| **Blog / news** | `3600` (1 h) | `0` | `admin login preview` |
| **WordPress** | `3600` – `86400` | `0` | `wp-admin wp-login.php cart checkout my-account` |
| **WooCommerce** | `1800` – `3600` | `0` | `wp-admin wp-login.php cart checkout my-account api` |
| **Documentation** | `86400` | `0` | `admin search` |
| **API backend** | `0` (disabled) | — | — |
| **Logged-in dashboard** | `0` (disabled) | — | — |

> **Note:** Keep **Length** at `0` unless you deliberately want to cache only paths longer than a certain length. **URL Exclude** is the correct control for skipping specific dynamic pages, not **Length**.

> **Note:** Always combine full-page caching with application-level cache invalidation (e.g., a WordPress cache plugin that purges the full-page cache when content changes). Otherwise visitors may see stale content until the TTL expires.

---

## Interoperability

Full-page caching works best when combined with:

| Layer | Purpose |
|---|---|
| **Browser caching** | Static assets (CSS, JS, images) cached client-side via `.htaccess` headers |
| **Object caching** | Redis or Memcached for database query results |
| **OPcache** | PHP bytecode cache — enabled at the PHP level |
| **CDN** | Edge caching for static and dynamic content — see [Cloudflare Proxy](Cloudflare-Proxy) |

---

## Related Pages

- [DNS Manager](DNS-Manager) — DNS records for the domain
- [Install Free SSL Certificate](Install-Free-SSL) — HTTPS for cached pages
- [Change Document Root](Change-Document-Root) — where the site is served from
- [Cloudflare Proxy](Cloudflare-Proxy) — edge caching and CDN
- [Apache Configuration](Apache-Configuration) — web server caching headers
- [PHP Configuration](PHP-Configuration) — PHP-level caching directives
- [Website Time](Website-Time) — timezone shown to visitors

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| Caching has no effect on short pages | **Length** set too high (e.g., `10`) | Lower **Length** or set to `0` (no restriction) |
| Caching has no effect on deep pages | **Length** set too low (e.g., `2`) | Increase **Length** or set to `0` (no restriction) |
| Caching shows "no effect" on speed or database load | Pages aren't actually being cached, **or** PHP/MySQL isn't the bottleneck | Confirm pages are cached (see below); check [Apache Status](Apache-Status), [Process Monitor](Process-Monitor), and [MySQL Databases](MySQL-Databases) for the real bottleneck |
| Logged-in users see another user's page | Authentication/account paths not excluded | Add `login my-account cart checkout wp-admin` to **URL Exclude** |
| Content changes not appearing | Cached page still within TTL | Click **Purge Cache**; lower TTL for frequently updated sites |
| Admin panel is broken or outdated | Admin path cached | Exclude `admin` and `wp-admin` from caching |
| Cart empties or items disappear | Cart pages cached | Exclude `cart checkout my-account` |
| Site shows old theme after update | Theme assets and HTML cached | Purge cache; also clear browser and CDN caches |
| API returns stale data | API endpoint cached | Add `api` (or specific endpoints) to **URL Exclude** |
| Cache grows very large | No **Length** limit | Set a reasonable **Length**, or lower TTL |

### Confirming pages are actually cached

If caching appears to have no effect, verify that pages are **being stored** at all:

1. **Check TTL and Length:** TTL must be > `0`; the page's path length must **exceed** **Length**; the path must **not** match **URL Exclude**.
2. **Check cookies:** Pages that set a session cookie on every request may be skipped by the cache.
3. **Check the request:** Visit a page twice in a row (or use `curl -I` and compare response times). A cached hit is noticeably faster and may show a cache header.
4. **Check the bottleneck:** If PHP and MySQL are **not** the bottleneck, caching won't make the site faster. Look at [Apache Status](Apache-Status) (CPU/memory), [Process Monitor](Process-Monitor), [MySQL Databases](MySQL-Databases) (slow queries), large images, and whether a CDN is needed.

> **Note:** The biggest gains come from **high-traffic** pages. A page requested once a day sees little benefit; a page requested thousands of times per hour sees a dramatic reduction in PHP and MySQL load.

---

*Last updated: 2026-11-08*