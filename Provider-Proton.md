# Proton Mail

Proton encrypts mail so that other programs can read it only through [Proton Mail Bridge](https://proton.me/mail/bridge), which runs on your computer and offers IMAP there. Bridge needs a paid Proton plan.

> This has not been tested with MailPossible.

## Requirements

- The MailPossible **desktop** build, on the same computer as Bridge. A container cannot normally reach Bridge.
- Bridge's certificate trusted by the computer. Bridge can export it, under its advanced settings; MailPossible refuses certificates the computer does not trust.

## Add the account

Bridge shows the settings and a password of its own for each address. On the **Accounts** page press **Add IMAP account** and copy them. It is usually `127.0.0.1`, port `1143`, with **TLS from the start** off.
