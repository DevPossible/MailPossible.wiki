# Mail Accounts

The **Accounts** page lists the mailboxes MailPossible sorts. The free edition processes one; see [Free and Licensed](Free-and-Licensed). An account added beyond that is kept, switched off. Each row shows when the account was last checked and how much of its mail is processed and waiting; **Sync** checks it for new mail now rather than at its next check.

**For Gmail and Outlook, connect through [Maton](Provider-Maton).** It is the recommended way: one Maton API key, and no application of your own to register with Google or Microsoft. The other ways below remain supported.

## Maton (recommended)

Maton keeps the sign-ins for Gmail and Outlook mailboxes, so neither needs your own Google or Microsoft application. Set it up once under **Providers › Maton** with one API key, then connect and link each mailbox there. The **Accounts** page's **Connect Gmail or Outlook through Maton** button opens it. See [Maton](Provider-Maton).

## IMAP

**Add IMAP account** takes the server, port, user name and password. **Test sign-in** checks them before saving, and **Choose from the server's folders** picks the folders to watch. With TLS off, MailPossible uses STARTTLS when the server offers it.

Archive, Trash and Spam use the folders the server marks for them. If the server marks none, MailPossible looks for the usual names, such as Archive, Trash, Deleted Items, Spam and Junk. It makes an Archive or Spam folder when there is none, but never a Trash folder. A message it cannot move to Trash waits for review instead.

## Gmail

Gmail signs in with Google, using your own Google Cloud application, and is read over IMAP or the Gmail API. Set it up once under **Providers › Google**, then press **Sign in with Google**. See [Gmail and Google Workspace](Provider-Google).

## Outlook and Microsoft 365

Outlook signs in with a code, using your own app registration, and is read over IMAP or Microsoft Graph. Set it up once under **Providers › Microsoft**, then press **Sign in with Microsoft**. See [Outlook.com and Microsoft 365](Provider-Microsoft).

## Nylas

One Nylas application reaches many mailboxes through one API key. It is still supported, but Maton is now recommended in its place. See [Nylas](Provider-Nylas).

## Other providers

[Yahoo](Provider-Yahoo), [AOL](Provider-AOL), [iCloud](Provider-iCloud), [Fastmail](Provider-Fastmail), [Zoho](Provider-Zoho), [GMX](Provider-GMX), [Proton Mail](Provider-Proton) and [any other IMAP server](Provider-IMAP).

## Signing in again

When a provider stops accepting MailPossible's sign-in, the account shows **Sign in again**. Use the button on its row, signing in as the same address.
