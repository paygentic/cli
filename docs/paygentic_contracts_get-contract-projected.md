## paygentic contracts get-contract-projected

Projected invoices

### Synopsis

Returns the invoices the contract would produce, grouped as the invoice collector groups them, and writes nothing. It reads the pending change when one waits for approval and the contract in force otherwise. From a line's next billing moment a pending change shows its new amounts; before it, the amounts of the contract in force. A window already on an invoice, whatever its status, is not listed: the contract's invoices show it. When approving the pending change would take a window off its invoice (a draft, or an invoice not yet a draft), its replacement is listed, and so is every other fee or usage window of the contract on a draft that approval cancels. An invoice is one customer, currency, `autoCharge`, `bankTransferOnly`, `autoApprove.invoices`, invoice date and charge date, so a renewal invoiced early is apart from usage charged on the same day. The dates read on the customer's clock: an invoice date that has passed is shown as now. A metered line shows its rate in `unitPrice` and has no `quantity` or `subtotal` until the usage is measured. `paymentTermDays` is the larger of the customer's term (else the merchant's) and the days from the invoice date to the charge date. A rejected contract has no invoices. A draft with content no invoice can be generated from answers 400 `CONTRACT_LINE_NOT_PROJECTABLE`.

```
paygentic contracts get-contract-projected [flags]
```

### Examples

```
  paygentic contracts get-contract-projected --id <id>
```

### Options

```
  -h, --help         help for get-contract-projected
  -i, --id string    The contract ID. [required]
  -l, --limit int    Number of invoices to return. (default 50)
      --offset int   Number of invoices to skip.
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
