# plans buy

> **Agent Plan Team shared package:** use `--plan agent-plan-team --type agent-plan-team-shared-pool --quantity N` in a concrete project with enterprise administrator permission. Quantity counts packages, not seats. Default review shows USD and `subscribe_url`; after explicit confirmation, `--yes` creates an unpaid pre-order and returns `payment_url` for browser checkout. It does not automatically charge. An already-active shared package is renewed rather than incrementally purchased.

> **Prerequisite:** Read [`../../arkcli-shared/SKILL.md`](../../arkcli-shared/SKILL.md) first to understand authentication, global parameters, and safety rules.

> **BytePlus payment flow:** `--yes` creates an unpaid pre-order with automatic payment disabled. The response includes `payment_required`, `pre_order_numbers` and `payment_url`; the user completes payment in the browser. **Do not choose for the user**: collect `--plan`, `--type`, `--duration`, and team/shared-package `--quantity`, show the quote and obtain explicit confirmation before using `--yes`.

> **🔒 Review gate (mandatory process; the Agent must comply):** Without `--yes`, this command **does not place an order** and returns price + `subscribe_url`. The Agent **must**:
> 1. Check `price_status`. Only when it is `available`, display `total_amount_usd` and optional `original_amount_usd` for price transparency. For `masked` / `unknown`, the total is absent rather than zero; do not invent `0` or automatically continue to `--yes`.
> 2. Present `subscribe_url` for agreement review and confirm the exact purchase parameters. Only after the price is available and confirmation is explicit, run the returned `next_step` with `--yes`, then hand off its `payment_url` for payment. Quote approval alone is not payment.
>
> The BytePlus subscription page handles agreement presentation and signing with the correct BytePlus legal documents on the web; the CLI does **not** return an `agreements` array (see Return value below).

## Offline Client Preview

`plans buy ... --dry-run` emits `preview.v1` without network, prices, orders, seats, or local writes. BytePlus payloads disable auto-pay; Project, eligibility and generated IDs remain unresolved. This preview is not an online quote or authorization to add `--yes`.

## Three invocation forms

| Form | Behavior | When to use |
|---|---|---|
| Neither `--yes` nor `--estimate` | **Review gate**: returns **price** (USD) + `subscribe_url` + `next_step`; internally uses EstimatePrice and **does not place an order** | Default guidance step; the Agent obtains "price + web URL" in one call |
| `--estimate` (with or without `--yes`) | **Online price inquiry**: calls EstimatePrice, returns the price, and **does not place an order** | Overlaps with the gate; retained as a convenient scripting path for "price only" |
| `--yes` without `--estimate` | Creates an unpaid pre-order; team purchases first create pending seats; returns `payment_required` and `payment_url` | Only after explicit confirmation of parameters, price and agreement review; complete payment in the browser |

> **The gate returns price status + subscribe URL together**. With `price_status=available`, read `total_amount_usd` + optional `original_amount_usd` + `subscribe_url` and show them to the user. `masked` / `unknown` means no discounted total is available; never substitute zero or automatically run `--yes`.

## Commands

```bash
# Step 1: Guidance (without --yes) — obtain the price + subscribe_url
arkcli plans buy --plan coding-plan --type lite --duration 1

# Step 2 (optional): Price inquiry
arkcli plans buy --plan coding-plan --type lite --duration 1 --estimate

# Step 3: After explicit confirmation, create an unpaid pre-order and hand off payment_url
arkcli plans buy --plan coding-plan --type lite --duration 1 --yes

# Example for a team-edition tier
arkcli plans buy --plan coding-plan-team --type pro --quantity 10 --yes
```

## Parameters

| Parameter | Required | Type | Description |
|------|------|------|------|
| `--plan` | Yes | string | `agent-plan` / `agent-plan-team` / `coding-plan` / `coding-plan-team` |
| `--type` | Yes | string | Agent Plan personal/team: `small/medium/large/max`; Coding Plan personal/team: `lite/pro` |
| `--duration` | No | int | Subscription duration (months), 1–12, default 1 |
| `--quantity` | Required for team | int | Number of seats (≥1); ignored when passed for personal edition |
| `--yes` | No | bool | Confirm creation of an unpaid pre-order; payment is completed at the returned `payment_url` |

