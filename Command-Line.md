# Command Line

The same program runs commands. On the desktop, run it from a terminal; in a container:

```sh
docker exec mailpossible mailpossible account list
```

| Command | Actions |
|---|---|
| `account` | list, show, add, test, enable, disable, remove, folders |
| `process` | fetch and process mail once |
| `review` | list, show, approve, reject, approve-all, stats |
| `rule` | list, show, enable, disable, remove, test, export, import |
| `sender` | list, add, remove, export, import, stats |
| `db` | status, migrate, vacuum, export, cleanup |
| `diag` | health, llm, spam, config, decisions |
| `init` | show the set-up state; `--set-password`, `--reset-password` |

`mailpossible --help` lists the commands and `--version` shows the version. Every command takes `--json`; `mailpossible <command> -h` lists its options. Passwords are read from the `MAILPOSSIBLE_PASSWORD` environment variable and never printed.

Notes:

- `process` runs its own cycle in the command's process; `--skip-llm` uses rules and sender lists only, and `--skip-actions` (or `--dry-run`) decides without acting.
- `account add` adds IMAP accounts; Gmail, Outlook, Maton and Nylas are added by signing in.
- A web password set with `init` takes effect when the server next starts.
- Commands work while the app runs. It sees changed rules and settings at once, and changed senders within five minutes.
- `db export` writes a copy of the whole database, readable by its owner only. `--file -` writes it to the output instead, for a backup taken through `docker exec`.

Exit codes: 0 success, 1 error, 2 invalid arguments, 3 configuration, 4 database, 5 connection, 6 authentication, 7 not found, 8 validation.
