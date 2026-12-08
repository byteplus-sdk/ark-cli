# plans renew

> **Agent Plan Team shared package:** use `--plan agent-plan-team --type agent-plan-team-shared-pool` in a concrete project with enterprise administrator permission. Omit `--seat-ids` and `--quantity`: renewal preserves the active package count. The CLI resolves the project's unique active package internally; no public `--instance-id` exists. BytePlus quotes without creating an order; after explicit confirmation, `--yes` creates an unpaid renewal pre-order and returns `payment_url`. Renewal completes only after browser payment.

> **Prerequisite:** Read [`../../arkcli-shared/SKILL.md`](../../arkcli-shared/SKILL.md) first to understand authentication, global parameters, and safety rules.

> **BytePlus payment flow:** after explicit confirmation, `--yes` creates an unpaid renewal pre-order with automatic payment disabled. It returns `payment_required`, `pre_order_numbers` and `payment_url`; renewal completes only after browser payment.

> **Review gate:** without `--yes`, no renewal order is created. Show USD prices, tier, duration, selected seats/project and `subscribe_url` for agreement review. Obtain explicit confirmation before executing `next_step` with `--yes`; then hand off `payment_url`. The CLI does not return a domestic `agreements` array.


## Offline Client Preview

`plans renew ... --dry-run` emits `preview.v1` without network, prices, orders or local writes. BytePlus payloads disable auto-pay; subscription and shared-package IDs remain unresolved. It does not prove eligibility or authorize `--yes`.

## Three invocation forms

Same as `plans buy`:

| Form | Behavior |
|---|---|
| Neither `--yes` nor `--estimate` | Review gate: returns **price** (USD) + `subscribe_url` + `next_step`; internally uses EstimatePrice (IsRenew=true / Scene=RENEW) and does not place an order |
| `--estimate` | Online quote (scripting path for "price only") |
| `--yes` without `--estimate` | Creates an unpaid renewal pre-order and returns `payment_url`; payment is not completed automatically |

> The gate response **resolves and fills the tier**: personal from `ListSubscribeTrade.InfoList[0].BizInfo`; team from `ListSeatInfos` using SeatIDs[0]. The `echo.tier` field lets the Agent confirm with the user, "Do you still want to renew this tier?"

## Commands

```bash
# Step 1: Guidance — obtain price + subscribe_url
arkcli plans renew --plan coding-plan
arkcli plans renew --plan coding-plan-team --duration 3 --seat-ids seat-001,seat-002

# Step 2: Price inquiry (optional)
arkcli plans renew --plan coding-plan --duration 6 --estimate

# Step 3: After explicit confirmation, create an unpaid renewal pre-order and hand off payment_url
arkcli plans renew --plan coding-plan --yes
arkcli plans renew --plan coding-plan --duration 6 --yes
arkcli plans renew --plan coding-plan-team --duration 3 --seat-ids seat-001,seat-002 --yes
arkcli plans renew --plan coding-plan-team --seat-ids seat-aaa --yes
```

## Parameters

| Parameter | Required | Type | Description |
|------|------|------|------|
| `--plan` | Yes | string | `agent-plan` / `agent-plan-team` / `coding-plan` / `coding-plan-team` |
| `--duration` | No | int | Renewal duration (months), 1–12, default 1 |
| `--seat-ids` | Required for team | string | Comma-separated seat IDs to renew (personal edition **does not allow** this argument) |
| `--yes` | No | bool | Confirm creation of an unpaid renewal pre-order; complete payment at `payment_url` |

> **Key difference**: Unlike `plans buy`, `renew` does not need `--type`; renewal keeps the original tier. It also does not need `--quantity`; the quantity is determined by the number of `--seat-ids`.

## Return value (review gate, default form)

When neither `--yes` nor `--estimate` is passed:

