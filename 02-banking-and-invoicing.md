# 02 Banking and invoicing (Mercury)

Goal: one business account that the agent can read every day, invoice from, and (with approval) pay from, all by API.

## Tokens

- **Read-only token** for daily reads: balances, transactions, statements. Safe to use from anywhere.
- **Read-write token** for invoices and payments only. Mercury requires an IP allowlist on it: use your fixed home or office address. Store both in the secrets manager.
- Tokens are made under Settings, then Tokens, by an admin. A token unused for 45 days is deleted, and one with more permission than it uses is downgraded, so a token that only runs at year end needs a periodic call.
- **Gotcha we hit:** the allowlist matched our IPv4 address but not IPv6, and some clients dial IPv6 first. Force IPv4 for every read-write call (`curl -4`, or bind the socket to IPv4) and run a one-line preflight that prints the public IPv4 address before any write call.

## Onboarding a new customer (the flow you just went through)

1. **Ask only for what the invoice needs,** in a short email from the company mailbox: the name to bill (a person or a company), the email the invoice should go to, and optionally a mailing address. Never ask a customer for a Social Security number or tax ID to invoice them. See `templates/customer-details-email.md`.
2. **Create the customer** in Mercury from the reply (API: create customer). Record the customer ID, billing email, terms and invoice-number prefix in `knowledge/customers.md`.
3. **Create the invoice as a draft** (`sendEmailOption: DontSend`) so the owner can look at it first.
4. **Send.** Either Mercury emails it (create with `SendNow`; there is no separate send call, so to re-send you cancel and recreate), or the owner sends a short cover email with the bare pay link on its own line. Some corporate mail filters rewrite links, so a bare copyable URL survives better than a hyperlink.
5. **Watch for payment** with a quiet background check that speaks once, when the money arrives.

## Invoice conventions

- **Number:** a short prefix per customer plus year and sequence, for example `AB-2027-01`.
- **Terms:** due a fixed number of days after receipt, stated in the master services agreement.
- **Close every seven days.** A weekly invoice per customer keeps cash flowing and keeps the feedback loop to one week. If an invoice is unpaid when its terms run out, stop new work for that customer until it's paid.
- **One line per ask,** not per day: the title in the client's own words, who asked and when (cite the email or ticket), the work dates, then hours times rate. Say what is in production and since when. See `templates/invoice-lines.md`.
- **Separate customers never share an invoice,** even when one person is the contact for both.

## Getting paid and matching

- Mercury marks an invoice paid on its own when an incoming ACH payment equals **exactly one** open invoice. A customer who pays several invoices in one transfer leaves them all showing unpaid; mark them paid in the dashboard (we found no API to mark paid) and record the match.
- Match a payment to invoices only when the amounts agree to the cent with exactly one combination. Anything else goes to the owner.
- Card payments on Mercury invoices need a connected Stripe account; ACH works without one.

## API calls we use

Base URL `https://api.mercury.com/api/v1`, header `Authorization: Bearer <token>`, JSON bodies. Confirm each path against the API reference linked in `00-services.md` before relying on it.

| Call | Method and path | Notes |
|---|---|---|
| List accounts | `GET /accounts` | Read-only token is enough. |
| Transactions | `GET /account/{accountId}/transactions` | Our read-only pulls capped the number of records returned; use monthly statements for older history. |
| Statements | `GET /account/{accountId}/statements`, then `GET /statements/{statementId}/pdf` | Monthly PDFs, for the books and the accountant. |
| Create customer | `POST /ar/customers` | `name` and `email` required. `address` is optional, but if you send it, `name`, `address1`, `city`, `region`, `postalCode` and `country` (two-letter code) are all required; a partial address is refused. |
| Create invoice | `POST /ar/invoices` | Required: `customerId`, `invoiceDate`, `dueDate`, `lineItems` (name, quantity, unitPrice), `destinationAccountId`, `achDebitEnabled`, `creditCardEnabled`, `useRealAccountNumber`, `ccEmails` (may be empty). Useful: `invoiceNumber`, `payerMemo`, `servicePeriodStartDate`, `servicePeriodEndDate`, `sendEmailOption`. **Leave `sendEmailOption` out and it sends immediately;** set `DontSend` for a draft. Negative quantities work for credit lines. |
| List and get invoices | `GET /ar/invoices`, `GET /ar/invoices/{id}` | Filter by `customerId` yourself. |
| Update invoice | `POST /ar/invoices/{id}` | A full replace: send every field and every line. Only while unpaid. |
| Cancel invoice | `POST /ar/invoices/{id}/cancel` | Cancelling did not email the customer in our experience; tell the customer yourself. |
| Invoice payments | `GET /ar/invoices/{id}/payments` | |
| Send money | `POST /account/{accountId}/transactions` | To an existing recipient: `recipientId`, `amount`, `paymentMethod` (`ach`, `domesticWire`, `check`), `externalMemo`, `idempotencyKey`. Wires are rejected without a `purpose` (for example `{"simple": {"category": "employee"}}`). ACH can take days; use a wire when timing matters (payroll). Owner approves every one. |
| Recipients | `GET /recipients`, `GET /recipient/{id}`; create one in the dashboard or by API (path to confirm) | Payees (tax agencies, payroll, vendors). |
