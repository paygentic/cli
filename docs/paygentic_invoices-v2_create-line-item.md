## paygentic invoices-v2 create-line-item

Create Manual Line Item

### Synopsis

Create a manual line item: an ad-hoc charge or credit that flows through the same collection pipeline as generated items. Exactly one of subscriptionId, contractLineId, customerId or invoiceId must be provided. A line with contractLineId belongs to that line of an approved contract, at the version in force, and is in the contract's currency; it is refused with 404 when no contract of yours holds the line, and with 409 when the contract was never approved or the version in force no longer has the line. Two lines may share one contract line and periodStart. A line with customerId alone belongs to the customer only: it is collected at its invoiceAt onto an invoice of the customer, one per currency, which stops at DRAFT for approval and is not charged automatically. A line with invoiceId goes on that invoice while it is ACTIVE, CLOSING or DRAFT; a DRAFT is calculated again with the line before it can be approved.

```
paygentic invoices-v2 create-line-item [flags]
```

### Examples

```
  paygentic invoices-v2 create-line-item --body-param.display-name Nathan54 --body-param.currency Rwanda Franc --body-param.quantity 6214.31 --body-param.unit-price 7408.13
```

### Options

```
      --body string                          Request body as JSON (alternative to individual flags). Can also be provided via stdin.
      --body-param.contract-line-id string   A line of one of your contracts, for a correction or a back-bill on that line. The contract and its version in force are read from it, and the line is in the contract's currency. Exactly one of subscriptionId, contractLineId, customerId or invoiceId must be provided.
      --body-param.currency string           ISO 4217 currency code (e.g., USD). Must match the subscription, contract or invoice currency. A line with customerId is invoiced in this currency. [required]
      --body-param.customer-id string        A customer of your merchant, for a line that belongs to the customer only, with no subscription. Exactly one of subscriptionId, contractLineId, customerId or invoiceId must be provided.
      --body-param.description string        Optional longer description shown on the invoice.
      --body-param.display-name string       Human-readable label shown on the invoice. [required]
      --body-param.idempotency-key string    Optional caller-provided idempotency key. Auto-generated if not provided.
      --body-param.invoice-at string         When to collect this item into an invoice. Defaults to now. Ignored when invoiceId is provided.
      --body-param.invoice-id string         The invoice ID to attach this item directly to. Exactly one of subscriptionId, contractLineId, customerId or invoiceId must be provided. The invoice must be ACTIVE, CLOSING or DRAFT; any other status is refused with 409. A DRAFT goes back to CLOSED and is calculated again with the line, so its totals and estimated tax include the line before it can be approved. Without periodStart and periodEnd, the line is dated now, kept inside the invoice's period.
      --body-param.item-id string            Optional item to tag this line with, for accounting/GL mapping. Must belong to the caller's merchant and must not be archived. A manual line has no price, so it is never reached by a later restamp — supplying it here is the only opportunity to tag it.
      --body-param.period-end string         End of the billing period for display purposes. Defaults to now; with invoiceId, to now kept inside the invoice's period. If that default is before the periodStart you send, it is periodStart.
      --body-param.period-start string       Start of the billing period for display purposes. Defaults to now; with invoiceId, to now kept inside the invoice's period. If that default is after the periodEnd you send, it is periodEnd.
      --body-param.quantity float            Number of units. [required]
      --body-param.subscription-id string    The subscription ID. Exactly one of subscriptionId, contractLineId, customerId or invoiceId must be provided.
      --body-param.unit-price float          Price per unit as a decimal amount (e.g., 29.99 for $29.99). Can be negative for credits or adjustments. [required]
  -h, --help                                 help for create-line-item
  -i, --idempotency-key string               Optional idempotency key. If provided, duplicate requests with the same key return the previously created item.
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

* [paygentic invoices-v2](paygentic_invoices-v2.md)	 - Invoice V2 operations supporting billing cycles organized by time periods
