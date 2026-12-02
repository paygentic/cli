## paygentic prices create

Create

### Synopsis

Create

```
paygentic prices create [flags]
```

### Examples

```
  paygentic prices create --invoice-display-name <value> --payment-term in_arrears --properties '{"maxPrice":"<value>","minPrice":"<value>"}'
```

### Options

```
      --billable-metric-id string      Unique identifier for a billable metric
      --billing-cadence string         ISO 8601 duration for recurring charges (e.g., 'P1M' for monthly, 'P1Y' for yearly) or 'P0D' for one-time charges. Required for fees, optional for billable metrics. Sample values: 'P0D' for one-time, 'P1M' for monthly recurring, 'P1Y' for yearly recurring
      --body string                    Request body as JSON (alternative to individual flags). Can also be provided via stdin.
      --feature string                 JSON object
      --fee-id string                  The unique identifier for the fee referred to by this price. Either billableMetricId or feeId must be provided.
  -g, --grant-discount-enabled         When true, grants applied to a subscription will discount usage charged by this price. Only supported for standard metered prices.
  -h, --help                           help for create
      --invoice-display-group string   Presentation only. Prices sharing this value, within one billing period, print as a single row on the rendered invoice PDF and are described by this string. Every member still bills its own line item on the ledger, this API and the compliance document. The combined row's rate is derived from the members' own rates. Requires the 'standard' pricing model. Sample values: 'Cross Border Fees', 'FX Fees'
      --invoice-display-name string    Line item label shown on customer invoices. Sample values: 'Claude Token Consumption', 'Storage Usage (GB)', 'Inference API Calls', 'Image Generation Count', 'Training Compute Hours', 'Data Transfer (TB)' [required]
      --is-obligation                  A fixed amount owed whole rather than a per-period rate. An obligation is not prorated over a partial first period: when a subscription starts before its billing anchor, no truncated stub is billed and the first charge is the full amount at the next anchor. An obligation also refuses an interval boundary that falls strictly inside one of its own billing periods, since part of an amount owed whole is not a thing to bill. Defaults to false, which is a rate and is today's behaviour for every price. Not supported on a metered price, whose amount resolves from usage at close.
  -m, --model string                   Pricing calculation model. Required for billable metrics, optional for fees (defaults to 'standard'). 'standard', 'volume' and 'package' are accepted; fees only support 'standard'; 'package' requires a pricingUnitId. For percentage/revenue-share use 'standard' with a unit-price multiplier. Legacy prices using 'dynamic'/'percentage' stay readable and billable but cannot be created. (options: standard, volume, package)
      --payment-term string            Billing timing preference: 'in_advance' (prepaid — charged upfront or drawn from a prepaid commitment) or 'in_arrears' (charged at period end). (options: in_arrears, in_advance) [required]
      --pricing-unit-id string         Unique identifier for a pricing unit
      --properties string              JSON value (one of: { unitPrice: string } | { maxPrice: string, minPrice: string } | { tiers: object[] } | { blockSize: string, blockRate: string, window: string } | { maxCharge: string, minCharge: string, percentage: string })
      --quantity int                   Quantity for invoice line items. Total per period = quantity × unitPrice. Only supported for fee prices; metered prices derive quantity from usage. Defaults to 1.
  -r, --rate-type string               What properties.unitPrice is denominated in. 'amount' (the default) is an amount of the invoice currency for each unit metered, so the quantity is the multiplier. 'proportion' is the reverse: a dimensionless share of a currency-denominated quantity, so '0.02' is 2% and the invoice prints '2.00%'. Presentation only. Requires a standard metered price in real currency. (options: amount, proportion)
  -t, --tax IN_SCOPE                   A price's tax declaration. Optional on write — a price that declares nothing is IN_SCOPE, and is billed and taxed exactly as it was before this object existed. Always present on read. Replaced as a whole on update: send the object to change it, omit it to leave it alone.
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

* [paygentic prices](paygentic_prices.md)	 - A `Price` determines the monetary value for a single unit of a `Billable Metric`
