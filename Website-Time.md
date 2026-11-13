# Website Time

This is the server's current time — useful as a reference when picking a timezone for the domain.

---

## Form Fields

| Field | Description |
|---|---|
| **Domain** | The domain whose PHP timezone you want to change. Selecting a domain loads its current timezone. |
| **Time Zone** | The timezone to assign to the domain's PHP runtime. Chosen from a full list of IANA timezones grouped by region (Africa, America, Antarctica, Asia, Atlantic, Australia, Europe, Indian, Pacific, UTC). |

> **Tip:** When you pick a different **Domain**, the **Time Zone** dropdown updates to show that domain's currently configured timezone — so you can see what is set before changing it.

---

## Change a Domain's Timezone

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Domains → Website Time**.
3. Select the **Domain** you want to configure.
4. In **Time Zone**, choose the desired timezone — for example `Africa/Cairo`, `Europe/London`, `America/New_York`, or `Asia/Tokyo`.
5. Click **Change Timezone**.

The change is applied to that domain's PHP runtime. No reboot is required.

### Via the User Panel

If enabled for the account:

1. Log in to the **User Panel**.
2. Navigate to **Domains → Website Time**.
3. Follow the same steps as above.

> **Note:** Feature availability in the User Panel depends on the account's package and the admin's permission settings.

---

## Timezone List

The dropdown includes all standard IANA timezones, grouped by region:

| Region | Example entries |
|---|---|
| **Africa** | `Africa/Cairo`, `Africa/Lagos`, `Africa/Nairobi`, `Africa/Johannesburg` |
| **America** | `America/New_York`, `America/Chicago`, `America/Denver`, `America/Los_Angeles`, `America/Sao_Paulo` |
| **Antarctica** | `Antarctica/McMurdo`, `Antarctica/Palmer` |
| **Arctic** | `Arctic/Longyearbyen` |
| **Asia** | `Asia/Dubai`, `Asia/Riyadh`, `Asia/Tokyo`, `Asia/Shanghai`, `Asia/Kolkata` |
| **Atlantic** | `Atlantic/Azores`, `Atlantic/Canary`, `Atlantic/Reykjavik` |
| **Australia** | `Australia/Sydney`, `Australia/Melbourne`, `Australia/Perth` |
| **Europe** | `Europe/London`, `Europe/Paris`, `Europe/Berlin`, `Europe/Moscow` |
| **Indian** | `Indian/Maldives`, `Indian/Mauritius`, `Indian/Reunion` |
| **Pacific** | `Pacific/Auckland`, `Pacific/Honolulu`, `Pacific/Fiji` |
| **UTC** | `UTC` |

> **Tip:** Pick the **city** timezone that matches the site's target region, not a fixed offset. City timezones follow DST rules automatically; a fixed offset does not.

---

## Website Time vs. Server Time

| Scope | Page | What it changes |
|---|---|---|
| **Whole server** | [Server Time](Server-Time) | The system clock timezone. Affects logs, cron, mail headers, and every domain without its own override. |
| **Single domain** | **Website Time** (this page) | The PHP runtime timezone for that domain only. Overrides the server timezone for that site's PHP scripts. |

> **Note:** If a domain has no Website Time override, its PHP scripts use the server's timezone. Setting Website Time gives the domain its own value without touching the server clock.

---

## After Changing

- **Verify in PHP:** On the site, check `date_default_timezone_get()` or the output of `date()` to confirm the new timezone is in use.
- **Application settings:** Some applications (WordPress, Joomla, etc.) store their own timezone setting. Website Time changes the PHP default; the app's own setting may still override it — check the app's configuration.
- **Cron:** Scheduled jobs on the domain use the **system** timezone (see [Server Time](Server-Time)), not the Website Time value.
- **Restart PHP-FPM:** If the change does not appear to take effect, restart the PHP-FPM service for that domain — see [Restart PHP-FPM](Restart-PHP-FPM).

---

## Related

- [Server Time](Server-Time) — server-wide timezone and time
- [DST Time](DST-Time) (`/go/dst`)
- [MultiPHP Manager](MultiPHP-Manager) — per-domain PHP version and FPM
- [Restart PHP-FPM](Restart-PHP-FPM)
- [Cron Jobs](Cron-Jobs) — note that cron uses the system timezone
- [Command Reference](Command-Reference)

---

*Need to script timezone changes? See the [Command Reference](Command-Reference) — `/go/timezone` sets the server timezone, and `/go/dst` configures Daylight Saving Time.*