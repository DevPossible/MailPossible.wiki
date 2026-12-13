# Mail Accounts

The **Accounts** page lists the mailboxes MailPossible sorts. The free edition processes one; see [Free and Licensed](Free-and-Licensed). An account added beyond that is kept, switched off. Each row shows when the account was last checked and how much of its mail is processed and waiting; **Sync** checks it for new mail now rather than at its next check.

## IMAP

**Add IMAP account** takes the server, port, user name and password. **Test sign-in** checks them before saving, and **Choose from the server's folders** picks the folders to watch. With TLS off, MailPossible uses STARTTLS when the server offers it.

Archive, Trash and Spam use the folders the server marks for them. If the server marks none, MailPossible looks for the usual names, such as Archive, Trash, Deleted Items, Spam and Junk. It makes an Archive or Spam folder when there is none, but never a Trash folder. A message it cannot move to Trash waits for review instead.

## Gmail

Gmail signs in with Google, using your own Google Cloud OAuth client. Set it up once under **Settings › Sign-in services › Google**:

- On the **desktop**, create a client of type **Desktop app**. Google returns to MailPossible on this computer.
- On a **server**, create a **Web application** client whose authorised redirect address is your site's address followed by `/oauth/callback/google`, for example `https://mail.example.com/oauth/callback/google`. Fill in **Redirect address** only if a proxy changes the address the browser sees.

Then press **Sign in with Google** on the Accounts page and allow access. The account appears when you have.

## Outlook and Microsoft 365

Outlook signs in with a code. It needs an Entra (Azure) app registration that allows public client flows:

- **Create the app registration for me** under **Settings › Sign-in services › Microsoft** makes one. Sign in with the code shown as someone allowed to register apps in your work or school directory; the registration is made and its ID saved. If MailPossible apps exist already, you can use one, replace it, or make another.
- Or make it yourself in the Azure portal and paste its **Application (client) ID**.

Then press **Sign in with Microsoft** on the Accounts page, open the address shown, and enter the code.

## Nylas

One Nylas application reaches many mailboxes through one API key. Under **Settings › Sign-in services › Nylas**, save the API key and region, then list the mailboxes and tick the ones to process. Unticking a mailbox switches its account off rather than deleting it, so its history stays.

## Signing in again

When a provider stops accepting MailPossible's sign-in, the account shows **Sign in again**. Use the button on its row, signing in as the same address.
