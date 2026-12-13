# Notifications

The **Notifications** page sets up where MailPossible tells you things. A rule's **Notify** action sends through one channel or all of them.

| Channel | What it needs |
|---|---|
| In app | nothing; shown in the corner of MailPossible |
| Email | an SMTP server |
| Webhook | an address, with optional bearer, basic or API-key authentication |
| Pushbullet | an access token |
| PagerDuty | an Events API v2 routing key |
| Opsgenie | an API key |
| Twilio SMS | an account, token and numbers |
| MQTT | a broker and topic |

**Test** sends a test through a channel. Secrets are never shown again once saved; leave the field blank to keep the saved value, or use **Remove the saved value**.

A notification that fails is tried again after 1, 5 and 15 minutes.

## Macros

A rule's notification subject and body can use macros such as `$subject`, `$sender`, `$sender_email`, `$received`, `$preview`, `$action`, `$category`, `$urgency`, `$confidence`, `$llm_summary`, `$spam_score` and `$rule_name`, replaced with the message's values.
