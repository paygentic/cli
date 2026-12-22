## paygentic contracts update

Update

### Synopsis

Edits the draft while the contract was never approved. Once it is approved, the first PATCH opens a pending change as a copy of the version in force with the fields sent applied, and later PATCHes edit that change. The version in force does not change until the pending change is approved.

Send `basedOnUpdatedAt` with the `updatedAt` you read, to edit a draft or a pending change. Without it, a contract that has one answers 409 `CONTRACT_PENDING_CHANGE_EXISTS`. A draft that changed since you read it answers 409 `CONTRACT_CHANGED`. A rejected contract answers 409 `CONTRACT_NOT_PENDING`. With `autoApprove.contract: true`, a change whose end runs past the start of the contract's renewal answers 409 `CONTRACT_RENEWED`, naming the renewal in `details.renewedBy`, and nothing is written.

When you send `lines`, they are the complete set. A line you leave out is removed. Without `lines`, the lines stay as they are. A line you keep cannot change its item: an entry with another of your items as `itemId` is refused with 400 `CONTRACT_LINE_ITEM_CHANGED` (an item that is not yours is 404). To sell another item, leave the line out and add a new item entry with `replacesLineId` naming it, so the new line bills from the old line's next billing moment. A one-off line whose charge is already on an invoice past draft cannot give way to a one-off for another item: that would bill the charge again, so the PATCH answers 400 `CONTRACT_LINE_ONE_OFF_BILLED` on the new entry and writes nothing. While the charge is not billed, the one-off can be removed and another added. The customer and the currency cannot change: send the same value or leave them out, else the response is 400 `CONTRACT_FIELD_FIXED`.

When the draft or the pending change, with this PATCH applied, has `autoApprove.contract: true`, the PATCH needs the `contracts:approve` permission and answers 403 without it. This is so even when the body does not send `autoApprove`, for example a rename of a contract that already auto-approves. Such a PATCH approves a draft in the same request when its content is valid. When it is not valid, the draft stays waiting and `validation` lists the errors. A pending change to an approved contract is approved the same way, and its terms apply from each line's next billing moment. When an invoice of the contract is being calculated, the PATCH answers 409 `CONTRACT_INVOICE_CALCULATING` and writes nothing; retry it in a moment.

```
paygentic contracts update [flags]
```

### Examples

```
  paygentic contracts update --id <id>
```

### Options

```
      --auto-approve string                           JSON object
      --auto-charge                                   Charge the invoices with the customer's stored payment method.
      --auto-renewal off                              The term of each renewal: off, or an ISO 8601 duration of one day or more, such as `P1Y`. Changed like any other field, through the pending change.
      --bank-transfer-only invoicePaymentDetails      Pay the invoices by bank transfer only. Their invoices print payment details, so turning it on needs invoicePaymentDetails on the customer or the merchant: without them it answers 400 `BANK_TRANSFER_ONLY_REQUIRES_PAYMENT_DETAILS`. A contract that has it on stays editable after they are cleared. At a merchant with a tax account, auto-charge and bank-transfer-only billing never reach checkout, where the customer's address is asked for, so they need the customer's two-letter country: turning `autoCharge` or `bankTransferOnly` on for a customer without one answers 400 `ADDRESS_COUNTRY_REQUIRED`, and nothing is written.
      --based-on-updated-at updatedAt                 The updatedAt of the draft or pending change you read. It is required to edit a draft or a pending change. A different value answers 409 `CONTRACT_CHANGED`.
      --billing-anchor string                         The date the contract's billing cycles are counted from. Null: the contract start.
      --billing-starts-at string                      The date billing starts. Null: the contract start. A rate in force then counts its yearly uplift from the contract year of this date, because a price imported mid-term already carries the earlier uplifts.
      --body string                                   Request body as JSON (alternative to individual flags). Can also be provided via stdin.
      --change-reason correction                      Why a change was made. correction repairs data that was entered wrong; `migration` moves a contract from another system; `commercial` is a real change to the deal; `contractual` applies a step the original contract scheduled, such as an annual uplift. Defaults to `unspecified`. (options: commercial, correction, migration, unspecified, contractual)
      --contract-end string                           date/time value
      --contract-start string                         date/time value
      --currency string                               string value
      --customer-id string                            Unique identifier for a customer
  -h, --help                                          help for update
  -i, --id string                                     The contract ID. [required]
  -l, --lines id                                      The complete set of lines. An entry with an id keeps that line and changes the fields sent. An entry without one is a new line. A line left out is removed.
      --name string                                   string value
      --note string                                   string value
  -p, --prompt-payment-discount percent               The prompt payment discount to offer, or null for none. Left out on a PATCH, it keeps its value. percent must be greater than 0 and less than 100, and `windowDays` at least 1, or the request is refused with a 400. No other setting is checked against it.
  -r, --renewal-of string                             Fixed at create: a value other than the contract's own is refused.
      --terminated-at string                          End the contract early on this date.
      --termination-reason string                     string value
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