```json
{
  "status": "agreement_required",
  "plan": "coding-plan",
  "tier": "lite",
  "duration": 1,
  "echo": {"plan": "coding-plan", "tier": "lite", "duration": 1},
  "price_status": "available",
  "total_amount_usd": 10,
  "original_amount_usd": 10,
  "subscribe_url": "https://console.byteplus.com/ark/region:ark+ap-southeast-1/subscription/coding-plan",
  "confirm_text": "After explicit confirmation, --yes creates an unpaid pre-order without automatic charging...",
  "next_step": "arkcli plans renew --plan coding-plan --duration 1 --yes"
}
```

`tier` / `echo.tier`: the current tier resolved from the existing subscription / seat. The Agent uses it to confirm the renewal tier with the user.

For team edition, `echo.seat_ids` lists the seat IDs being renewed and the payload's top-level `seat_ids` mirrors them; the `subscribe_url` points to `/subscription/coding-plan-enterprise`.

Amount fields are always USD on BytePlus; `total_amount_cny` / `original_amount_cny` will never appear. Only `price_status=available` makes `total_amount_usd` a usable renewal quote. `masked` / `unknown` omits the total and must not be converted to zero or used for an automatic `--yes` retry; a real zero quote remains present with `available`. There is intentionally **no `agreements` array**.

## Return value (`--yes` / unpaid checkout)

After explicit confirmation and `--yes`, the CLI invokes the renewal API with automatic payment disabled:

```json
{
  "status": "payment_required",
  "plan": "coding-plan-team",
  "duration": 3,
  "seat_ids": ["seat-001", "seat-002"],
  "pre_order_numbers": "PRE-RENEW-EXAMPLE",
  "payment_url": "<returned BytePlus checkout URL>"
}
```

`seat_ids` is populated only for team plans.

## Failure semantics

A renewal API failure or missing pre-order number must not be reported as successful payment. `payment_failed` preserves surfaced order/seat information in its hint. Check the BytePlus console before retrying an uncertain result. Failure modes are:

- **Validation error** (e.g. `--seat-ids is required for team plans`): normal error, exit code = 1. Fix the arguments and retry.
- **Auth / preflight error**: normal error, exit code = 1. Log in and retry. See [`../../arkcli-shared/SKILL.md`](../../arkcli-shared/SKILL.md).
- **Renewal failure on the web**: after the user opens `payment_url`, if the BytePlus web console rejects the renewal, the console will surface the failure. This is out of arkcli's control.

## Common errors

| Error | Cause | Handling |
|---|---|---|
| `--plan must be one of ...` | Plan key is misspelled | Use an exact plan from the supported plan table |
| `--seat-ids is required for team plans` | Team seat IDs omitted | List the seat IDs to renew |
| `--seat-ids only applies to team plans` | Passed for personal edition | Remove `--seat-ids`; personal edition does not need it |
| `--seat-ids must contain at least one non-empty seat ID` | Empty string / commas only | Check the input |
| `--duration must be 1..12` | Out of range | Use 1–12 |

## Notes

- **No automatic payment**: the CLI invokes the renewal trade with `IsAutoPay=false` (shared packages use `AutoPay=false`); completion requires browser payment.
- Team `--seat-ids` are not deduplicated; duplicate IDs are resolved by the server using the final entry.
- Personal renewal **does not require querying InstanceID first**; the agreement-gate path automatically resolves it with `ListSubscribeTrade` for pricing/tier resolution. The user only needs `--plan`.
- Renewal duration is not constrained by existing expiration-time accumulation; `--duration` 1–12 is the per-call limit.
- Rerunning `plans renew --yes` can create another renewal order. Do not retry automatically after an uncertain result.

## References

- [arkcli-plans](../SKILL.md) -- Skill overview
- [`plans buy`](arkcli-plans-buy.md) -- Same unpaid-preorder and checkout semantics
- [`plans get`](arkcli-plans-get.md) -- View expiration time after renewal
- [`plans team seat-list`](arkcli-plans-team-seat-list.md) -- List renewable team seats
- [arkcli-shared](../../arkcli-shared/SKILL.md)
