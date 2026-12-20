# Gmail and Google Workspace

> Connecting Gmail through [Maton](Provider-Maton) is recommended: it needs no Google Cloud application. This page is for signing in with your own application instead.

Google lets a program into a mailbox only through an application it knows about. You register your own, once, in the Google Cloud console; MailPossible then signs in as that application. One application serves every address you can sign in as.

## IMAP or the Gmail API

Both need the same application and the same sign-in. Choose under **Providers › Google › New Gmail accounts read mail with** before you add an account.

| | IMAP | Gmail API |
| --- | --- | --- |
| Extra setup | None | Enable the Gmail API in your project |
| Folders | Gmail's labels as IMAP folders, such as `[Gmail]/Spam` | Labels, by their names |
| Choose it when | You want the simplest setup | IMAP is restricted in your organization, or you want Gmail's own labels |

An account keeps the way it was added. To change it, delete the account and add it again; deleting it also deletes its history in MailPossible, not your mail.

## Set up your application

1. Open the [Google Cloud console](https://console.cloud.google.com/) with any Google account and [create a project](https://console.cloud.google.com/projectcreate). There is nothing to pay.
2. Open the [Google Auth Platform](https://console.cloud.google.com/auth/overview). Give the app a name and a support address. For the audience choose **External** for Gmail addresses, or **Internal** if every mailbox is in your own Workspace organization.
3. [Create an OAuth client](https://console.cloud.google.com/auth/clients):
   - **Desktop app** for the MailPossible desktop build. Google returns to MailPossible on this computer.
   - **Web application** for a server. Under **Authorized redirect URIs** add your site's address followed by `/oauth/callback/google`, for example `https://mail.example.com/oauth/callback/google`. Google accepts `https://` addresses, or `http://localhost`.
4. In MailPossible, under **Providers › Google**, enter the **Client ID** and **Client secret**. Fill in **Redirect address** only if a proxy changes the address the browser sees.
5. **External apps:** open [Audience](https://console.cloud.google.com/auth/audience) and press **Publish app**. In testing, only the test users you list can sign in, and each sign-in lasts seven days.

### For the Gmail API only

6. [Enable the Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com) in the same project.
7. Choose **Gmail API** under **Providers › Google**.

## Add your mail

On the **Accounts** page press **Sign in with Google**, once for each address. Google warns that it has not verified the app. It is yours, so choose **Advanced** and continue. Allow full access to the mail: MailPossible needs it to file and delete messages.

## Google Workspace

An administrator may have to allow your application under **Security › Access and data control › API controls** in the [Admin console](https://admin.google.com/), and may have IMAP switched off for the organization.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `redirect_uri_mismatch` | The redirect URI in the console must be exactly your site's address followed by `/oauth/callback/google`. |
| `access_denied`, or the app is blocked | Publish the app, or add the address as a test user. On Workspace, ask the administrator. |
| **Sign in again** every week | The app is still in testing. Publish it, then sign in again. |
| `Gmail API has not been used in project` | Enable the Gmail API (step 6), wait a few minutes and sync. |
| IMAP refuses the sign-in on Workspace | Ask the administrator to allow IMAP, or use the Gmail API. |

Take access back at any time under [your Google Account connections](https://myaccount.google.com/connections).
