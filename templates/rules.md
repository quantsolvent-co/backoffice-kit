# Standing rules

Format: `- **R-<slug>** · <title>. <rule> *Why:* <why, usually the mistake that caused it> *<Owner>, <date of their words>.* → <pointer to detail>`

Update in place; ids never change or get reused. A dead rule is marked `Retired YYYY-MM-DD:` with the reason.

## Working with the owner
- **R-approval-in-question** · Put what the owner approves inside the question. Quote the full text, or open the real draft. *Why:* approvals that pointed at text elsewhere couldn't be seen on a phone. *<Owner>, <date>.*

## Money
- **R-weekly-close** · Invoice every customer weekly; stop new work when an invoice passes its terms unpaid. *Why:* <your words>. *<Owner>, <date>.*

## Secrets and accounts
- **R-no-secrets-in-git** · Secrets live in the secrets manager and an untracked `.env.local`, values double-quoted. *Why:* <...>. *<Owner>, <date>.*
