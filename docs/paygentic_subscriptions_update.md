## paygentic subscriptions update

Update

### Synopsis

Updates the subscription's settings. Switching `versionPolicy` to `floating` is refused with 400 when following the plan's default version would credit unused balance on a reset cycle that is not the subscription's billing period: a feature the default starts must reset from the subscription's billing anchor, and a feature the subscription keeps goes on resetting on its current cycle.

```
paygentic subscriptions update [flags]
```

### Examples

```
  paygentic subscriptions update --id <id>
```

### Options

```
  -a, --auto-charge ADDRESS_COUNTRY_REQUIRED   Enable or disable automatic charging of invoices using stored payment methods. At a merchant with a tax account, auto-charge and bank-transfer-only billing never reach checkout, where the customer's address is asked for, so they need the customer's two-letter country: turning it on for a subscription that is not tax-exempt, for a customer without one, answers 400 ADDRESS_COUNTRY_REQUIRED, and nothing changes.
      --body string                            Request body as JSON (alternative to individual flags). Can also be provided via stdin.
  -e, --ending-at string                       date/time value
  -h, --help                                   help for update
  -i, --id string                              [required]
  -m, --minimum-account-balance string         Deprecated. This field is ignored and has no effect.
  -p, --payment-term-days int                  Payment term in days ("Net X") applied to subsequently generated invoices: invoice dueAt = invoice issue date + paymentTermDays. Valid on any subscription, whatever its payment method. Set 0 for "due on issue". Already-issued invoices keep their snapshotted dueAt.
      --renewal-reminder-days string           Override plan setting for number of days before renewal to send the reminder. Set to null to use plan default.
      --renewal-reminder-enabled string        Override plan setting for renewal reminder emails. Set to true to enable, false to disable, or null to use plan default.
  -s, --status string                          options: terminated
      --tax-exempt ADDRESS_COUNTRY_REQUIRED    When true, forces tax rate to 0%. Setting it to false on an auto-charge or bank-transfer-only subscription at a merchant with a tax account needs the customer's two-letter country: without one it answers 400 ADDRESS_COUNTRY_REQUIRED, and nothing changes.
      --terminated-at string                   Effective termination timestamp. Capped at the current effective time (future values are clamped). Must be strictly after the subscription's start date — values at or before startedAt are rejected with 400.
      --terminated-by string                   Identifier of entity that cancelled the subscription. Sample values: 'cust_abc123' for customer-initiated cancellation, 'org_xyz789' for merchant-initiated cancellation
      --termination-reason string              Explanation for subscription cancellation. Sample values: 'Customer requested cancellation', 'Payment failure', 'Service migration', 'Contract expiration'
  -v, --version-policy floating                How the subscription follows new versions of its plan. floating follows the plan's default version: when the default changes, the subscription bills from the new default from its next billing period. `pinned` keeps the plan version that the subscription holds. A subscription created without a value is `floating`. A change to this value does not change a billing period that has already started. (options: floating, pinned)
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

* [paygentic subscriptions](paygentic_subscriptions.md)	 - A `Subscription` is a customer's commitment to purchase a `Product` following the terms of a `Plan` and its linked `Prices`
