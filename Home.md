# MailPossible

MailPossible sorts your email with a language model you choose. It runs as a web server in a container or as a desktop app for Windows and Linux. This wiki explains how to install it and set it up.

> MailPossible is being rebuilt on a new foundation, and the first release of the new version is not out yet. These pages grow with it.

## What it does

- Watches IMAP, Gmail and Outlook accounts (the last two over IMAP or their own APIs), and Gmail and Outlook mailboxes connected through Maton (recommended) or Nylas.
- Sorts each message: archive, move to a folder, mark as spam, delete or keep, with a category, an urgency and a short summary.
- Uses a model on a server you name, or one it runs on this computer.
- Runs your rules before and after the model, and puts uncertain decisions in a review queue.
- Notifies you by email, webhook, Pushbullet, PagerDuty, OpsGenie, Twilio SMS or MQTT.
- Lets an AI agent work with it over MCP, if you allow it.

Connect only accounts you own or are authorized to manage.

## Start here

1. [Install MailPossible](Installing) as a container or a desktop app.
2. Follow [Getting Started](Getting-Started) for the first run.

## All pages

| Page | What it covers |
| --- | --- |
| [Installing](Installing) | The container, Windows, Debian and Fedora; updating. |
| [Getting Started](Getting-Started) | First run, setup and the dashboard. |
| [Mail Accounts](Mail-Accounts) | Maton (recommended for Gmail and Outlook), IMAP, Gmail, Outlook and Nylas. |
| [Maton](Provider-Maton) (recommended), [Gmail](Provider-Google), [Microsoft](Provider-Microsoft), [Nylas](Provider-Nylas), [Generic IMAP](Provider-IMAP) | Setting up each way of reaching your mail. |
| [AI Models](AI-Models) | Choosing where the model runs; models for this computer. |
| [Rules and Senders](Rules-and-Senders) | Sender lists, rules, export and import. |
| [Review and History](Review-and-History) | Deciding what MailPossible was unsure of; history and the queue. |
| [Notifications](Notifications) | Channels, macros and retries. |
| [Command Line](Command-Line) | Commands for scripts and containers. |
| [AI Agents (MCP)](AI-Agents-MCP) | Letting an AI agent use MailPossible. |
| [Free and Licensed](Free-and-Licensed) | What the free edition does and what a license adds. |
| [Troubleshooting](Troubleshooting) | Common problems and where the logs are. |
