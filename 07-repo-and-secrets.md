# 07 The business repo and secrets

Goal: the whole back office (rules, decisions, facts, scripts and procedures) is versioned in one private repo, and no secret ever enters it.

## Layout

```
AGENTS.md              the one instructions file every agent reads first (other tools' instruction files just import it)
context/
  rules.md             standing rules, one id each, with the why and the date of the owner's words
  decisions/           YYYY-MM-DD.md, the owner's verbatim decisions, append-only
knowledge/
  index.md             one line per knowledge file
  history.md           dated session entries, newest first
  drive-map.md         every Drive file and folder by ID and purpose
  customers.md         customer IDs, billing emails, terms, invoice prefixes
  ...                  one file per subject (payroll, entity, insurance, each vendor)
scripts/               one small helper per service API, plus the scheduled jobs
procedures/            repeatable procedures written as prompts: weekly close, payroll run, morning inbox check, end-of-session wrap
docs/                  working drafts
.env.local             untracked; secrets as KEY="value", always double-quoted
.env.example           tracked; the same keys with empty values
.githooks/             checks that run on every commit
```

Templates for `AGENTS.md`, `rules.md` and the decision log are in `templates/`.

## Secrets

- **A secrets manager is the home of every credential** (the kit uses Bitwarden Secrets Manager with a machine account, so scripts fetch secrets at run time without a master password). `.env.local` is a local cache: untracked, `chmod 600`.
- **Quote every value** in `.env` files. Dotenv parsers treat `#` as a comment and silently cut an unquoted password.
- **Run a secret scanner on every commit** (a pre-commit hook). If a secret ever lands in history, rotate it; deleting the line doesn't remove it from history.
- **Read-only by default.** Give agents read-only tokens for daily work and separate, narrower write tokens (IP-allowlisted where the service allows it) for money and sends.
- **Machine identities deploy, not your personal login.** Deploys and integrations use scoped service tokens, so a dead login never ends up owning production.
- **One fine-grained token per repo** for git hosting, with only the permissions that repo needs.
- **Never store your own company's secrets in a client's cloud account** or a client's secret store, even when you have access.

## Client walls

- Client code and data live in each client's own systems, or in a separate repo and machine per client. The business repo holds only the business side (contracts, hours, invoices, admin).
- Assume anything in a repo a client can read will be read: no pricing, hours notes or negotiation in it.

## Sharing this kit

When you share your back office with someone, export the generic parts into a fresh folder with no git history. History keeps every client name and amount you ever committed.
