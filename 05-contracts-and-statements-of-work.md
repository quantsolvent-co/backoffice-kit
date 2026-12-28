# 05 Contracts and statements of work

Goal: one master agreement per client that lets work start from an email, plus a statement of work only when a fixed price or milestone needs one.

## The shape

- **Master services agreement (MSA), signed once per client.** It covers how work is asked for, how it is billed, who owns what, and what happens when things go wrong. Outline: `templates/master-services-agreement-outline.md`.
- **Scope by email under the MSA, billed by the hour.** The client's emailed request is the commission. Small asks just get built and reported. Give a heads-up, not a gate, on anything large or risky.
- **A statement of work (SOW) only for fixed-price or milestone work.** Deliverables, acceptance, price, payment schedule (for example, part at signing and the rest at acceptance) and what happens after acceptance (support billed hourly on its own invoice). Template: `templates/statement-of-work.md`.
- Never bill the same work twice: work under a fixed-price SOW never also appears on an hourly invoice.

## Scoping a fixed price

Feature work tends to track the estimate. The foundation work around it overruns every time. Decompose the job into deliverables, and always include non-zero lines for:
- data engineering (loading, cleaning, reconciling the client's data)
- environments and deployment
- security hardening
- scoping, project management and handover

Price with a range, and keep a calibration file (`knowledge/sow-calibration.md`): for every closed SOW, estimate versus actual by category. Read it before the next estimate.

## Signing

- **The company signs, never the person.** Before every signature, scan for "I agree", "individually", "personally", user or access agreements, and personal indemnities. Propose a company-capacity version before the owner signs.
- If the work touches health data, the client will need a business associate agreement (BAA) as well; read it as carefully as the MSA.
- Have counsel in your state review the MSA template once. After that, changes are by exception.

## Referrals

When you pass a client or prospect to a partner, share only an anonymized technical brief until the client agrees to the introduction. Then make a double opt-in intro.
