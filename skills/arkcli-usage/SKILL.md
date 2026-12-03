---
name: arkcli-usage
version: 1.3.3
description: "Query BytePlus inference Token/request usage, Agent Plan or Coding Plan personal/team quotas, Agent Plan model usage details, free quota, media capacity, and per-seat usage. Use for consumption, AFP, remaining quotas, reset dates and trends. Seat assignment belongs to arkcli-plans, prices to arkcli-pricing and settled bills to arkcli-billing. Shared-package monthly AFP and model details require administrator permission and a concrete project; dedicated TTS/ASR usage queries are unsupported."
metadata:
  requires:
    bins: ["arkcli"]
  cliHelp: "arkcli usage --help"
---

# BytePlus usage

Read [`../arkcli-shared/SKILL.md`](../arkcli-shared/SKILL.md) first and the applicable reference before querying.

## Choose the metric and scope

| Question | Command | Contract |
|---|---|---|
| Platform Tokens/requests | `usage stats --start <YYYY-MM-DD> --mine` | 5-30 minute aggregation delay, not real-time budget monitoring |
| Current Plan quota / AFP / reset | `usage plan --product <plan>` | Agent Plan or Coding Plan, personal/team |
| Shared-package AFP | `usage plan --product agent-plan-team-shared-pool` | Monthly only; administrator and concrete project required |
| Plan model consumption by time | `usage plan-details --product agent-plan|agent-plan-team --start <YYYY-MM-DD>` | Day/Hour, range at most 31 days, history at most six months |
| Free inference quota | `usage balance --type free-quota` | Not subscription AFP |
| Media capacity | `usage balance --type media-asset` | Not Plan quota |
| Concise Plan balance | `usage balance --type plan --product <plan>` | Same source as `usage plan` |
| Admin per-seat consumption | `usage seats --product agent-plan-team|coding-plan-team --with-usage` | Requires admin permission; not seat assignment |

Regular Plan products are `agent-plan`, `agent-plan-team`, `coding-plan`, and `coding-plan-team`; shared-package queries use `agent-plan-team-shared-pool`. Without `--product`, discovery includes authorized shared-package data only in a concrete project. `--all` does not bypass visibility and cannot be combined with `--product`.

Agent Plan returns AFP windows with used/total/percent/reset; Coding Plan returns percentages and does not support `plan-details`. Do not sum AFP, percentage and Tokens or substitute platform stats for missing Plan details.

For team `usage plan`, omitted `--seat` resolves the current identity's seat; admins can specify one SeatID. For `plan-details`, repeat `--seat` for explicit team IDs or use `--all-seats` for the admin view. Keep the exact scope the user requested.

## Identity and results

Reuse established identity context. If a missing summary is needed, use `arkcli auth whoami --format json`. Do not run `profile show/list/keys list` for ordinary admission; they can synchronize keys and write back local key inventory/default state. Never switch account, product, project or Key to fill a missing result.

For personal Platform usage, retain `--mine` even with grouping. If endpoint-based `--mine` returns `data_count=0`, retry with `--mine --mine-by=apikey`, never an account-wide query. Require explicit `--start`, disclose inferred dates, and split long ranges instead of silently shortening them.

Distinguish errors, empty records, unsubscribed rows and nonempty zero totals. Per-bucket `error` does not invalidate successful sibling rows. Report metric, identity/scope, date range and freshness. Per-request inference `.usage` is the source for immediate request-level accounting.

## Boundaries

- Shared-package quota uses `usage plan --product agent-plan-team-shared-pool` or `usage balance --type plan --product agent-plan-team-shared-pool`. It resolves only the current project's shared-package configuration and presents monthly AFP. Non-admin automatic discovery omits the row; explicit unauthorized requests fail. Do not pass normal SeatIDs or substitute regular seat figures.
- Shared-package model details use `usage plan-details --product agent-plan-team-shared-pool --start <date>` without SeatIDs. The current project and administrator visibility determine the target; not `--all-seats`.
- Dedicated TTS/ASR usage is unsupported; do not use an unrelated model or platform bucket as a proxy.
- Prices: [`arkcli-pricing`](../arkcli-pricing/SKILL.md).
- Settled money/bills: [`arkcli-billing`](../arkcli-billing/SKILL.md), not AFP quota.
- Seat listing/assignment/bindings: [`arkcli-plans`](../arkcli-plans/SKILL.md).
- Usage queries do not register `--dry-run`; execute the read-only command with the agreed filters.

## References

- [Platform stats](references/arkcli-usage-stats.md)
- [Plan quotas and details](references/arkcli-usage-plan.md)
- [Balances](references/arkcli-usage-balance.md)
- [Per-seat usage](references/arkcli-usage-seats.md)
