---
name: arkcli-plans
version: 1.2.0
description: "Manage BytePlus Agent Plan and Coding Plan personal subscriptions and team seats: query holdings, buy or renew through web payment, inspect models, apply ark-code-latest routing, assign seats, and rotate personal or team API keys. Route quota, AFP, reset dates and consumption to arkcli-usage; prices to arkcli-pricing; local client configuration to arkcli-helper. Shared packages use --plan agent-plan-team --type agent-plan-team-shared-pool, require administrator permission and a concrete project, and use manually distributed keys."
metadata:
  requires:
    bins: ["arkcli"]
  cliHelp: "arkcli plans --help"
---

# BytePlus plans

Read [`../arkcli-shared/SKILL.md`](../arkcli-shared/SKILL.md) first. Read the relevant reference before purchase, renewal, routing changes, seat assignment, or credential rotation.

## Products and routing

| Plan | Scope | Tiers |
|---|---|---|
| `agent-plan` | Personal | small / medium / large / max |
| `agent-plan-team` | Team seat | small / medium / large / max |
| `coding-plan` | Personal | lite / pro |
| `coding-plan-team` | Team seat | lite / pro |

- Holdings/status: `arkcli plans get`; no arguments required. Do not interpret this as quota or usage.
- Models/specifications: `arkcli plans model-list --plan <plan> --mode all|direct|routing`. Omission selects only when exactly one active plan exists; otherwise ask for a target.
- Configure an Agent or invoke a concrete model: use `direct_models[].model_name`.
- Change `ark-code-latest`: read `models[]` from `--mode routing`, confirm the target, then `arkcli plans model-apply --plan <plan> --model <id|output-name|auto>`. Omitted `--plan` defaults to `agent-plan-team`; prefer explicit selection. This writes the control plane, not local Agent configuration.
- Seat metadata/bindings: `plans team seat-list --plan agent-plan-team|coding-plan-team`.
- Assign seats: resolve exact UserIDs through `arkcli iam userid` when needed, then `plans team seat-assign --plan <team-plan> --bind seat-id=user-id`. Read the reference and obtain confirmation.
- Quota, AFP, reset dates, model consumption: hand off to [`arkcli-usage`](../arkcli-usage/SKILL.md).
- Subscription prices: hand off to [`arkcli-pricing`](../arkcli-pricing/SKILL.md).
- Agent model/provider configuration: hand off to [`arkcli-helper`](../arkcli-helper/SKILL.md).
- Shared packages are an Agent Plan Team type, not an independent Plan: `--plan agent-plan-team --type agent-plan-team-shared-pool` for buy/renew/model-list. Require an enterprise administrator and a concrete project, not account-wide scope. Use dedicated shared-package data, never normal seat figures.
- Shared-package purchase requires positive integer `--quantity`; renewal preserves quantity and does not accept `--seat-ids`. Both retain BytePlus web payment. Shared-package route changes, seat binding and Key rotation are not supported in this phase; their shadow seats are not user seats.

## Purchase and renewal: web payment only

Read [plans buy](references/arkcli-plans-buy.md) or [plans renew](references/arkcli-plans-renew.md).

1. Collect the explicit plan, tier for purchase, duration, and team quantity or renewal SeatIDs. Do not choose paid parameters for the user.
2. Run without `--yes` to obtain `agreement_required`, `price_status`, any available USD amounts and `subscribe_url`.
3. Only when `price_status=available`, display `total_amount_usd` / optional `original_amount_usd` as the quote, together with the target parameters and `subscribe_url`; obtain explicit confirmation before creating a pre-order. `masked` means IAM hid the discounted price and `unknown` means the response did not establish one. In either case the total is absent, not zero: never invent `0`, claim it is free, or automatically run `next_step --yes`; verify the price with an authorized administrator or the console. A real zero quote requires `available` plus numeric `total_amount_usd: 0`.
4. Only after a price is available and confirmation is explicit, execute the returned `next_step` with `--yes`. It creates an unpaid pre-order and returns `payment_required`, `pre_order_numbers` and `payment_url`; team purchases also create pending seats. Hand off `payment_url` for browser payment. Never claim payment or renewal has completed, and never blindly retry an order-creation failure. The CLI does not return domestic `agreements`.

`--estimate` is a read-only online quote, not Client Preview. `plans buy/renew --dry-run` emits an offline `preview.v1` plan without prices, network, writes, or orders. Its unresolved fields are not backend validation; preview never authorizes adding `--yes`.

## Credential rotation and personal Plan access

- Personal: `plans personal rotate-apikey`; read [personal rotation](references/arkcli-plans-team-rotate-apikey.md).
- Own Agent Plan Team seat: `plans team rotate-apikey` without SeatIDs.
- Admin batch, either team product: `plans team rotate-apikey --seat-ids seat-001,seat-002`; read [team rotation](references/arkcli-plans-team-rotate-apikey.md).
- Rotation immediately invalidates old keys. Confirm the affected applications and secret destination before executing with `--yes`. Never paste plaintext returned keys into chat or logs.
- Personal Plan credential export, mutation and inference use the common agreement authorizer. If `plan_agreement_required`, direct the user to the interactive flow; do not inject headless agreement environment variables or use `--yes` to bypass it. Status lookup failures block execution.
- Personal Agent Plan keys come from the dedicated scene; team keys come from the current Running seat. Ordinary `auth apikey` cannot repair those sources. Personal Coding Plan uses the ordinary Key pool.

## Failure handling

Team purchases and renewals require confirmed eligibility before any write. `team_plan_status_unavailable` or `team_plan_not_supported` blocks order creation; do not bypass the check through Raw API or another identity.

Inspect `success_count`, `failed_count`, `success` and `failed` after batch operations, including nonzero exits. Do not retry successful items blindly. Recover authentication through [`arkcli-auth`](../arkcli-auth/SKILL.md); never switch product, identity, project, or Key to hide a failure.

## References

- [Holdings](references/arkcli-plans-get.md)
- [Purchase](references/arkcli-plans-buy.md) / [Renewal](references/arkcli-plans-renew.md)
- [Model catalog](references/arkcli-plans-model-list.md) / [Route changes](references/arkcli-plans-model-apply.md)
- [Seat listing](references/arkcli-plans-team-seat-list.md) / [Seat assignment](references/arkcli-plans-team-seat-assign.md)
- [Personal rotation](references/arkcli-plans-team-rotate-apikey.md) / [Team rotation](references/arkcli-plans-team-rotate-apikey.md)
- [Evaluation cases](references/evals.md)
