# iCloud Mail

Apple requires an app-specific password, with two-factor authentication on your Apple Account. It is added as an IMAP account.

## Get ready

1. Sign in at [account.apple.com](https://account.apple.com/).
2. Under **Sign-In and Security › App-Specific Passwords**, make one for MailPossible.

## Add the account

On the **Accounts** page press **Add IMAP account**:

| Setting | Value |
| --- | --- |
| IMAP server | `imap.mail.me.com` |
| Port | 993, with **TLS from the start** on |
| Username | Your full iCloud address; if refused, the part before `@` |
| Password | The app-specific password |

Press **Test sign-in**, then **Save**.

If the sign-in is refused, see [Generic IMAP](Provider-IMAP#troubleshooting). Providers change these settings from time to time; their own help is the last word.
