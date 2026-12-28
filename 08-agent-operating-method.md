# 08 How the agents run the back office

Goal: the owner gives attention only to decisions, approvals and client work. Agents do the rest, from written rules, on a schedule, and tell the owner only what needs the owner.

## The memory lives in files, not in the agent

- **`AGENTS.md`:** who the company is, the contacts, the accounts, the hard rules, where everything is. Read first, every session, by every agent and model.
- **`context/rules.md`:** standing rules. Each has an id (`R-short-name`), the rule, **why** it exists (usually a mistake that happened), and the date of the owner's words. Rules change in place, keep their id, and note what they replaced. An agent that can say why a rule exists applies it better.
- **`context/decisions/YYYY-MM-DD.md`:** the owner's decisions in their exact words, append-only. A paraphrase is not a decision.
- **`knowledge/`:** facts, one file per subject, with an index. Search it (and Drive) before asking the owner anything.
- **End every session with a wrap:** a dated entry in `knowledge/history.md`, lasting facts moved into their subject files, new rules and decisions recorded, then a commit.

Because everything lives in files, any capable agent or model can pick up the work, and a fresh session costs little.

## Approvals

- The agent prepares; the owner approves sends, payments, filings, signatures and anything hard to reverse.
- **Put the exact text being approved inside the question,** or open the real draft. "Approve the draft above" fails when the owner is reading on a phone.
- **Ask as multiple choice,** with the recommendation first and the context in each option. Lead with the strongest argument against the recommendation.
- Standing approvals the owner gives (for example "send simple closing replies yourself") go into `rules.md` with the owner's words.

## Scheduled work

- **Anything that has to be redone every night or week becomes a scheduled job,** not a chore for an agent session: the weekly close, collecting hours, watching for payments, a morning inbox scan. Use the machine's scheduler (systemd timers or cron).
- **Watches speak once,** when the thing they watch for arrives. No "still nothing" messages.
- **Texts to the owner:** only what needs them today goes out at once; everything else goes in one daily digest. One text per incident, in plain words, no IDs.

## Several agents

- Keep the business agent apart from client delivery. Give each client its own machine or repo and agent if the work is big enough.
- Agents hand each other work through written briefs and report files, never by typing into each other's live sessions. A brief states the goal, what's ruled out, the limits, and where to write the report.
- Each system has one owning agent that writes to it; others ask.

## Every session

- **Start:** get the current date and time in the owner's time zone, check mail and calendar, read recent reports, list what's waiting on the owner (and for how long).
- **During:** one line before each step on what you're about to do, one line after on what you found. Verify before reporting: if the data to check a claim is reachable, check it.
- **Surface dropped balls** unasked: open threads, unsigned drafts, passed deadlines, with how long each has been open and what closes it.

## Gotchas we paid for

- Killing processes by name pattern also matches the agent's own shell; kill by exact process ID.
- `open(f, 'w').write(transform(open(f).read()))` empties the file first. Read into a variable, then write.
- Committing a file by path after partial staging commits the whole working-tree file, including another session's unfinished edits. Check what is staged and commit without a path.
- Dates: compute the weekday in the owner's time zone before writing it anywhere.
