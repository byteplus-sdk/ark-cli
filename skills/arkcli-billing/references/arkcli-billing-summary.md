# billing summary

> **Prerequisite**: Read [`../../arkcli-shared/SKILL.md`](../../arkcli-shared/SKILL.md) first (authentication / global parameters).

> **`billing summary` vs `billing list`**: use `billing summary` for **total amount / monthly cost / per-product totals** (one execution returns the complete payable total; stdout returns no raw items). Keep using [`billing list`](arkcli-billing-list.md) for **raw details / row-by-row reconciliation / export** or explicit `--limit/--offset` sampling.

## Commands

```bash
# Single-month total (most common)
arkcli billing summary --start 2026-11 --format json

# Multi-month total (closed interval, up to 24 months)
arkcli billing summary --start 2026-10 --end 2026-11

# Narrow the query scope (output is still aggregated by period x product x currency, not per resource)
arkcli billing summary --start 2026-11 --product ModelArk_subscription
arkcli billing summary --start 2026-11 --endpoint ep-...
arkcli billing summary --start 2026-11 --apikey ark-...
# --split-dim only changes the upstream scan slicing; groups are never split per EP / API key
arkcli billing summary --start 2026-11 --split-dim apikey

# My attribution (same semantics as billing list)
arkcli billing summary --start 2026-11 --mine --mine-by=apikey
arkcli billing summary --start 2026-11 --mine --mine-by=endpoint

# Optional hard budget (unset by default: stream to completion)
arkcli billing summary --start 2026-11 --max-rows 600000
```

`billing summary` shares the query plan, product allowlist, fan-out, 5 QPS limit and flow-control retry with `billing list`; only the page consumer differs: `list` keeps raw items, `summary` accumulates decimals page by page and drops the details immediately.

## Parameters

| Parameter | Required |Description|
|------|---|------|
| `--start` | **Yes** | A single billing period `YYYY-MM` (within the past 24 months) |
| `--end` | No| Range endpoint `YYYY-MM` (closed interval, omitted = single month, up to 24 months) |
| `--day` | No| Billing date `YYYY-MM-DD`, **only `--interval=day\|detail` takes effect**, incompatible with `--end` |
| `--interval` | No| `month` (default) / `day` / `detail` |
| `--endpoint` / `--apikey` / `--apikey-sid` | No| Single-value scope, mutually exclusive among the three options; `--apikey ark-*` is automatically reverse-looked up into a SID |
| `--split-dim` | No| Account-dimension slicing: `apikey` only in BytePlus; explicit scope implies its dimension and must match or be omitted |
| `--product` | No| BytePlus product code (repeatable); subscriptions = `ModelArk_subscription` (excluded from the default) |
| `--project` | No| Project ID (repeatable); defaults to the profile ProjectName when unset, `--project=` clears it |
| `--instance-no` | No| Billing instance ID |
| `--bill-category` | No| Bill category (repeatable) |
| `--billing-mode` | No| `1` subscription / `2` pay-as-you-go / `3` contract / `4` fulfillment |
| `--ignore-zero` | No| Skip rows with discounted price = 0 |
| `--mine` | No| Limit to bills for resources under the current IAM sub-user; mutually exclusive with `--endpoint` / `--apikey` / `--apikey-sid` / `--split-dim` |
| `--mine-by` | No| `endpoint` (default, infra ownership) / `apikey` (cost causation); the two views cannot be added together |
| `--max-rows` | No| Optional hard scan row budget, unset by default (stream to completion); when set, exceeding it fails the command. The per-fan-out default safety cap is 10,000 pages and is raised with an explicit larger `--max-rows` |

**`--limit` / `--offset` / `--output` are not provided**: summary does not allow explicit sampling and does not need detail files.

## Output contract (`billing.summary.v1`)

```json
{
  "schema": "billing.summary.v1",
  "start": "2026-11",
  "end": "2026-11",
  "complete": true,
  "totals": [
    {
      "currency": "USD",
      "payable_amount": "123.45000001",
      "original_amount": "130.00000000",
      "preferential_amount": "6.54999999"
    }
  ],
  "groups": [
    {
      "bill_period": "2026-11",
      "product": "ark_bd",
      "currency": "USD",
      "payable_amount": "123.45000001"
    }
  ],
  "stats": {
    "total_records": 102592,
    "rows_scanned": 102592,
    "pages": 342,
    "fanouts": 1,
    "retries": 0
  }
}
```

