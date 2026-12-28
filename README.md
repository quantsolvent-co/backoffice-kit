# Back-office kit for a one-person consultancy

A folder and a prompt. The folder holds the parts: one Markdown file per piece of a consultancy's back office (the company and its taxes, the bank and invoicing, mail and files, hours and billing, contracts, payroll, secrets, leads, a phone line) plus templates. `PROMPT.md` is the instruction manual. Your AI agent reads it, interviews you, then assembles your back office one step at a time, stopping for your go after each step.

It comes from the back office of a working one-person consultancy, run day to day by agents. It is the method, not a copy of that company: no client names, rates, account numbers or credentials.

## Start

1. Clone or download this repo.
2. Open your coding agent in the folder.
3. Tell it: "Read PROMPT.md and follow it."

It will ask you questions before it builds anything. Anything that sends, pays, files or signs waits for your yes.

## What's inside

| File | What it covers |
|---|---|
| `PROMPT.md` | The instruction manual: read order, hard rules, the interview, the assembly order with a "done when" check for each step |
| `00-services.md` | Every service the kit uses, where to sign up, where its API is documented |
| `01` to `10` | One module per part of the back office |
| `templates/` | Starting files: agent instructions, rules, decision log, statement of work, invoice lines, weekly close checklist and more |
| `examples/sample-week.md` | What a running back office looks like in an ordinary week (made up) |

## Versions

Releases are dated snapshots (for example `v2026.12.28`). A new one comes out only when the method changes. Numbers in the kit (tax rates, fees, deadlines) are examples of the method: your agent checks the current figure at the source before relying on it.

## Support

None. Issues and pull requests are off. If you'd like help setting it up, or would rather have it run for you, the contact is in `NOTICE`.

## License

Copyright and contact: `NOTICE`. Licensed under the Elastic License 2.0 (`LICENSE`): use it, copy it and adapt it to run your own business, commercial use included. You may not offer it to others as a hosted or managed service.
