# Email Setup

### Create Email Account
1. Login as user
2. Go to Email > Email Accounts
3. Click Create
4. Enter: name@yourdomain.com + Password
5. Click Create

### Access Webmail
Go to: `https://webmail.yourdomain.com`
Or use Roundcube / SnappyMail from GoAdmio panel.

### Configure Email Client

**IMAP (Recommended)**
- Incoming: mail.yourdomain.com - Port 993 - SSL
- Outgoing: mail.yourdomain.com - Port 465 - SSL
- Username: full email address

**POP3**
- Incoming: mail.yourdomain.com - Port 995 - SSL

### Email Authentication
GoAdmio automatically configures:
- DKIM
- SPF
- DMARC

Check Email > Email Deliverability to verify records are valid.

### Spam Protection
Enable SpamAssassin from Email > Spam Filters to reduce spam.