# <Company name>: instructions for every agent

Read this file first, then `context/rules.md`, then search `knowledge/index.md` before asking the owner anything.

## Company
- Legal name, state of formation, formation date:
- Tax classification (LLC taxed as S corporation from <date>):
- EIN: (in the secrets manager or here; your call, but never in a public repo)
- Operating address:
- Owner and title:
- Business email and phone (the numbers to give out):

## Accounts and tools
| What | Service | How the agent reaches it | Token / secret name |
|---|---|---|---|
| Bank and invoicing | | API (read-only daily; read-write for invoices and payments) | |
| Mail, files, calendar, tasks | | API through `scripts/gapi.py` | |
| Secrets | | machine account | |
| Git hosting | | fine-grained token per repo | |

## Clients
| Client | Contact | Billing email | Terms | Invoice prefix | Where their work lives |
|---|---|---|---|---|---|

## Hard rules (the why is in `context/rules.md`)
- The owner approves sends, payments, filings and signatures.
- Secrets never in git.
- Verify tax figures against the agency's own page every year.
- Ask for a missing personal fact; never guess it.
- The company signs, never the person.
- Record decisions in the owner's words, with the date.

## Where new things go
- A standing rule: `context/rules.md`. The owner's words that set it: `context/decisions/<date>.md`. A fact: `knowledge/`.
