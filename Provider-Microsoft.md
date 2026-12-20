# Outlook.com and Microsoft 365

> Connecting Outlook through [Maton](Provider-Maton) is recommended: it needs no app registration. This page is for signing in with your own registration instead.

Microsoft opens mailboxes to registered applications. You register your own in a Microsoft directory, once; MailPossible signs in as it. It can reach any mailbox whose owner signs in and consents.

## IMAP or Microsoft Graph

Choose under **Providers › Microsoft › New Outlook accounts read mail with** before you add an account.

| | IMAP | Microsoft Graph |
| --- | --- | --- |
| Permission | `IMAP.AccessAsUser.All` | `Mail.ReadWrite` |
| Mailbox setting | IMAP must be allowed | None |
| Choose it when | IMAP is allowed | Your organization has IMAP switched off |

An account keeps the way it was added. To change it, delete the account and add it again; deleting it also deletes its history in MailPossible, not your mail.

## Get a directory

A work or school account that is allowed to register applications already has one. With only a personal account, [create a free Azure account](https://azure.microsoft.com/free), which comes with a directory.

## Register the application

### Let MailPossible do it

With a work or school account, press **Create the app registration for me** under **Providers › Microsoft**. Sign in with the code shown. The registration is made with the permissions for both ways, and its ID is saved.

### By hand

1. Open [App registrations](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade) and choose **New registration**.
2. Name it, and choose **Accounts in any organizational directory and personal Microsoft accounts**.
3. Under **Authentication**, turn on **Allow public client flows**.
4. Under **API permissions › Add a permission › Microsoft Graph › Delegated permissions**, add `offline_access`, `User.Read`, and `IMAP.AccessAsUser.All`, `Mail.ReadWrite` or both.
5. Copy the **Application (client) ID** into **Providers › Microsoft**. There is no secret.

Leave **Tenant** empty to sign in personal and work accounts alike, or enter your tenant ID to accept only your organization's.

## Prepare the mailbox (IMAP only)

- **Outlook.com:** in Outlook on the web, open the mail settings, find **Forwarding and IMAP** and allow IMAP.
- **Microsoft 365:** an administrator can switch IMAP on per mailbox in the Exchange admin center.

## Add your mail

On the **Accounts** page press **Sign in with Microsoft**, open the address shown, enter the code and accept the permissions. Repeat for each address.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `AADSTS7000218` (a client secret is required) | Turn on **Allow public client flows**. |
| **Need admin approval** | An administrator of the organization must grant consent to the app. |
| `AADSTS50020`, or the account does not exist in the tenant | Check the app accepts that kind of account, and clear **Tenant**. |
| The sign-in works but IMAP refuses it | Allow IMAP for the mailbox, or use Microsoft Graph. |
| Microsoft Graph answers **403** | Add `Mail.ReadWrite` and sign in again. |

Take access back under [app access](https://account.live.com/consent/Manage) (personal) or [My Apps](https://myapps.microsoft.com) (work or school).
