# 03 Google Workspace: mail, files, calendar, tasks

Goal: the agent reads and drafts mail, files documents, keeps the hours ledger and sets reminders, all through APIs on the company's own domain.

## Setup

1. **Workspace on your own domain** (business email at your company's domain, not a personal Gmail).
2. **A Google Cloud project** with the Gmail, Drive, Calendar, Sheets and Tasks APIs enabled, and an OAuth client of type "desktop app".
3. **Consent once** with the company account; keep the refresh token in the secrets manager or an untracked file readable only by you (`chmod 600`).
4. **One small helper module** (for example `scripts/gapi.py`) that turns the refresh token into an access token and exposes `get`, `post` and `patch`. Every script imports it. Use `users/me` paths so the account's address never has to appear in a command.
5. **Admin tasks** (users, groups, tasks lists, Drive ownership) through GAM, the Workspace admin command-line tool, with domain-wide delegation scoped to what you need.

## Mail

- **Draft by default.** The agent drafts, the owner reads the real draft in Gmail and approves the send. Standing exceptions (for example, a short reply confirming a small fix went live) go into `context/rules.md` once the owner agrees to them.
- **Send HTML with a plain-text part** (multipart/alternative). Plain-text-only sends lose lists and links in some clients.
- **Attach copies, never share links.** Send a deliverable as an exported PDF or spreadsheet file. A Drive share link exposes your folder, the revision history and the files next to it. Clean internal notes out of the title too: it becomes the PDF's title metadata.
- **Write less.** Before drafting client mail, sort each point into must-be-written, better said on the next call, and unnecessary, and write only the first. Client mail says what shipped, what's next and what you need from them.

## Files (Drive is the source of record)

- A fixed top-level folder set, for example: `Business & Planning`, `Legal & Contracts`, `Tax & Finance`, `Clients/<client>`, `Archive`.
- **Search Drive before asking the owner for a document.** The owner has probably already filed it.
- **Index every file you create, upload or move** the same session: its ID and purpose in `knowledge/drive-map.md`, and a pointer in the knowledge file that owns the subject. A file with no pointer is a file the next session will ask about.
- Spreadsheets live in Google Sheets, not as local files.

## Calendar and tasks

- **The calendar holds real meetings and the hours ledger,** nothing else (see `04-hours-and-billing.md`).
- **Reminders, deadlines and follow-ups go to Google Tasks,** not timed calendar holds. Holds block booking and go stale silently. Close the task the same session the work is done.

## API calls we use

| Service | Calls |
|---|---|
| Gmail | `users.messages.list` (with a search query), `users.messages.get`, `users.messages.send` (raw MIME, base64url), `users.drafts.create`, `users.threads.get` |
| Drive | `files.list` (query by name or parent), `files.get`, `files.create` (multipart upload, set `parents`), `files.export` (Docs to text or PDF), `files.update` |
| Calendar | `events.list` (time window, `singleEvents=true`), `events.insert`, `events.patch` |
| Sheets | `spreadsheets.values.get`, `spreadsheets.values.append` (ledgers) |
| Tasks | `tasks.insert`, `tasks.patch` (mark complete) |

Google Meet saves transcripts to Drive on Business Standard and above (not Business Starter). Ingest a meeting from the verbatim transcript, never from a summary, and take action items only from what was actually said.
