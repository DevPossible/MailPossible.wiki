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

Nearly 90 tools, each described to the agent when it connects. A read-only agent gets only the ones that look; tools that delete or empty something are marked as destructive, so agents that ask before such steps ask you.

| Area | Looks | Changes |
| --- | --- | --- |
| Processing | Status, dashboard counts | Turn processing off or on, stop the cycle under way, check mail now |
| Review | The waiting messages, counts by action and confidence | Accept, archive, spam, delete or file a message, several at once, or every message from its sender; trust or block a sender or domain; send everything back or clear the list |
| History and queues | Search the history, one message's details, the processing and action queues | Process messages again, cancel or retry queue items and actions, empty a queue, delete history rows |
| Rules and senders | Rules, sender lists, what a rule can test, which recent messages a rule would match | Add, change, import, turn on or off and delete rules and sender list entries |
| Categories | Every category with its folder | Add, change and delete categories |
| Mail accounts | Accounts (never a password), their folders, a sign-in test | Turn an account on or off, process an account again from the start, delete one |
| Models | Both models' state, the prompt and the Decisions request, blocked models, local models, a HuggingFace search, a spam check of any text | Test the models, unblock a model, download a model to Ollama |
| Notifications | Channels (without secrets), the recent log | Turn a channel on or off, send a test or a notification to you |
| Logs | Each day's log, filtered | |

An agent cannot see or change saved passwords, tokens or other settings, install llama.cpp or download local models, or change the license.
