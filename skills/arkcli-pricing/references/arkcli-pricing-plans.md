# Plan subscription pricing

Read [`../../arkcli-shared/SKILL.md`](../../arkcli-shared/SKILL.md) first.

```bash
arkcli pricing plans
arkcli pricing plans --product agent-plan
arkcli pricing plans --product coding-plan
arkcli pricing plans --edition personal
arkcli pricing plans --edition enterprise
arkcli pricing plans --plan agent-plan-personal-small
arkcli pricing plans --product agent-plan --edition enterprise
```

## IDs and parameters

Agent Plan has four tiers (`small`, `medium`, `large`, `max`) in both personal and enterprise editions; Coding Plan has two (`lite`, `pro`) in each. The complete catalog has 12 entries.

- Agent Plan IDs: `agent-plan-personal-<tier>` and `agent-plan-enterprise-<tier>`.
- Coding Plan IDs: `coding-plan-personal-<tier>` and `coding-plan-enterprise-<tier>`.
- `--plan`: exact canonical ID; when supplied, uniquely determines product/edition/tier and takes precedence over other filters.
- `--product`: `agent-plan` / `coding-plan`, also accepts PascalCase `AgentPlan` / `CodingPlan`.
- `--edition`: `personal` / `enterprise`.
- Product and edition filters combine with AND. Unknown Plan IDs fail; unknown product filters return empty `items`.

`pricing models` is independent pay-as-you-go model pricing, not subscription pricing. No purchase or renewal occurs in either query.

## Output

Read `items[].plan_id`, `product`, `edition`, `tier`, `price`, `original_price`, `period`, `currency`, and optional `error`.

- BytePlus currency is `USD`; period is `monthly`.
- `price` is the current account's final backend-calculated subscription price, including discounts; `original_price` is the list price.
- Do not hardcode prices, convert domestic currency, or recalculate account discounts.
- Per-bucket or per-row failures populate `error`; successful sibling rows remain valid. Never report an errored zero price as a free subscription.

## API sources

- Personal Agent Plan: `EstimateSubscribeNewOrderPrice`, batch tiers using `ResourceType=AgentPlan` and `ResourceName=RealAgentPlanPersonal`.
- Personal Coding Plan: `EstimateSubscribePrice`, one call per tier.
- Enterprise: `EstimateAgentPlanEnterpriseNewOrderPrice`, `Scene=agent_plan_enterprise` for Agent Plan and empty/default Scene for Coding Plan.

## Evaluation cases

- "Agent Plan personal Small price": query `--plan agent-plan-personal-small`, report USD and the returned discount fields.
- "All enterprise prices": query `--edition enterprise`, expect six rows or six independently reported errors.
- "Shared-package price": use `plans buy --plan agent-plan-team --type agent-plan-team-shared-pool --quantity N --estimate` after confirming administrator/concrete-project scope. `pricing plans` remains the ordinary seat/personal tier catalog; do not substitute a seat price.
- "Buy the quoted plan": hand off to [`arkcli-plans`](../../arkcli-plans/SKILL.md), keep the web-payment review flow.
