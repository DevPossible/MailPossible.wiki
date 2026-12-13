# Zoho Mail

Zoho needs IMAP switched on. Some free plans do not include it. It is added as an IMAP account.

## Get ready

1. In Zoho Mail, open **Settings › Mail Accounts** and turn on **IMAP Access**. The same page shows your server name.
2. With two-factor sign-in, make an application-specific password in your Zoho account.

## Add the account

On the **Accounts** page press **Add IMAP account**:

| Setting | Value |
| --- | --- |
| IMAP server | `imap.zoho.com` |
| Port | 993, with **TLS from the start** on |
| Username | Your full email address |
| Password | Your password, or the application-specific password |

Press **Test sign-in**, then **Save**.

The server depends on your account: paid organization accounts use `imappro.zoho.com`, and accounts in other regions end differently, such as `.eu`. Use the name your settings page shows.

If the sign-in is refused, see [Generic IMAP](Provider-IMAP#troubleshooting). Providers change these settings from time to time; their own help is the last word.
