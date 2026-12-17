## paygentic invoices-v2 list

List

### Synopsis

List invoices with optional filters. Platform users can use nextActionAt=ready to get invoices ready for processing.

```
paygentic invoices-v2 list [flags]
```

### Examples

```
  paygentic invoices-v2 list
```

### Options

```
      --contract-id customerId   Filter to the invoices that carry at least one line item of this contract: a line generated from it, or a manual line added to one of its lines. Authorizes against the contract's merchant, as customerId does; a `customerId` or `merchantId` sent beside it narrows the list.
      --customer-id string       Filter invoices by customer ID. Authorizes against the customer's merchant; takes precedence as the merchant source when combined with other filters.
  -h, --help                     help for list
  -l, --limit int                Maximum number of invoices to return (default 10)
  -m, --merchant-id string       Filter invoices by merchant ID
  -n, --next-action-at string    Filter for invoices ready for processing (platform only). Lists subscription invoices only: invoices that belong to a customer are not processed this way yet. (options: ready)
      --offset int               Number of invoices to skip for pagination
      --status string            Filter invoices by status (options: ACTIVE, CLOSING, CLOSED, CALCULATING, DRAFT, APPROVED, ISSUED, PAYMENT_FAILED, PAID, CANCELLED, WRITTEN_OFF, FAILED)
      --subscription-id string   Filter invoices by subscription ID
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
