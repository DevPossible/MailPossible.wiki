# Rules and Senders

## Sender lists

The **Senders** page holds addresses, domains, wildcards and patterns on three lists: **Trusted**, **Blocked** and neutral. A match can decide the action, folder, category or urgency outright. Review can add entries for you (**Trust sender**, **Block sender**, **Block domain**). The page can be narrowed by list, by who added an entry (by hand, learned from review, or imported) and by whether it is on; the search also reads the notes.

## Rules

A rule matches when all its conditions hold, and runs its actions. Rules run in priority order, lowest first, in one of three phases:

| Phase | Runs | Can change the decision | Can test |
|---|---|---|---|
| **Before analysis** | before the spam check and the model | yes | the message |
| **After analysis** | after the model | yes | the message, the spam check and the model's answer |
| **After the decision** | once the decision is made | no; adds notifications, flags and read state | everything, including the final decision |

Conditions can test the subject, the sender, its name or domain, the body, the folder, any header, and **to**: every address the mail was sent or copied to. A rule on **to** can file mail sent to an alias of the mailbox, such as `support@`, on its own.

A before-analysis rule can **skip the model** for the mail it matches, when its action is certain, and can skip the later rules.

Actions include delete, trash, archive, move, spam, mark read or unread, star, notify, send to review, and adjusting the confidence. Actions that cannot go together, such as delete and move, are refused.

## Export and import

**Export** on the Rules and Senders pages saves the list as a JSON file. The desktop app asks where to save it; in a browser it downloads. **Import** adds the entries in a file exported by MailPossible, including the earlier .NET version. An import stops at the first entry it refuses and says how many it added before it.
