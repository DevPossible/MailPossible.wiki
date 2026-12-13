# Troubleshooting

## The browser warns about the certificate

The server made its own certificate, which browsers do not know. Accept it once, or give the server a certificate your computers trust with `MAILPOSSIBLE_TLS_CERT` and `MAILPOSSIBLE_TLS_KEY`.

## I lost the setup code

Run `docker logs mailpossible`, or open the container's **Logs** tab in Docker Desktop; the code is printed on every start until the account exists.

## The container runs but the page does not open

The container's port is not published to the computer. In Docker Desktop, the container list shows no port beside it. Delete the container and run the image again with **Host port** `8443` under **Optional settings**, or `-p 127.0.0.1:8443:8443` with `docker run`, and the same volume. Open `https://`, not `http://`.

## My accounts were gone after an update

The first container kept its data in an unnamed volume, and the new one got a new, empty one. The old volume is still there unless it was removed: in Docker Desktop's **Volumes** list, or with `docker volume ls`, it is one named with a long string of letters and digits. Copy it into a named volume and run the container with that:

```sh
docker volume create mailpossible-data
docker run --rm -v <old-volume>:/from:ro -v mailpossible-data:/to busybox cp -a /from/. /to/
```

Then delete the new container and run it again with the volume `mailpossible-data` at `/app/data`. From then on, updates keep your data.

## The log says Ollama at host.docker.internal cannot be reached

No AI model is set up yet, so MailPossible tries Ollama on the computer running Docker. Set one up under **Language Models**: **Install and use** runs the models in the container, or start Ollama on the computer. On Linux, the container finds the computer only with `--add-host host.docker.internal:host-gateway` (or `extra_hosts` in compose).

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
