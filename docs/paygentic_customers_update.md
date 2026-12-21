## paygentic customers update

Update

### Synopsis

Update

```
paygentic customers update [flags]
```

### Examples

```
  paygentic customers update --id <id>
```

### Options

```
      --body string                                                       Request body as JSON (alternative to individual flags). Can also be provided via stdin.
  -e, --external-id string                                                Merchant-defined identifier for this customer in their own system. Set to null to clear.
  -h, --help                                                              help for update
      --id string                                                         The unique identifier of the customer. [required]
      --invoice-payment-details PAYMENT_DETAILS_IN_USE_BY_BANK_TRANSFER   How this customer pays a bank-transfer-only invoice, or any invoice while the merchant has payments disabled (Paygentic does not collect the merchant's invoices). Free text; line breaks are kept. Replaces the merchant's payment details on this customer's invoices. Set to null or an empty string to fall back to the merchant's: where the merchant has none, clearing it answers 400 PAYMENT_DETAILS_IN_USE_BY_BANK_TRANSFER while this customer has a bank-transfer-only subscription that is active or awaiting payment, or a bank-transfer-only contract that is a draft, scheduled or active. An invoice already issued keeps the text it was issued with. Setting or clearing it needs the `merchants:write` permission, as the merchant's own payment details do.
  -n, --notification-settings string                                      Notification preferences for this customer. Only provided fields are updated.
  -p, --payment-term-days paymentTermDays                                 Payment term in days ("Net X") of this customer's invoices that belong to the customer rather than to a subscription, such as contract and manual invoices, and of a subscription started for the customer without its own paymentTermDays. Set to null to fall back to the merchant's `defaultPaymentTermDays`. A subscription already started keeps the term it started with.
      --tax-id string                                                     Business tax registration identifier. Sample values: 'GB123456789' for UK VAT, 'DE123456789' for German VAT, 'FR12345678901' for French VAT. Enables inter-company tax handling and exemption from standard tax collection. Assign null to delete the identifier.
      --tax-rates string                                                  JSON value (one of: number | object)
      --test-clock-id string                                              A test clock of the same merchant, not deleted, that drives this customer's contract billing. Applies to contracts only: a subscription keeps its own test clock. Refused with 400 in production. Set to null to detach the clock.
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

* [paygentic customers](paygentic_customers.md)	 - A `Customer` is an entity connected to a `Merchant` via a `Subscription`