| Field | Meaning |
|---|---|
| `schema` | Fixed `billing.summary.v1` |
| `start` / `end` | Actual queried closed billing period (identical for a single month) |
| `complete` | `true` only when every page, amount parse, count check and budget passes |
| `totals[]` | Payable total / original amount / preferential amount per currency; multi-currency values are never converted or summed; missing currency goes to `UNKNOWN` |
| `groups[]` | Payable amount grouped only by `bill_period x product x currency`, stably ordered; it does not include `SplitItemID` and cannot answer "how much did each EP / each API key cost". For per-EP / per-key attribution use [`billing list`](arkcli-billing-list.md) `--split-dim apikey` (BytePlus) and aggregate per resource client-side |
| `stats.total_records` | Sum of server Totals; the string `"unknown"` when any fan-out did not return Total (not a business number) |
| `stats.rows_scanned` | Actual processed row count |
| `stats.pages` | Successful business pages (retries are not double-counted) |
| `stats.fanouts` | Fan-out count from the query plan |
| `stats.retries` | Flow-control retry count |

The output never contains `items`, API key secrets, full credentials or raw large fields.

## Amount and completeness rules

- Primary metric is `PayableAmount`; `OriginalBillAmount` and `PreferentialAmount` are accumulated independently, never derived by subtraction.
- Amounts use arbitrary-precision decimal accumulation, never float64; high precision, exponent notation, negative refunds and multiple currencies are supported.
- Missing or invalid `PayableAmount` fails closed, never treated as zero; missing `OriginalBillAmount` / `PreferentialAmount` is not fabricated, and non-empty invalid values also fail.
- Negative refunds participate directly in accumulation; a complete empty period emits an explicit zero (`totals` with `UNKNOWN` currency and `"0"`), distinct from a failed query.
- Missing currency goes to `UNKNOWN`, never merged into CNY or USD.

## Failure semantics (`complete=false`)

When any page fails, a fan-out fails, an amount is invalid, `Total` disagrees with scanned rows, the context is canceled, the budget is exceeded or the page cap is reached, the command exits non-zero with a structured error containing `complete=false`, the failure reason and scanned stats, and **no `payable_amount` field**. In that case:

1. Report the failed scope and reason (billing period / resource / fan-out, stage, scanned stats).
2. Do not patch a total from truncated `billing list` items, and do not treat the cumulative value in stderr progress as the total.
3. Narrow the billing period or query scope based on the failure reason; if you explicitly set `--max-rows`, pass a larger value after confirming.
4. Do not change the billing period, Project, identity or attribution to patch the number.

## Progress and timeouts

- stderr prints the billing period, scanned / Total, pages, fan-out progress and retries at most once every 5 seconds or every 10 pages (whichever comes first); stdout only contains the final structured result.
- A large bill (for example 102,592 rows / 342 pages) takes at least ~69 seconds at a steady 5 QPS, longer with retries and scheduling; 371,345 rows / 1,238 pages takes at least ~248 seconds. Make sure the host timeout is sufficient instead of re-running mid-scan.
- By default there is no global row budget: summary streams to completion while keeping only aggregated state; the per-fan-out default safety cap is 10,000 pages. `--max-rows` is an optional hard budget, not a finance rule; when an explicit budget is exceeded, first confirm whether to raise it and continue the complete summary, without presenting the four `billing list` technical choices.

## Common errors

| Error | Handling |
|------|------|
| `--start is required` / `must be YYYY-MM` | Add or correct to `--start 2026-11` (within the past 24 months) |
| `--end ... must be >= --start` / `range exceeds 24 months` | Adjust the range |
| `--day ... incompatible with --start/--end range` / `requires --interval=day or detail` | Use a single month and a day in that same month, or remove `--day` |
| `--endpoint, --apikey, --apikey-sid are mutually exclusive` | Choose one of the three |
| `account-wide --split-dim endpoint is not supported` | Use `--endpoint <id>` for one Endpoint |
| `billing summary incomplete: ...` | Follow the failure reason; never report a partial total; if you explicitly set `--max-rows`, raise it if needed |
| `not logged in` / SSO expired | `arkcli auth login` |

## References

- [arkcli-billing](../SKILL.md) - billing skill overview
- [billing list](arkcli-billing-list.md) - raw detail query, pagination and the four-choice soft-truncation flow
- [arkcli-shared](../../arkcli-shared/SKILL.md) - Authentication and global parameters
