## paygentic contracts create

Create

### Synopsis

Creates a contract as a draft for a customer of your merchant. Nothing is billed until the contract is approved. Both `autoApprove` values are required, with no default. A customer, item, billable metric or plan version of another merchant answers 404, and nothing is written.

With an `externalReference`, a create finds the contract that record already has. When there is one, the response is that contract, with status 200, and nothing is created. A rejected contract does not count: the record's next create makes a new contract. Sends of one record are handled one at a time. When two sends arrive together and the second waits too long for the first, it answers 409 `TRANSIENT_CONTENTION`: that is not a completed send, so send it again. A new contract answers 201.

With an `idempotencyKey`, a repeat of the request answers 200 with the contract the first send made, whatever its status: send the same key when an answer was lost, and you never make a second contract. The key is checked before the `externalReference`. Sends of one key are handled one at a time; one that waits too long answers 409 `TRANSIENT_CONTENTION`, which is not a completed send, so send it again with the same key.

A `currency` the platform does not support answers 400 `CONTRACT_CURRENCY_NOT_SUPPORTED` naming it, and nothing is written. A supported `currency` your merchant has not enabled yet answers 201 with a draft, and `validation` holds a `CONTRACT_CURRENCY_NOT_ENABLED` entry on the field `currency`: the draft cannot be approved until you enable the currency.

With `autoApprove.contract: true`, the create needs the `contracts:approve` permission and answers 403 without it. A valid contract is then approved in the same request. When it is not valid, the contract stays a draft and `validation` lists the errors.

```
paygentic contracts create [flags]
```

### Examples

```
  paygentic contracts create --customer-id <id> --currency Baht --name <value> --contract-start 2024-08-09T00:47:00.696Z --contract-end 2026-08-18T07:23:51.135Z
```

### Options

```
      --auto-approve contract                         Two separate choices. contract: approve the contract, and each change to it, when it is written. It needs the `contracts:approve` permission. `invoices`: approve its invoices when they are collected. [required]
      --auto-charge                                   Charge the invoices with the customer's stored payment method. [required]
      --auto-renewal off                              The term of each renewal: off, or an ISO 8601 duration of one day or more, such as `P1Y`. The renewal job creates the next contract this long, starting at `contractEnd`, the merchant's `contractRenewalLeadTime` before it. Left out on create, the contract takes the merchant's `contractAutoRenewalDefault`.
      --bank-transfer-only invoicePaymentDetails      Pay the invoices by bank transfer only. Their invoices print payment details, so the customer or the merchant needs invoicePaymentDetails: without them a create with `true` answers 400 `BANK_TRANSFER_ONLY_REQUIRES_PAYMENT_DETAILS`. At a merchant with a tax account, auto-charge and bank-transfer-only billing never reach checkout, where the customer's address is asked for, so they need the customer's two-letter country: a create with `autoCharge` or `bankTransferOnly` true for a customer without one answers 400 `ADDRESS_COUNTRY_REQUIRED`, and nothing is created. [required]
      --billing-anchor string                         The date the contract's billing cycles are counted from. Null: the contract start.
      --billing-starts-at string                      The date billing starts. Null: the contract start. A rate in force then counts its yearly uplift from the contract year of this date, because a price imported mid-term already carries the earlier uplifts.
      --body string                                   Request body as JSON (alternative to individual flags). Can also be provided via stdin.
      --contract-end string                           [required]
      --contract-start string                         [required]
      --currency string                               The contract's currency, as an ISO 4217 code. It cannot change after create. [required]
      --customer-id string                            Unique identifier for a customer [required]
  -e, --external-reference string                     The record in another system, such as a CRM deal, that the contract comes from. A create that names a record that already has a contract returns that contract and creates nothing.
  -h, --help                                          help for create
  -i, --idempotency-key contracts:approve             Your key for this request, for safe retries: at least one character that is not a space. A create with a key your merchant already created a contract under answers 200 with that contract, whatever its status and whatever this body says, and creates nothing, once the body passes the checks every create runs first (the schema, a supported currency, and contracts:approve for `autoApprove.contract`). The key is checked before the `externalReference`.
  -l, --lines string                                  The contract's lines. Every entry is a new line. [required]
      --name string                                   [required]
      --note string                                   string value
  -p, --prompt-payment-discount percent               The prompt payment discount to offer, or null for none. Left out on a PATCH, it keeps its value. percent must be greater than 0 and less than 100, and `windowDays` at least 1, or the request is refused with a 400. No other setting is checked against it.
  -r, --renewal-of string                             Unique identifier for a contract.
  -u, --uplift-percent CONTRACT_UPLIFT_OUT_OF_RANGE   The yearly price uplift, in percent, from 0 to 10000. A contract with a higher uplift is kept as a draft with a CONTRACT_UPLIFT_OUT_OF_RANGE validation error and cannot be approved.
```

### Options inherited from parent commands

```
      --agent-mode             Enable structured errors and default TOON output for AI coding agents. Automatically enabled when a known agent environment is detected (CLAUDE_CODE, CURSOR_AGENT, etc.). Use --agent-mode=false to disable.
      --bearer-auth string     API key authentication
      --color string           Control colored output: auto (color when output is a TTY), always, or never. Respects NO_COLOR and FORCE_COLOR env vars. (default "auto")
  -d, --debug                  Log request and response diagnostics to stderr
      --dry-run                Preview the request that would be sent without executing it (output to stderr)
  -H, --header stringArray     Set a custom HTTP request header (format: "Key: Value"). Can be specified multiple times.
      --include-headers        Include HTTP response headers in the output
  -q, --jq string              Filter and transform output using a jq expression (e.g., '.name', '.items[] | .id')
      --no-interactive         Disable all interactive features (auto-prompting, explorer auto-launch, TUI forms)
  -o, --output-format string   Specify the output format. Options: pretty, json, yaml, table, toon. (default "pretty")
      --server string          Select a server by index (for indexed servers) or name (for named servers)
      --server-url string      Override the default server URL
      --timeout string         HTTP request timeout (e.g., 30s, 5m, 100ms)
      --usage                  Print the CLI Usage schema in KDL format
```

### SEE ALSO

* [paygentic contracts](paygentic_contracts.md)	 - A `Contract` is a set of priced lines with a fixed term, owned by one customer and billed in one currency
