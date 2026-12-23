# Review and History

## Review

A message waits for review when the model is not sure enough to act alone, when it would delete and **Ask before deleting** is on, or when a rule sends it there. Each shows what MailPossible suggests and why.

Waiting mail is grouped by domain, then by address. Each row has two sets of icons; point at one to see what it does.

- **This message** decides that message once: accept the suggestion, file it under a category, archive it, leave it in place, move it to spam, or delete it.
- **This sender / domain** makes a rule: always file the sender's mail under a category, trust or block the sender, or always file or block the whole domain. It covers everything waiting from them now and all their new mail.

A rule for an address outranks one for its domain. To send a shop's mail to Promotions but its invoices to Finance, file `invoice@shop.com` always under Finance and the domain `shop.com` always under Promotions. A domain rule also outranks what MailPossible learned by itself about an address there.

### Many messages at once

- The heading of a domain or sender with several messages has the same icons, for all of them.
- Tick messages, or a heading to take its whole group, and use the icons in the bar at the top. **Shift**+click ticks a range. The senders and domains icons there make one rule for each sender or domain you ticked.
- Type in the filter to narrow the list, then tick the box at the top left to take everything it shows. Only messages the filter shows are acted on.
- Click a suggested action or category to take it for that message. **Shift**+click makes it the rule for the sender: it is done now to everything waiting from them, and to their new mail from then on. A suggested spam blocks the sender.

Deleting, and blocking a domain or several senders, asks first. The two icons at the top right send everything waiting back to be decided again, and clear the list without acting on the mail.

## History

**History** lists every message MailPossible decided, with the decision, the model's reasoning and summary, the spam check, and the rules that matched; a reviewed message also shows who decided it and when. In a dry run the decisions are recorded but nothing is done.

### The spam check

Every message gets a quick spam check before the models see it. Besides the wording, links and sender, it reads what your mail provider found when the message arrived: a failed **DMARC** or **SPF** check means the message was not sent by the domain it claims to come from, and a provider that rates a message spam is believed. It also catches a common trick: a From line with no address, or one naming two senders, to show you one sender while the message comes from another. Such a message is shown as **no address in the From line**, with the address it was really sent from, and that address is the one sender lists and **Block sender** use.

A message's details list what the check found under its score. Both models are told the same, so they weigh it in their answers; a high enough score marks the message spam whatever they say. Mail from a sender you trust is never marked as spam; if it looks like phishing, it waits for review.

Opening a message shows its **Outcome** first: what was done, after rules and sender lists had their say. Below it is what the models answered, laid out by how many answers there were:

- **One answer** (one model on, or the second skipped or unable to answer) is shown alone, with a note saying why the other did not answer.
- **Two answers, one used** are shown side by side, the used one marked. Fields both models agreed on take a single row marked **both**, so the disagreements stand out. A line says why that answer was used: it was asked first and the other was only recorded, or it was more confident.
- **Two answers and their merge** add a third column, the merged answer that was used. Each of its values says where it came from: both agreed, the language model, the decisions model, or averaged.

The decisions model's probabilities appear beside its choices. Messages recorded before both answers were kept show the older, shorter view.

Search by sender, name or subject, and narrow by account, outcome and dates. **Export** saves what the search finds as a JSON file (up to 10,000 messages). Turn off **Live** to stop new mail from refreshing the list while you read it.

## Queue

The **Queue** page shows mail waiting to be decided and the actions waiting to be carried out on the mail server, such as moves and deletes. When the mail service is down or the connection drops, an action is tried again after 1, 5 and 15 minutes, then 1 and 3 hours, whether you chose it or MailPossible did; meanwhile History shows it as **Trying again** or **Queued**. Only an automatic action that still fails, or that the mail service refuses outright, goes to review. One you chose is marked failed on the Queue page, where you can retry or cancel it. With **Tries before a message goes to review** at 0, nothing is tried again. With more than one account, the list can be narrowed to one.

## Keeping history

History is kept until you turn on **Remove old history and queue items** on the **Engine Settings** page, under Processing, which then removes processed history and finished queue items past their retention days, once an hour.
