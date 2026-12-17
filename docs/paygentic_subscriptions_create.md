## paygentic subscriptions create

Create

### Synopsis

Creates a subscription for an existing customer or creates a new customer as part of the action.

```
paygentic subscriptions create [flags]
```

### Examples

```
  paygentic subscriptions create --name Monthly API Service --plan-id plan_abc123 --started-at 2024-01-15T00:00:00Z
```

### Options

```
      --add-prices string                        Catalog prices to bill on this subscription that its plan version does not carry. Each must be owned by the same merchant and use the standard price model.
      --auto-charge taxExempt                    Enable automatic charging of invoices using stored payment methods. When true, invoices will be automatically paid using off-session payment. Defaults to false. At a merchant with a tax account, auto-charge and bank-transfer-only billing never reach checkout, where the customer's address is asked for, so they need the customer's two-letter country: unless taxExempt is true, starting the subscription (on create, or when a proposal is approved) with `autoCharge: true` or `metadata.bankTransferOnly: true` for a customer without one answers 400 `ADDRESS_COUNTRY_REQUIRED`, and nothing is started.
  -b, --billing-anchor startedAt                 A billing anchor for this subscription, in place of the plan's. Any instant, past or future. The subscription's billing anchor is its first recurrence on or after startedAt, stepping back or forward by whole billing cadences. Example: on a monthly plan, an anchor of '2027-01-31T00:00:00Z' with a start of '2026-10-10T00:00:00Z' gives '2026-10-31T00:00:00Z'. A create is refused with 400 when the resolved anchor does not line up with the usage period anchor of a feature that credits unused balance. A day the month does not have, such as the 31st of a 30-day month, bills on that month's last day, and the boundary returns to the original day in the next month that has it. Omit it to use the plan's billing anchor. A repeated create gets 409 when it names an anchor that resolves to a different instant than the existing subscription's, or one that differs from the anchor the subscription was created from, even when both resolve to the same instant. The `billingAnchor` a response returns is the resolved instant, so a replay must send the anchor of the original request, not that value.
      --body string                              Request body as JSON (alternative to individual flags). Can also be provided via stdin.
      --change-description string                A free-text note on why these intervals are changing.
      --change-metadata string                   Your own key-value data about the change, such as a CRM deal ID.
      --change-reason correction                 Why a change was made. correction repairs data that was entered wrong; `migration` moves a contract from another system; `commercial` is a real change to the deal; `contractual` applies a step the original contract scheduled, such as an annual uplift. Defaults to `unspecified`. (options: commercial, correction, migration, unspecified, contractual)
      --customer customerId                      Fields to create a new customer and consumer. Will use an existing consumer if one exists with the same email address. Required if customerId is not provided. Address with complete tax information (country, state, zipCode) is required for tax calculation when using Paygentic Tax.
      --customer-id string                       Unique identifier for a customer
      --elapsed-period-billing startedAt         Whether a backdated start bills its elapsed periods. A start is backdated when startedAt is more than 24 hours before the subscription is created. `none` bills only charges that fall due from the moment of creation, for a customer whose earlier periods another system already billed. `per_period` bills every charge that fell due from `startedAt`, on one first invoice; it refuses a `startedAt` more than 12 months back, with the code `PER_PERIOD_LOOKBACK_EXCEEDED`. Has no effect on a start that is not backdated. Defaults to `none`. (options: none, per_period) (default "none")
      --ending-at string                         Subscription expiration timestamp in ISO 8601 format. Sample values: '2024-12-31T23:59:59Z', '2025-01-15T10:30:00Z'. Omit for indefinite subscriptions. Must be after startedAt: a value at or before it is rejected with 400.
  -h, --help                                     help for create
      --metadata string                          Free-form merchant metadata to attach to the subscription. Values must be strings, numbers, or booleans.
      --minimum-account-balance string           Deprecated. This field is ignored and has no effect.
  -n, --name string                              Subscription identifier combining customer and service details. Sample values: 'TechCorp - LLM API Access', 'Analytics Co - Data Platform Enterprise', 'StartupXYZ - Image Generation Service', 'Enterprise Inc - ML Training Platform' [required]
      --override-prices string                   Rate or quantity overrides for prices the plan version does carry.
      --payment-term-days paymentTermDays        Payment term in days ("Net X") applied to every invoice the subscription generates: invoice dueAt = invoice issue date + paymentTermDays. Without it the subscription takes the customer's paymentTermDays, else the merchant's `defaultPaymentTermDays`, read when the subscription starts, and 0 ("due on issue") when neither is set. Valid on any subscription, whatever its payment method. With a non-zero value Invoice 0's payment session expires at its due date. Sending `sessionExpiryMinutes` beside a non-zero `paymentTermDays` answers 400 `SESSION_EXPIRY_NOT_ALLOWED_WITH_PAYMENT_TERM`; a non-zero term taken from the customer or the merchant overrides it instead.
      --plan-id string                           Unique identifier for a plan [required]
      --prefund-amount string                    Deprecated. This field is ignored and has no effect.
      --redirect-urls string                     Optional redirect URLs after payment completion or failure. If not provided, uses default platform behavior.
      --remove-prices string                     Plan prices this subscription does not bill.
      --renewal-reminder-days string             Override plan setting for number of days before renewal to send the reminder. Only used if renewalReminderEnabled is true (or inherited from plan). Set to null to use plan default.
      --renewal-reminder-enabled string          Override plan setting for renewal reminder emails. When set, this subscription's setting takes precedence over the plan default. Set to true to enable reminders, false to disable, or null/omit to use plan default.
      --session-expiry-minutes paymentTermDays   Number of minutes until the payment session expires. Defaults to 240 minutes (4 hours) if not provided. Not accepted with a non-zero paymentTermDays: the session then expires at the invoice due date.
      --started-at string                        Subscription activation timestamp in ISO 8601 format. Sample values: '2024-01-15T10:30:00Z', '2024-02-01T00:00:00Z' [required]
      --tax-exempt                               When true, forces tax rate to 0%. Use for customers with verified tax-exempt status.
      --test-clock-id string                     Test clock identifier for simulating time-based billing scenarios. Sample values: 'tc_abc123xyz', 'tc_789def456'. Restricted to non-production environments (local, dev, sandbox). Must belong to the same merchant organization.
  -v, --version-policy floating                  How the subscription follows new versions of its plan. floating follows the plan's default version: when the default changes, the subscription bills from the new default from its next billing period. `pinned` keeps the plan version that the subscription holds. A subscription created without a value is `floating`. A change to this value does not change a billing period that has already started. (options: floating, pinned)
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
