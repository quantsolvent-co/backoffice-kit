# 04 Hours and billing

Goal: every billable minute is on record with evidence, and the invoice is built from the record, not from memory.

## The ledger is the calendar

- **Log every session** to the company calendar as a neutral time record. Decide billable or not at invoice time, not when logging.
- **Many small events, not one big block.** One event per topic-contiguous stretch; a topic switch or a gap over about 10 minutes starts a new one; calls are their own events.
- **Title:** `<client prefix> · <hours as h.hh> · <three-word topic>`. Exact hours, no rounding in the ledger. Prefix doubtful items with `REVIEW(admin?)`.
- **Description:** the time ranges in the owner's time zone, plus one line per commit (`HH:MM <short hash> <subject>`) or the artifact that proves the work (sent email, delivered file, meeting transcript).
- One block per client per day per repo. Never blend two clients' work in one event.

## What bills (the method we use)

When you sell your time and attention by the hour, machine time on work the client asked for counts at the same rate as your own time.

| Bills | Doesn't bill |
|---|---|
| Work a client asked for, including agent time after you walk away | Admin: invoicing, contracts, your own bookkeeping |
| A scheduled job that found work and shipped it (a commit, a deploy, a sent email, a delivered file) | A scheduled check that only looked and found nothing |
| Waiting on the client's own data loads, your build and test gates, and production deploys with proof | Waiting on your own queue, your own scheduling windows, outside parties, or idle time |
| Fixes forced by a vendor or by the client's systems | Rework, and fixes of your own bugs |
| Meetings the client called, at face value, with an artifact proving attendance | Calls you set up for your own business development |

Rules of thumb:
- **A commit or a shipped artifact is the evidence.** No evidence, mark it `REVIEW(admin?)` and ask.
- **Cap each customer's billable time per day** (we use 8 hours, more only on a genuinely long day). Concurrent agents on the same customer count once.
- **Round on the invoice, not in the ledger:** each client-day rounds up to the next quarter hour.
- **Hours never appear in client-facing estimates.** Describe size in words; counting hours is your job, not the client's.

## The weekly close

A scheduled job runs once a week (we use Saturday just after midnight):

1. Pull the week's calendar events per customer.
2. Classify each by the table above; anything doubtful goes on a list for the owner.
3. Apply the daily cap and the quarter-hour rounding.
4. Group lines by ask (see `templates/invoice-lines.md`).
5. Create each customer's invoice as a draft and write a cover email as a draft.
6. Tell the owner: what's ready, what's doubtful, what's unpaid from last week.

Keep it in "hold mode" (drafts only) until the owner trusts it; then let it send. See `templates/weekly-close-checklist.md`.
