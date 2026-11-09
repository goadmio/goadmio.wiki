
This means the **PTR record** for the server's IP does **not** match the hostname you are using. A reverse DNS mismatch:

- Lowers mail deliverability (receivers often reject or spam-filter mismatched HELO names)
- Can cause other services that verify hostnames to fail

To fix it:

1. Log in to your **hosting provider's control panel** (or ask them) and set the **reverse DNS / PTR** record for the server IP to the same hostname.
2. Wait for DNS propagation (minutes to hours depending on TTL).
3. Reload this page — the warning should disappear.

> **Tip:** The hostname and the PTR record must **match exactly** (e.g., both `mail.example.com`). A mismatch is one of the most common causes of outgoing mail landing in spam.

---

## After Changing

- **Verify the hostname:** Run `hostname` and `hostname -f` in a shell to confirm.
- **Check reverse DNS:** See [Track DNS](Track-DNS) or use `dig -x <server-ip>`.
- **Restart mail:** Mail servers cache the hostname — restart to pick up the change. See [Restart Mail](Restart-Mail).
- **Recheck SPF/DKIM:** If the hostname changed, verify SPF and DKIM records still align. See [SPF / DKIM](SPF-DKIM).

---

## Related

- [Resolver Configuration](Resolver-Configuration)
- [Nameservers](Nameservers)
- [DNS Manager](DNS-Manager)
- [Track DNS](Track-DNS)
- [Restart Mail](Restart-Mail)
- [SPF / DKIM](SPF-DKIM)
- [Command Reference](Command-Reference)

---

*Need to script hostname changes? See the [Command Reference](Command-Reference) for the relevant `/go` commands.*