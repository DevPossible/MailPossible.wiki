# Yahoo Mail

Yahoo does not accept your normal password from other programs. It is added as an IMAP account.

## Get ready

1. Open [Yahoo account security](https://login.yahoo.com/account/security).
2. Turn on two-step verification if asked, and **generate an app password** for MailPossible.

## Add the account

On the **Accounts** page press **Add IMAP account**:

| Setting | Value |
| --- | --- |
| IMAP server | `imap.mail.yahoo.com` |
| Port | 993, with **TLS from the start** on |
| Username | Your full email address |
| Password | The app password |

Press **Test sign-in**, then **Save**.

If the sign-in is refused, see [Generic IMAP](Provider-IMAP#troubleshooting). Providers change these settings from time to time; their own help is the last word.
