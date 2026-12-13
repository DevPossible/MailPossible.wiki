# Installing

## Container

The [Docker Hub image](https://hub.docker.com/r/devpossible/mailpossible) runs on Linux amd64.
Use `latest` for the newest published image or replace it with a version from the
[tags list](https://hub.docker.com/r/devpossible/mailpossible/tags) to pin a release.

### With Docker Desktop

Docker Desktop's **Run** button does not fill in the port or the volume for you: an image cannot set
them, so fill them in yourself.

1. Search for `devpossible/mailpossible` in Docker Desktop and pull it.
2. Select **Run** and open **Optional settings**:
   - **Container name**: `mailpossible`.
   - **Host port**: `8443`. Left empty, the container runs but no browser can reach it.
   - **Volumes**: host path `mailpossible-data`, container path `/app/data`. Name the volume: left
     empty, Docker makes an unnamed one, and replacing the container to update starts you again
     from nothing (see [Troubleshooting](Troubleshooting) if that happened).
3. Select **Run**, then open the container's **Logs** tab. It shows a setup code.
4. Open <https://localhost:8443>, accept the certificate (see below) and enter the code.

### From the command line

```sh
docker run -d --name mailpossible --restart unless-stopped \
  -p 127.0.0.1:8443:8443 -v mailpossible-data:/app/data \
  --add-host host.docker.internal:host-gateway \
  --cap-drop ALL --security-opt no-new-privileges \
  devpossible/mailpossible:latest
docker logs mailpossible
```

### With Docker Compose

Save this as `compose.yaml` and run `docker compose up -d`, then `docker compose logs mailpossible`
for the setup code:

```yaml
services:
  mailpossible:
    image: devpossible/mailpossible:latest
    container_name: mailpossible
    restart: unless-stopped
    ports:
      - "127.0.0.1:8443:8443"
    environment:
      - TZ=America/Chicago
    extra_hosts:
      - "host.docker.internal:host-gateway"
    volumes:
      - mailpossible-data:/app/data
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
volumes:
  mailpossible-data:
    name: mailpossible-data
```

### The certificate, the port and settings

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

### Updating

Your data is in the volume, so an update replaces only the container:

- **Docker Desktop**: pull the new image, stop and delete the `mailpossible` container, and run the
  new image with the same settings, including the volume `mailpossible-data`.
- **Command line**: `docker pull devpossible/mailpossible:latest`, `docker rm -f mailpossible`, then
  the same `docker run` as before.
- **Compose**: `docker compose pull` and `docker compose up -d`.

Models installed with **Install and use** are in the volume too, so they are not downloaded again.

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

- **On the container's CPU**: **Install and use**, on the **Language Models** or **Decisions Model**
  page, downloads llama.cpp, the C libraries it needs (about 6 MB, from Debian) and both recommended
  models into the data volume, and runs them. They start again with the container. Docker Desktop
  passes no graphics card to a container, so the AI model takes about 15 seconds a message; the
  Decisions model, which takes most of a minute on a CPU, is asked only when the AI model is unsure.
  The two models need about 8 GB of disk and 9 GB of memory, on top of 2 GB kept for the system;
  with less, the AI model is set up alone, in about 2.5 GB.
- **Ollama on the same computer** is found at `http://host.docker.internal:11434` without settings.
  Docker Desktop knows that name; on Linux, add `--add-host host.docker.internal:host-gateway` to
  `docker run`, or `extra_hosts` in compose (both examples above have it). Until a model is set up,
  the log warns once at start that Ollama cannot be reached; that is expected.
- **A graphics card**: run a model server beside the container, such as llama.cpp's server image
  with GPU support, and choose the OpenAI-compatible engine at its address.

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

## Linux updates and signatures

The app tells you when a newer version is out and installs it for you with apt or dnf, asking for your password. It installs only a package signed with DevPossible's release key, checked against the `.sig` file published beside each package.

The packages also carry a GPG signature, made with the key in `MailPossible-signing-key.asc` on the release page. To check the Fedora package before installing it:

```sh
sudo rpm --import MailPossible-signing-key.asc
rpm -K MailPossible-Fedora-x86_64.rpm
```

Any download can be checked against `SHA256SUMS` from the same release: `sha256sum -c --ignore-missing SHA256SUMS`.

## Backing up

Copying `mail.db` while MailPossible runs can give a damaged copy. `db export` makes a whole one at any time, readable by its owner only. Keep it with `keyring.key` from the data folder: the saved mail passwords in the copy can only be read with that key.

```sh
docker exec mailpossible mailpossible db export --file - > backup.db
docker cp mailpossible:/app/data/keyring.key .
```

`--file -` writes the copy to the command's output, so it never stays in the container. In PowerShell, use version 7.4 or newer, which keeps the bytes as they are.

On Windows and Linux, run `mailpossible db export --file <path>` and copy `keyring.key` from the data folder.

To restore, stop MailPossible and put the copy in the data folder as `mail.db`, with its `keyring.key` beside it.
