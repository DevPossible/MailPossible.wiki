# Generic IMAP

Nearly every mail service, web host and company mail server offers IMAP. On the **Accounts** page press **Add IMAP account**.

## Find the settings

Look in this order:

1. Your provider's help pages, searching for *IMAP settings*.
2. A mail program that already reads the mailbox: its account settings show the server, port and encryption.
3. Your web host's control panel. cPanel, for example, shows them under **Email Accounts › Connect Devices**.

## Common settings

| Setting | Usually |
| --- | --- |
| IMAP server | `imap.example.com` or `mail.example.com` |
| Port | 993, with **TLS from the start** on |
| Older servers | 143, with **TLS from the start** off (STARTTLS) |
| Username | The whole email address; some hosts want only the part before `@` |
| Password | The mailbox password, or an app password where two-factor sign-in is on |

With **TLS from the start** off, MailPossible uses STARTTLS when the server offers it, and sends the password unencrypted when it does not. Use 993 where you can.

An SMTP or POP server name is not the IMAP server. MailPossible does not use POP.

## Folders

Press **Choose from the server's folders** to pick what is watched; `INBOX` is the default. MailPossible files into the folders the server marks as Archive, Trash and Spam, or the usual names. It makes an Archive or Spam folder when there is none, but never a Trash folder.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Sign-in refused | Check that IMAP is switched on for the mailbox, try the whole address as the username, and use an app password. |
| Certificate error | Use the server name the certificate was issued to. A self-signed certificate is accepted only if this computer (or container) trusts it. |
| Connection times out | Check the port, and that a firewall allows outgoing connections to it. |

See also the guides for [Yahoo](Provider-Yahoo), [AOL](Provider-AOL), [iCloud](Provider-iCloud), [Fastmail](Provider-Fastmail), [Zoho](Provider-Zoho), [GMX](Provider-GMX) and [Proton Mail](Provider-Proton).
