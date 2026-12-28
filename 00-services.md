# 00 Services: what each is for, where to sign up, where its API lives

Links were checked on 2026-12-28. Pages move; if one is dead, search the vendor's site rather than trusting a third party.

## Core

| Service | What it does here | Sign up | API / docs |
|---|---|---|---|
| Mercury | Business bank account, invoicing (accounts receivable), payments | https://app.mercury.com/signup | Docs: https://docs.mercury.com/docs/welcome · Tokens and security: https://docs.mercury.com/docs/api-token-security-policies · Create customer: https://docs.mercury.com/reference/createcustomer · Create invoice: https://docs.mercury.com/reference/createinvoice · List invoices: https://docs.mercury.com/reference/listinvoices · Cancel invoice: https://docs.mercury.com/reference/cancelinvoice · Invoice payments: https://docs.mercury.com/reference/listinvoicepayments |
| Google Workspace | Mail, Drive, Calendar, Sheets, Tasks, Meet on your own domain | https://workspace.google.com/business/signup/welcome | Gmail send: https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/send · Gmail drafts: https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.drafts/create · Drive upload: https://developers.google.com/workspace/drive/api/reference/rest/v3/files/create · Drive export: https://developers.google.com/workspace/drive/api/reference/rest/v3/files/export · Calendar insert: https://developers.google.com/workspace/calendar/api/v3/reference/events/insert · Calendar list: https://developers.google.com/workspace/calendar/api/v3/reference/events/list · Tasks: https://developers.google.com/workspace/tasks/reference/rest |
| GAM | Workspace admin from the command line | https://github.com/GAM-team/GAM | Wiki: https://github.com/GAM-team/GAM/wiki |
| Bitwarden Secrets Manager | Home of every API token and password; machine accounts let scripts fetch secrets without a master password (free tier: 2 users, 3 machine accounts, 3 projects) | https://bitwarden.com/products/secrets-manager/ | CLI (`bws`, reads `BWS_ACCESS_TOKEN`): https://bitwarden.com/help/secrets-manager-cli/ |
| GitHub | Private repo for the back office | https://github.com | Fine-grained tokens: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens |

## Google features worth knowing

- Booking pages (appointment schedules): https://support.google.com/calendar/answer/10729749
- Meet transcripts: https://support.google.com/meet/answer/12849897. Included on Business Standard and Plus, Enterprise, and Workspace Individual. **Not on Business Starter.**

## Optional

| Service | What it does here | Sign up | API / docs |
|---|---|---|---|
| Twilio | Business phone number, forwarding, recording, texts | https://www.twilio.com/try-twilio | Voice: https://www.twilio.com/docs/voice · Text registration (A2P 10DLC; a Sole Proprietor brand type exists): https://www.twilio.com/docs/messaging/compliance/a2p-10dlc |
| Deepgram | Speech-to-text for call recordings | https://console.deepgram.com/signup | https://developers.deepgram.com/docs/introduction |

## Federal (IRS and SSA)

| What | Link |
|---|---|
| EIN, online and free | https://www.irs.gov/businesses/small-businesses-self-employed/get-an-employer-identification-number |
| Form 2553 (S corporation election) | https://www.irs.gov/forms-pubs/about-form-2553 |
| EFTPS (federal tax deposits; enroll from the Enrollment menu) | https://www.eftps.gov/eftps/ |
| Publication 15 (employer's tax guide) | https://www.irs.gov/publications/p15 |
| Publication 15-T (income tax withholding tables) | https://www.irs.gov/publications/p15t |
| Form 941 | https://www.irs.gov/forms-pubs/about-form-941 |
| Form 940 | https://www.irs.gov/forms-pubs/about-form-940 |
| FUTA basics (6.0% on the first $7,000, up to 5.4% state credit) | https://www.irs.gov/taxtopics/tc759 |
| SSA Business Services Online (filing W-2s) | https://www.ssa.gov/bso/bsowelcome.htm |

Timing notes as of 2026-12-28:
- The IRS online EIN tool is down from Dec 29, 2026, 2 p.m. Eastern until Jan 4, 2027, 6 a.m. Eastern.
- SSA Business Services Online changed its sign-up on 2026-11-07; SSA says to allow at least two weeks to register. W-2s are due Jan 31.
- Publications 15 and 15-T on the IRS site are already the 2027 editions (the 2027 Social Security wage base is $192,300).

## Example: one state and city (Ohio, Dayton)

An example of the list your agent builds for your own state and city. Ohio and Dayton happen to be the example; the same rows apply anywhere.

Checked 2026-12-28; the Ohio state sites block automated reads, so confirm each page in a browser.

| What | Where | Notes |
|---|---|---|
| Form an LLC | Ohio Secretary of State, filing forms and fees: https://www.ohiosos.gov/businesses/filing-forms--fee-schedule/ | Form 610, Articles of Organization (Domestic LLC), $99. |
| State online filings | Ohio Business Gateway: https://gateway.ohio.gov/ | Signs in with OH\|ID. |
| Employer income tax withholding | Ohio Department of Taxation: https://tax.ohio.gov/help-center/faqs/employer-withholding-new-employers/ | Register through the Gateway (or Form IT 1) within 15 days of starting withholding; free. |
| Unemployment insurance (employer) | The SOURCE, Ohio Department of Job and Family Services: https://thesource.jfs.ohio.gov/ | Choose Employers under "Register for an Account". (The older ERIC system was replaced in 2021.) |
| Workers' compensation | Ohio Bureau of Workers' Compensation, Form U-3: https://www.bwc.ohio.gov/employer/forms/coverage/ | Ohio is a state-fund-only state: coverage must come from the Bureau. Coverage for a single-member LLC owner is elective. Employer's liability ("stop-gap") is a separate private policy. |
| City income tax | City of Dayton: https://www.daytonohio.gov/262/Tax-Information-Forms · filing portal: https://tax.daytonohio.gov/ | 2.5%, withheld by the employer for an employee who lives and works in Dayton. Dayton runs its own tax (not through RITA). Annual DW-3 reconciliation due Feb 28. |
| FUTA credit reduction | US Department of Labor: https://oui.doleta.gov/unemploy/futa_credit.asp | Ohio was not a credit-reduction state for 2025 or 2026. |
