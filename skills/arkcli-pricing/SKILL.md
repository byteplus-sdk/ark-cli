---
name: arkcli-pricing
version: 1.0.0
description: "Query BytePlus ModelArk foundation-model settlement prices, current-account discounts, free quotas and Agent Plan / Coding Plan personal or enterprise subscription prices. Use for model unit prices, monthly Plan prices, discounted prices and fine-tuning rates. Route actual consumption to arkcli-usage and settled bills to arkcli-billing. Dedicated TTS/ASR pricing is unsupported; shared-package quotes use plans buy/renew --estimate rather than pricing plans."
metadata:
  requires:
    bins: ["arkcli"]
  cliHelp: "arkcli pricing --help"
---

# BytePlus pricing

Read [`../arkcli-shared/SKILL.md`](../arkcli-shared/SKILL.md) first and the corresponding reference before querying.

## Select the pricing domain

| Intent | Command |
|---|---|
| Foundation-model token/image/video price | `pricing models --model <model>` |
| Model category price comparison | `pricing models --modality <enum>` |
| Fine-tuning or custom-model inference rate | `pricing models --model <base-model-or-cm-id>` |
| Agent Plan monthly prices | `pricing plans --product agent-plan` |
| Coding Plan monthly prices | `pricing plans --product coding-plan` |
| One Plan tier | `pricing plans --plan agent-plan-personal-small` |
| Enterprise subscription catalog | `pricing plans --edition enterprise` |
| Current-account free inference quota/discount | `pricing models` |

Plan IDs use `agent-plan-personal-<tier>` / `agent-plan-enterprise-<tier>` (small/medium/large/max) and `coding-plan-personal-<tier>` / `coding-plan-enterprise-<tier>` (lite/pro). The full catalog has 12 entries; do not return a Coding Plan price as an Agent Plan quote.

Neither price query purchases or renews a subscription. For a purchase request, hand off to [`arkcli-plans`](../arkcli-plans/SKILL.md) and keep the BytePlus review/web-payment flow.

## Read the returned amounts

`price` / `Price` is the backend-calculated final price including current-account discounts; `original_price` / `OriginalPrice` is the list price. Do not calculate discounts or convert domestic prices into USD. Plan prices return `currency=USD`, `period=monthly`.

A Plan row's `error` invalidates that row's price, not successful siblings. Never describe an errored zero value as free. Unknown Plan IDs fail; unknown product filters can return empty `items`.

## Model ChargeItems

A foundation-model row includes rates for base inference, training and inference of fine-tuned derivatives. For `cm-*`, the CLI resolves the base model and returns `resolved_custom_model`; select the relevant rate rather than querying an unrelated model.

| Usage | ChargeItem.Type |
|---|---|
| Text inference | InferencePrompt / InferenceCompletion |
| Batch inference | BatchInferencePrompt / BatchInferenceCompletion |
| Context cache | ContextSessionHit / ContextSessionStorage |
| Fine-tuning | Finetune / LoraFinetune |
| Fine-tuned inference | FinetuneInference* / FinetuneI2I* |
| Image generation | T2ICompletion / I2ICompletion |
| Video generation | T2VCompletion / I2VCompletion / V2VCompletion and resolution variants |

`FoundationModelDomain` uses `LLM`, `ComputerVision`, `Audio`, `Embedding`, `Router`. Map image/video to `ComputerVision`; explain that this broad category can return both. Dedicated TTS/ASR prices are unsupported in this CLI workflow: do not query a generic Audio row as a proxy.

## Boundaries and recovery

- Rate limits and model capabilities: [`arkcli-models`](../arkcli-models/SKILL.md), not price queries.
- Actual Tokens/AFP: [`arkcli-usage`](../arkcli-usage/SKILL.md).
- Settled bills: [`arkcli-billing`](../arkcli-billing/SKILL.md).
- Authentication: [`arkcli-auth`](../arkcli-auth/SKILL.md); do not switch account/project/product to fill missing prices.
- Shared-package quotes: use `plans buy/renew --plan agent-plan-team --type agent-plan-team-shared-pool --estimate` with the required purchase quantity or current package scope. `pricing plans` does not return shared-package tiers; never substitute a seat price.
- Read-only pricing commands do not register `--dry-run`.

## References

- [Model pricing, discounts and customization mapping](references/arkcli-pricing-models.md)
- [Plan IDs, filters, USD amounts and evaluation cases](references/arkcli-pricing-plans.md)