Compatibility between `--plan` and `--type`:

| Plan family | Valid tiers |
|---|---|
| agent-plan / agent-plan-team | small, medium, large, max |
| coding-plan / coding-plan-team | lite, pro |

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
  "next_step": "arkcli plans buy --plan coding-plan --duration 1 --type lite --yes"
}
```

Amount fields are always USD on BytePlus (`total_amount_usd` / `original_amount_usd`); `total_amount_cny` / `original_amount_cny` will never appear. `price_status=available` makes the total a usable quote, including a real numeric zero. `masked` means IAM hid the discounted price and `unknown` means the response did not establish one; both omit `total_amount_usd`, so do not treat them as free or automatically create a pre-order. There is intentionally **no `agreements` array** — the BytePlus subscription page handles agreement presentation and signing on the web with the correct BytePlus legal documents.

## Return value (`--yes` / unpaid checkout)

After explicit confirmation and `--yes`, the CLI creates the unpaid order and returns:

```json
{
  "status": "payment_required",
  "plan": "coding-plan-team",
  "tier": "pro",
  "duration": 2,
  "quantity": 5,
  "seat_ids": ["seat-created"],
  "pre_order_numbers": "PRE-EXAMPLE",
  "payment_url": "<returned BytePlus checkout URL>"
}
```

`quantity` is populated for team/shared-package purchases. Ordinary team purchases create pending seats before the trade call; `seat_ids` reports those seats. A later failure does not automatically delete them.

## Failure semantics

Order creation can fail or return an incomplete response. `payment_failed` preserves surfaced order numbers and created seat IDs in its hint. Do not blindly rerun `--yes`: check the BytePlus console for pending orders and seats before retrying. Failure modes are:

- **Validation error** (e.g. `--quantity is required for team plans`): normal error, exit code = 1. Fix the arguments and retry.
- **Auth / preflight error** (missing `arkcli auth login`, etc.): normal error, exit code = 1. Log in and retry. See [`../../arkcli-shared/SKILL.md`](../../arkcli-shared/SKILL.md).
- **Payment failure on the web**: after the user opens `payment_url`, if BytePlus web rejects the payment (e.g. account not opened, real-name pending, payment method missing), the console will surface the failure and the appropriate settings page. This is out of arkcli's control.

## Common errors

| Error | Cause | Handling |
|---|---|---|
| `--plan must be one of ...` | Plan key is misspelled | Use an exact plan from the supported plan table |
| `--type %q not allowed for --plan %q` | Tier is incompatible with plan | See the table above |
| `--quantity is required for team plans` | Team quantity omitted | Add `--quantity N` |
| `--duration must be 1..12` | Out of range | Use 1–12 |

## Notes

- **No automatic charge**: the CLI creates unpaid orders with `IsAutoPay=false` (shared packages use `AutoPay=false`); payment happens on the web console.
- **Use `--estimate` for pricing scripts** if you only need a price quote and want to skip the agreement + subscribe URL machinery.
- After the user completes the purchase on the web console for a team plan, seats appear with `BillingStatus=Running` but are **not bound to sub-users**. Next use [`plans team seat-assign`](arkcli-plans-team-seat-assign.md) to assign them.
- Rerunning `plans buy --yes` can create another order and more seats. Never retry automatically after an uncertain result.

## References

- [arkcli-plans](../SKILL.md) -- Skill overview
- [`plans renew`](arkcli-plans-renew.md) -- Renew an existing plan
- [`plans get`](arkcli-plans-get.md) -- Query holdings after ordering
- [`plans team seat-assign`](arkcli-plans-team-seat-assign.md) -- Bind sub-users after a team order
- [arkcli-shared](../../arkcli-shared/SKILL.md)
