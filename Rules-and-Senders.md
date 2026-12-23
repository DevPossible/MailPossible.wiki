# Rules and Senders

## Sender lists

The **Senders** page holds addresses, domains, wildcards and patterns on three lists: **Trusted**, **Blocked** and neutral. A match can decide the action, folder, category or urgency outright. When it says where the mail goes, that is always followed and the model is not asked. Review can add entries for you: trust or block a sender, block a domain, or always file a sender's or domain's mail under a category. An entry for an address is tried before one for its domain, unless MailPossible only learned it by itself. An entry with the category Inbox leaves the mail where it is. The page can be narrowed by list, by who added an entry (by hand, learned from review, or imported) and by whether it is on; the search also reads the notes.

Mail from a **Trusted** sender is never marked as spam, by the model or by the spam check. The model may still file or archive it, unless the entry says where it goes. A message that looks like phishing waits for review instead, since someone may be posing as the sender. One of your own rules can still mark it as spam.

A sender MailPossible blocked by itself goes to spam like one you blocked. Its other learned entries only guide the model, which can still decide otherwise when it is very sure. Give the entry a category to make it your own rule.

## Rules

A rule matches when all its conditions hold, and runs its actions. Rules run in priority order, lowest first, in one of three phases:

| Phase | Runs | Can change the decision | Can test |
|---|---|---|---|
| **Before analysis** | before the spam check and the model | yes | the message |
| **After analysis** | after the model | yes | the message, the spam check and the model's answer |
| **After the decision** | once the decision is made | no; adds notifications, flags and read state | everything, including the final decision |

Conditions can test the subject, the sender, its name or domain, the body, the folder, any header, and **to**: every address the mail was sent or copied to. A rule on **to** can file mail sent to an alias of the mailbox, such as `support@`, on its own.

When a before-analysis rule says where the mail goes (delete, trash, archive, spam, or move to a folder), the model is not asked. A rule that only stars, notifies or sends to review leaves the decision to the model, unless it is set to skip the model as well. A rule can also skip the later rules.

Without the model, mail your rules file is not checked for urgency, a needed reply, or being an old promotion.

Actions include delete, trash, archive, move, spam, mark read or unread, star, notify, send to review, and adjusting the confidence. Actions that cannot go together, such as delete and move, are refused.

## Export and import

**Export** on the Rules and Senders pages saves the list as a JSON file. The desktop app asks where to save it; in a browser it downloads. **Import** adds the entries in a file exported by MailPossible, including the earlier .NET version. An import stops at the first entry it refuses and says how many it added before it.
