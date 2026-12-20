# Maton

**Maton is the recommended way to connect Gmail and Outlook mailboxes.** [Nylas](Provider-Nylas), and signing in with [Google](Provider-Google) or [Microsoft](Provider-Microsoft) directly, remain supported.

[Maton](https://www.maton.ai) is a service that keeps the sign-ins for your Gmail and Outlook mailboxes. You give MailPossible one Maton API key and connect each mailbox through Maton, without registering an application with Google or Microsoft. Maton's free plan connects up to 30 accounts. It has paid plans for more, and your mail passes through its service.

MailPossible reads Gmail and Outlook (Outlook.com and Microsoft 365) mailboxes through Maton. Maton reaches iCloud and Yahoo only through a program on your own computer; add those as [iCloud](Provider-iCloud) and [Yahoo](Provider-Yahoo) accounts instead.

## Set it up

1. Create an account at [maton.ai](https://www.maton.ai/login) and copy your API key.
2. In MailPossible, under **Providers › Maton**, enter the key. Press **Test the key**.
3. Under **Link Maton Mailboxes**, press **Connect Gmail** or **Connect Outlook**. Sign in to the mailbox on the page that opens. You can also connect mailboxes in the Maton console; there, choose **Full** access, because MailPossible moves, labels and marks mail.
4. The mailboxes connected to Maton are listed under **Available to link**. Tick the ones to process and press **Link**. They appear on the **Accounts** page.

The linked mailboxes are listed in the same panel. **Remove** beside one unlinks it: its account is switched off and keeps its history; delete it on the **Accounts** page to remove that too. **Refresh** lists the mailboxes connected since, ready to link. A mailbox connected to Maton more than once is listed once; delete the spare connection in the Maton console. Maton's calendar and contacts connections are not listed: MailPossible reads only mail.

MailPossible asks Google only to read and file Gmail messages, never to send. Google gives Maton no permission to delete a Gmail message for good, so a rule that deletes moves the message to Trash, which Gmail empties after 30 days. Outlook messages are deleted as usual.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The key is refused | Check the key under **Providers › Maton**. |
| No mailboxes are listed | Press **Connect Gmail** or **Connect Outlook**, or connect them in the Maton console. |
| **Sign-ins not finished** lists a mailbox | A sign-in was started and never finished. Press **Finish signing in** beside it, or **Discard** to delete it from Maton. |
| A mailbox shows **Sign-in no longer accepted** | Press **Finish signing in** beside it and sign in again, as the same address. |
| An account reports that Maton answered 400 or 409 | The connection is no longer signed in. Sign it in again in the panel, or delete it in the Maton console, connect it again and link the new one. |
| A mailbox shows **Limited access**, or an account reports that Maton did not send a call because of an access policy | Press **Fix** beside it, which tells Maton to give MailPossible full access. Or, in the Maton console, open **Connections**, choose **Change access** on the connection and pick **Full**. |
| A mailbox shows **Processed through Nylas** (or another type) | It is processed already as another account, and linking it again would process its mail twice. Remove that account (on its provider's tab or the **Accounts** page), then link the mailbox here. |
| Fetching pauses | Maton is limiting requests; MailPossible waits and carries on. |
