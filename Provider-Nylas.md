# Nylas

Nylas is an inexpensive paid service that connects to mailboxes for you. You keep one Nylas application, connect mailboxes to it, and give MailPossible its API key. It has its own plans, and your mail passes through its service.

## Set it up

1. Create an account and an application in the [Nylas dashboard](https://dashboard-v3.nylas.com). Note its region, United States or Europe.
2. Create an API key.
3. In MailPossible, under **Providers › Nylas**, enter the key and choose the same region. Press **Test the key**.
4. In the Nylas dashboard, connect each mailbox. Each is a *grant*. To connect Gmail or Microsoft mailboxes, Nylas may ask you to set up a connector with your own provider application; its documentation says how.
5. Press **List mailboxes**, tick the ones to process and press **Apply**. They appear on the **Accounts** page.

Unticking a mailbox switches its account off and keeps its history.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The key is refused | Check the key, and that the region is the application's. |
| No mailboxes are listed | Connect them in the Nylas dashboard first. |
| A mailbox shows a status other than valid | Connect it again in the Nylas dashboard. |
| Fetching pauses | Nylas is limiting requests; MailPossible waits and carries on. |
