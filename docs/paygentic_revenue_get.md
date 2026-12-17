## paygentic revenue get

Get revenue summary

### Synopsis

Returns revenue summary with invoice and payment breakdowns (outstanding/paid/writtenOff), plus a time-series trend. Revenue is what was billed in the period (by default, invoices issued in it; see periodBasis), whatever their status since, less refunds and prompt payment discounts taken, all excluding tax; completed payments are reported under payments, never in revenue.

```
paygentic revenue get [flags]
```

### Examples

```
  paygentic revenue get --start-time 2024-07-23T16:05:39.311Z --end-time 2026-04-29T18:43:05.586Z
```

### Options

```
  -b, --bucket-width string            Time bucket granularity for trend data (options: hour, day, week) (default "day")
      --currency string                ISO 4217 currency code (e.g. 'USD') to scope every figure to. Defaults to the merchant's primary currency, except with groupBy=currency, where omitting it returns every currency.
      --customer-id string             Narrow the read to one of the merchant's customers.
  -e, --end-time string                End of the read window, excluded: the read counts startTime <= t < endTime, so a month ends at the first instant of the next month (ISO 8601 format) [required]
  -g, --group-by string                Group invoice data by dimension. Allowed values: 'plan' (max 5 groups, top 4 + 'other' when exceeding; invoices with no subscription form one 'none' group labelled 'No plan'), 'customer' (max 25 groups, top 24 + 'other' when exceeding, sorted by revenue descending), both in one currency like an ungrouped read, 'currency' (one entry per currency, primary currency first then alphabetical). Note: groupBy values are mutually exclusive — combining them returns a 400 error. When groupBy=currency is active, top-level netRevenue, invoices, and payments fields are omitted; currencyBreakdown is the sole data source. (options: plan, customer, currency)
  -h, --help                           help for get
  -m, --merchant-id string             The merchant whose revenue to read. Defaults to the merchant your API key belongs to, and is required when you belong to several merchants. Every read is scoped to one merchant; customerId and subscriptionIds narrow it further.
  -p, --period-basis string            Which date places revenue inside the window. 'issued' (default) counts whole invoices by their issue date, the basis revenue is recognised on. 'billingPeriod' counts invoice lines by the start of the period each line bills, so a window covering one billing period returns that period's charges, whichever invoices carry them: this month's advance fee and this month's arrears usage. Paid, outstanding and written-off follow each line's invoice, and the part of an unpaid invoice that the connected accounting system shows paid splits across its lines by line total including tax; a refund splits across its invoice's lines by subtotal; payments not tied to an invoice are excluded because they bill no period. (options: issued, billingPeriod) (default "issued")
      --start-time string              Start of the read window, included (ISO 8601 format) [required]
      --subscription-ids stringArray   Narrow the invoice figures to some of the merchant's subscriptions. A payment is not tied to a subscription, so the payment figures are not narrowed by it.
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

* [paygentic revenue](paygentic_revenue.md)	 - Revenue data from invoices and payments
