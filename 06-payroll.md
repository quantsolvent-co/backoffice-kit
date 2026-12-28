# 06 Payroll (owner-employee of an S corporation)

Goal: the owner is paid a salary through payroll on a fixed schedule, every tax is withheld and deposited on time, and every dollar is traceable in one ledger. You can use a payroll provider instead; the kit describes running it in-house with the agent, which is cheap and keeps the record in your hands.

**Every rate, wage base and threshold changes yearly and differs by state and city.** The agent looks each one up in the agency's own publication at the first run of every year and writes the source next to the number in the ledger.

## Once, before the first run

1. Employer registrations from `01-entity-and-taxes.md` are done: EFTPS enrolled, state withholding and unemployment accounts open, city tax account if any, workers' compensation decided.
2. The owner fills in Form W-4 (federal) and the state's withholding form. File both in Drive.
3. A **payroll ledger** Google Sheet, locked to the owner, with tabs:
   - **Runs:** one row per pay date. Columns: pay period, gross, federal income tax withheld, employee Social Security, employee Medicare, state income tax, city tax, other deductions (for example retirement deferral), net pay, net paid date, bank transaction ID, employer Social Security, employer Medicare, employer federal unemployment (FUTA), employer state unemployment, 941 deposit amount, 941 due date, 941 paid date, EFTPS confirmation number, state deposit and confirmation, audit note.
   - **Year to date:** formula rollup of Runs.
   - **W-2 projection:** what each W-2 box will show at year end, recomputed after every run.
4. Payees set up in the bank for net pay (the owner's personal account) and, if needed, for the state agencies.

## Each pay run

1. Confirm the business account's available balance covers net pay plus all deposits for the run.
2. Compute: gross, then federal income tax withholding from IRS Publication 15-T and the W-4, Social Security and Medicare (employee and employer shares, from Publication 15), state and city withholding from their tables, employer unemployment taxes on wages up to their wage bases. Write every figure and its source into a new Runs row.
3. **Owner approves the numbers and the payment method.** Use a wire for net pay when timing matters; ACH can take days and is hard to cancel.
4. Send net pay; record the transaction ID.
5. **Same sitting:** make the federal deposit through EFTPS (Form 941, "Federal Tax Deposit", the quarter containing the pay date) and any state deposit that is due. Record each confirmation number.
6. Update year to date and the W-2 projection.

## Quarterly and yearly

- Form 941 each quarter; state withholding and unemployment returns on the state's schedule; city return if any.
- Form 940 (FUTA) by January 31. Check whether your state is a FUTA credit-reduction state for the year.
- W-2 and W-3 to the Social Security Administration and the W-2 to the employee by January 31.
- At the first run of each new year: recompute everything (wage bases reset, rates change, withholding tables change).

## Owner's personal taxes

Payroll withholding can cover the owner's personal tax on S-corp profit too (withholding counts as paid evenly through the year). That calculation depends on personal facts, so it belongs to the owner and the accountant, not to the business repo.
