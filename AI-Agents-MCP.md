# AI Agents (MCP)

MailPossible can let an AI agent use it over the Model Context Protocol. Access is off until you set it up, and can be read-only. Saved passwords and tokens are never given to an agent.

## Desktop

Settings shows the configuration to add to your agent. The agent starts MailPossible itself, so nothing listens on the network. Turn on **Read only** to let it look without changing anything.

## Server

1. In Settings, make a token. Choose read-only if the agent should only look.
2. Point the agent at `https://<server>:8443/mcp`, with the token as a bearer token.
3. The agent has to trust the server's certificate. To use your own, set `MAILPOSSIBLE_TLS_CERT` and `MAILPOSSIBLE_TLS_KEY`.

Making a new token replaces the old one. Turning access off removes the token.

## What an agent can do

| Tool | Does |
| --- | --- |
| `get_processing_status` | Reads whether processing is on and what it is doing. |
| `set_processing_enabled` | Turns processing off or on. Not offered to a read-only agent. |

More tools arrive with the features they belong to.
