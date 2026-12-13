# Installing

## Container

The [Docker Hub image](https://hub.docker.com/r/devpossible/mailpossible) runs on Linux amd64.
Use `latest` for the newest published image or replace it with a version from the
[tags list](https://hub.docker.com/r/devpossible/mailpossible/tags) to pin a release.

### With Docker Desktop

1. Search for `devpossible/mailpossible` in Docker Desktop and pull it.
2. Select **Run** and open **Optional settings**:
   - **Container name**: `mailpossible`.
   - **Host port**: `8443`.
   - **Volumes**: host path `mailpossible-data`, container path `/app/data`. Name the volume: an
     unnamed one is left behind when you replace the container to update, with your accounts in it.
3. Select **Run**, then open the container's **Logs** tab. It shows a setup code.
4. Open <https://localhost:8443>, accept the certificate (see below) and enter the code.

### From the command line

```sh
docker run -d --name mailpossible --restart unless-stopped \
  -p 127.0.0.1:8443:8443 -v mailpossible-data:/app/data \
  --cap-drop ALL --security-opt no-new-privileges \
  devpossible/mailpossible:latest
docker logs mailpossible
```

Open <https://localhost:8443>. The server makes its own certificate, so the browser asks you to accept it the first time. It lasts two years; a start in its last 30 days makes a new one, which the browser asks you to accept again. To use your own certificate, mount it and set `MAILPOSSIBLE_TLS_CERT` and `MAILPOSSIBLE_TLS_KEY`.

The `-p 127.0.0.1:8443:8443` part serves this computer only. To reach MailPossible from other computers, publish the port on your network address instead, and use a certificate those computers trust.

| Variable | What it sets | Default |
| --- | --- | --- |
| `MAILPOSSIBLE_DATA_PATH` | Where the database, settings and keys are kept | `/app/data` in the image |
| `MAILPOSSIBLE_LISTEN` | The address and port the server listens on | `:8443` in the image |
| `MAILPOSSIBLE_WEB_PORT` | Replaces just the port | |
| `MAILPOSSIBLE_TLS_CERT`, `MAILPOSSIBLE_TLS_KEY` | Your own certificate and key | A certificate the server makes |
| `MAILPOSSIBLE_ADMIN_USERNAME`, `MAILPOSSIBLE_ADMIN_PASSWORD` | The sign-in account, made on the first start instead of asking for the setup code; ignored once it exists. The password needs 12 characters | `admin` for the user name |
| `TZ` | Your time zone, such as `America/Chicago`: the dashboard's days start at midnight there | `UTC` |

These set a setting the first time only, while it is still empty; after that, what you save in Settings is kept:

| Variable | Setting |
| --- | --- |
| `MAILPOSSIBLE_LLM_ENGINE` | General LLM engine: `Ollama`, `OpenAI` or `Local` |
| `MAILPOSSIBLE_LLM_URL` | Ollama's URL and the OpenAI-compatible base URL |
| `MAILPOSSIBLE_LLM_MODEL` | Ollama's and the OpenAI-compatible model |
| `MAILPOSSIBLE_LLM_API_KEY` | The OpenAI-compatible API key and the Hugging Face token |
| `MAILPOSSIBLE_DECISIONS_ENABLED`, `_ENGINE`, `_URL`, `_API_KEY`, `_MODEL` | The Decisions LLM |
| `MAILPOSSIBLE_OAUTH_GOOGLE_CLIENT_ID`, `_CLIENT_SECRET`, `_REDIRECT_URI` | Your Google OAuth app, for Gmail |
| `MAILPOSSIBLE_OAUTH_MICROSOFT_CLIENT_ID`, `_TENANT_ID` | Your Microsoft app, for Outlook |
| `MAILPOSSIBLE_LOG_LEVEL` | `Verbose`, `Debug`, `Information`, `Warning`, `Error` or `Fatal` |

If a variable is wrong, the container stops and its log lists every problem.

To update, pull the new image and replace the container. Your data stays in the volume.

### Coming from the .NET version

Remove the old container first (`docker rm -f mailpossible`; the volume stays), since the new one takes its name. Keep the same volume; the new image runs as the same user as the old one. The old sign-in password is not carried over: keep `MAILPOSSIBLE_ADMIN_PASSWORD` set, if it is at least 12 characters, or use the setup code in the log. On its first start MailPossible finds the old `mailpossible.db` in it and copies in your accounts with their passwords, history, rules, senders, categories, notification channels and settings. The log lists anything it left out. The old file is only read, so the old image still runs on the volume if you go back. The new data is in `mail.db` and `keyring.key`: back up both together.

The old version served plain HTTP on port 5000. This one serves HTTPS on 8443, so point your proxy at `https://…:8443`, or set `MAILPOSSIBLE_WEB_PORT`.

If `MAILPOSSIBLE_OAUTH_GOOGLE_REDIRECT_URI` names the old `http://…:5000/oauth/callback/google`, change it to the address you now open MailPossible at, with the same `/oauth/callback/google` path, both in your compose file and in the Google Cloud console. The variable fills an empty setting only, so if the container has already started with the old one, change it under **Providers › Google** too.

The image checks its own health: `mailpossible healthcheck` asks the server's `/health`. An old compose file's `healthcheck:` that runs `curl` on port 5000 now fails, since the image has no curl; remove it, or run `["CMD", "/usr/local/bin/mailpossible", "healthcheck"]` instead.

Testing a model that is still loading can take a couple of minutes to answer. If your proxy waits less (nginx waits 60 seconds), raise its limit, for example `proxy_read_timeout 300s;`. Model downloads run in the background and are not affected.

If the old database was kept somewhere else, set `MAILPOSSIBLE_DB_PATH` to it. If it has moved since its passwords were saved, the first start stops and says so. Import it once by hand, giving the path it used to have, then start the container as usual:

```sh
docker run --rm -v mailpossible-data:/app/data devpossible/mailpossible:latest   import /app/data/mailpossible.db --original-path /data/mailpossible.db
```

### AI models in a container

- **On the container's CPU**: under **Language Models**, **Install and use** downloads llama.cpp and
  the models recommended for the memory the container has into the data volume, and runs them. They
  start again with the container. A container reaches no graphics card through Docker Desktop, so
  answers take a few seconds each.
- **Ollama on the same computer** is found at `http://host.docker.internal:11434` without settings.
  On Linux, the `compose.yaml` here maps that name; with `docker run`, add
  `--add-host host.docker.internal:host-gateway`.
- **A graphics card**: run a model server beside the container, such as llama.cpp's server with the
  `local-llm` profile in `compose.yaml`, and choose the OpenAI-compatible engine at its address.

## Windows

Install `MailPossible-Windows-x64.msi` from the latest release. It runs on Windows 10 and 11, x64. The app tells you when a newer version is out and installs it for you.

If the .NET version was installed, its accounts and settings are copied in the first time the app starts.

## Debian and Ubuntu

Install `MailPossible-Debian-amd64.deb` on Debian 13, Ubuntu 24.04 or newer:

```sh
sudo apt install ./MailPossible-Debian-amd64.deb
```

## Fedora

```sh
sudo dnf install ./MailPossible-Fedora-x86_64.rpm
```

## Backing up

Copying `mail.db` while MailPossible runs can give a damaged copy. `db export` makes a whole one at any time, readable by its owner only. Keep it with `keyring.key` from the data folder: the saved mail passwords in the copy can only be read with that key.

```sh
docker exec mailpossible mailpossible db export --file - > backup.db
docker cp mailpossible:/app/data/keyring.key .
```

`--file -` writes the copy to the command's output, so it never stays in the container. In PowerShell, use version 7.4 or newer, which keeps the bytes as they are.

On Windows and Linux, run `mailpossible db export --file <path>` and copy `keyring.key` from the data folder.

To restore, stop MailPossible and put the copy in the data folder as `mail.db`, with its `keyring.key` beside it.
