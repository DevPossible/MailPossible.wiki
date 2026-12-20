# Getting Started

## First run of the server

On its first start the server writes a setup code to its log. In Docker Desktop, open the container's **Logs** tab; from the command line:

```sh
docker logs mailpossible
```

Open the web page, enter the setup code, and choose a user name and a password of at least 12 characters. That account is the only one; sessions last eight hours, and restarting the server ends them. When one ends, the page asks you to sign in and then returns to where you were. Change the password under **Settings › App › Password**; that signs out every other browser. If it is lost, `mailpossible init --reset-password` on the server makes a new one.

To skip the setup code, start the server the first time with `MAILPOSSIBLE_ADMIN_PASSWORD` set (and `MAILPOSSIBLE_ADMIN_USERNAME`, or the user is `admin`); it makes the account from them.

The desktop app has no sign-in: it opens straight to MailPossible.

## Setup

A first start with no mail accounts opens **Setup**, which walks through three steps. Each saves as you go, so you can leave and come back:

1. **Model**: where the language model runs. See [AI Models](AI-Models).
2. **Mail account**: connect the mailbox to sort. For Gmail and Outlook, connecting through [Maton](Provider-Maton) is recommended; the step links to Maton's and Nylas's sites to create an account. See [Mail Accounts](Mail-Accounts).
3. **Safety**: how careful MailPossible should be.
   - **Start in dry run** decides and records what would happen, but acts on nothing. History shows each decision, so you can see how it does first.
   - **Ask before deleting** sends anything the model would delete to review instead.
   - **Act on its own from** is how sure the model must be to act without asking.

**Skip setup** goes straight to the dashboard; the dashboard's **Run setup** link brings it back.

A database imported from the earlier MailPossible already has accounts, so it opens on the dashboard.

## The dashboard

The **Processing** switch at the top of the window turns processing off and on from any page, and beside it is what MailPossible is working on now, updating as it goes; click that text to open the dashboard. Turned off, the message under way finishes and the rest stay queued for when it is back on. It stays as you left it after a restart. The **Processing** card on the dashboard shows more detail. While a cycle runs, **Cancel** stops it; the messages it had not finished go back to wait for the next one.

Below it, the dashboard counts the mail processed today, the mail waiting to be decided and the mail waiting for review; each count opens its page. Beside them are the state of the AI model and of the optional Decisions model. A chart shows the mail processed on each of the last seven days, and **Recent** lists the last five messages.

The number beside **Review** in the navigation is how many messages are waiting for you. See [Review and History](Review-and-History).

## Keeping the desktop app running

The desktop app processes mail only while it runs. Under **Settings › General › Window**:

- **Start MailPossible when I sign in** starts it in the notification area, or minimized on a desktop without one. On Windows it is the same setting as MailPossible's entry in Task Manager's **Startup apps**: turning it off there shows here as off, and turning it on here turns it back on there. Uninstalling MailPossible removes it.
- **Keep running in the notification area when the window is closed** hides the window instead of quitting. Open it again from the icon, or by starting MailPossible again; quit from the icon's menu.
- **Minimize to the notification area** hides a minimized window there too.

The notification-area options need a desktop that shows such icons. On GNOME, install the AppIndicator extension.
