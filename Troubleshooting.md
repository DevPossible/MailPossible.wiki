# Troubleshooting

## The browser warns about the certificate

The server made its own certificate, which browsers do not know. Accept it once, or give the server a certificate your computers trust with `MAILPOSSIBLE_TLS_CERT` and `MAILPOSSIBLE_TLS_KEY`.

## I lost the setup code

Run `docker logs mailpossible`; the code is printed on every start until the account exists.

## "The database was written by a newer version of MailPossible"

The data folder was used by a newer version. Install that version again, or restore a backup of the data folder.

## The page asks me to sign in again

Sessions last eight hours, and restarting the server or changing the password ends them. Sign in and the page you were on opens again.

## "The data folder … cannot be written"

The user MailPossible runs as cannot write to its data folder. In a container, the log line gives the `chown` command that hands the volume to that user; run it once and start the container again.

## The browser warns about an expired or changed certificate

The server's own certificate lasts two years and a start in its last 30 days makes a new one. Accept the new one as you did the first.

## No mail is being processed

The **Processing** panel at the top of the dashboard says what is happening, and the **Activity** card below it shows each step. An account that cannot be fetched is listed at the foot of the Activity card with the error until it fetches again, with a **Fix it** link; so is an AI model that is blocked or cannot be reached. **Next check for mail** says when the accounts are next looked at, and **Sync now** looks at once.

A Gmail or Outlook account also needs your own sign-in client under **Providers › Google** or **Providers › Microsoft**. A database imported from the .NET app does not bring it along, since the .NET app kept it in its configuration file, not in its database.

## Getting help

Email support@devpossible.com with what you did, what you expected and what happened. Never send your license key or passwords.
