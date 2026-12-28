# Invoice lines: one per ask

Each line answers: what was asked for, by whom and when, what was done, when, and what it cost.

Line name format:
`<the ask in the client's own words> (asked by <name>, <date>, <email/ticket reference>). <What shipped>; in production since <date>, <commit hash>. Work dates <dates>.`
Quantity: hours (each client-day rounded up to 0.25). Unit price: the hourly rate.

Example:
`Weekly sales dashboard by region (asked by Pat, Mar 3, email "can we see this by region?"). Region filter added to the dashboard; in production since Mar 5, 1a2b3c4. Work dates Mar 4-5.` · 2.25 h × <rate>

Not on an invoice: request IDs, status words ("WIP", "done"), a "keep it running" line, internal tool names. Work you can't trace to an ask is listed for the owner to decide, not billed silently.
