# Server Time

| Element | Description |
|---|---|
| **Current Time** | The server's current date and time in the configured timezone. |
| **Timezone (right side)** | The active timezone, e.g. `Africa/Cairo`. |

---

## Update Time Zone Database

Click **Update Time Zone Database** to refresh the server's copy of the timezone database (tzdata).

> **Tip:** Run this after a DST rule change in your region, or if a timezone is missing from the dropdown. It does not change the active timezone — only the database of available rules.

---

## Change the Server Timezone

### Via the Admin Panel

1. Log in to the **GoAdmio Admin Panel**.
2. Navigate to **Server Management → Server Time**.
3. Open the **Time Zone** dropdown and select the desired timezone. Timezones are listed by region and city (e.g. `Africa/Cairo`, `Europe/London`, `America/New_York`, `Asia/Tokyo`, `UTC`).
4. Click **Change Timezone**.

The change takes effect immediately. No reboot is required.

### Via CLI

GoAdmio provides a command that sets the timezone automatically — it **detects your current country and city** and applies the matching timezone:

```bash
/go/timezone