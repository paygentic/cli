## paygentic contracts

A `Contract` is a set of priced lines with a fixed term, owned by one customer and billed in one currency

### Synopsis

A `Contract` is a set of priced lines with a fixed term, owned by one customer and billed in one currency. Every contract, and every change to it, is approved before it bills.

```
paygentic contracts [flags]
```

### Options

```
  -h, --help   help for contracts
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

* [paygentic](paygentic.md)	 - Paygentic API: The Paygentic API provides billing infrastructure for usage-based and subscription monetization — customers, subscriptions, usage metering, invoicing, entitlements, and payments
* [paygentic contracts create](paygentic_contracts_create.md)	 - Create
* [paygentic contracts decide](paygentic_contracts_decide.md)	 - Approve or reject
* [paygentic contracts get](paygentic_contracts_get.md)	 - Get
* [paygentic contracts get-contract-projected](paygentic_contracts_get-contract-projected.md)	 - Projected invoices
* [paygentic contracts list](paygentic_contracts_list.md)	 - List
* [paygentic contracts update](paygentic_contracts_update.md)	 - Update
