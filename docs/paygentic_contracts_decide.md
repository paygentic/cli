## paygentic contracts decide

Approve or reject

### Synopsis

Approves or rejects the draft of a contract that was never approved, or the change that waits beside an approved contract. Needs the `contracts:approve` permission, whoever wrote the contract. Send the `updatedAt` of the version you read as `basedOnUpdatedAt`.

`approve` writes every line item of the whole term in one transaction, and the contract becomes the version in force with the approver and the time recorded. The approval time is read from the customer's test clock when it has one. Approving a change to a contract that is already approved writes every line again from its first window not yet billed: line items on a `CLOSING` or `CLOSED` invoice come off it, and line items on an invoice past `DRAFT` do not change. A `DRAFT` invoice that the change would bill differently is cancelled, and all its lines go back to be invoiced again with the changed ones on the next collection; a `DRAFT` the change bills the same is left as it is. It answers 409 `CONTRACT_INVOICE_CALCULATING` and changes nothing when a line item it would change is on an invoice being calculated; retry the approval a moment later. `reject` ends a draft as `rejected`, or discards a pending change and leaves the version in force as it was.

409 carries a `code`. `CONTRACT_NOT_PENDING`: nothing waits for a decision, because the contract was decided or rejected. `CONTRACT_CHANGED`: the version changed after you read it. `CONTRACT_INVALID`: the content has validation errors, listed in `details.errors`. `CONTRACT_RENEWED`: the contract has a renewal, named in `details.renewedBy`, and the change's end (`contractEnd`, or an earlier `terminatedAt`) runs past the renewal's start; reject the renewal, or terminate it at its start, first. Each 409 leaves the contract as it was.

```
paygentic contracts decide [flags]
```

### Examples

```
  paygentic contracts decide --id <id> --decision reject --based-on-updated-at 2025-04-08T08:14:55.793Z
```

### Options

```
  -b, --based-on-updated-at updatedAt   The updatedAt of the draft or pending change as the person read it. When it changed since, the decision is refused with 409 `CONTRACT_CHANGED`. [required]
      --body string                     Request body as JSON (alternative to individual flags). Can also be provided via stdin.
      --decision approve                approve generates the line items and makes the version the one in force. `reject` rejects a draft, or discards a pending change. (options: approve, reject) [required]
  -h, --help                            help for decide
  -i, --id string                       The contract ID. [required]
  -r, --reason string                   Why the version is rejected. An approval refuses it.
  -t, --text string                     Notes on the rejection. An approval refuses it.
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
