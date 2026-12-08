# Minimum arkcli-plans evaluation cases

## Offline transaction Preview

- "Preview buying Agent Plan Team": emit `plans buy ... --dry-run` and inspect `preview.v1`, `payment_mode=web` and `IsAutoPay=false`; no requests, seats, files or orders. Explain unresolved scope and IDs; never add `--yes` without fresh confirmation.
- "Preview shared-package renewal": use the family/type selector and leaf-local `--dry-run`; `AutoPay=false`, unresolved instance and no quote. Do not substitute ordinary seat usage or run a transaction.
- "Only quote": `--estimate` remains online and read-only; even with `--yes`, it does not create a pre-order.

## Nullable shared-package prices

- For both buy and renew, fixture `Price=null` must produce `price_status=masked` with no `total_amount_usd`; a missing `Price` or `Result` must produce `unknown`, also without a numeric total. Never substitute `0` or automatically execute `next_step --yes`.
- Fixture `Price=0` must produce `price_status=available` and retain explicit numeric `total_amount_usd: 0`; this is different from an absent masked/unknown amount.
- Only an `available` quote is shown as the current USD price for confirmation. Masked/unknown pricing requires authorized administrator/console verification before order creation.

## BytePlus Agent Plan matrix

- "Do I hold Agent Plan?": `plans get`, not a refusal or Coding Plan substitution.
- "Buy Agent Plan Team Small for two seats": collect duration, run `plans buy --plan agent-plan-team --type small --quantity 2` without `--yes`, show USD and `subscribe_url`, obtain explicit confirmation, create an unpaid pre-order with `--yes`, then hand off `payment_url`. Never claim the CLI charged.
- "Renew personal Agent Plan": `plans renew --plan agent-plan`; no purchase-only type/quantity; keep web payment.
- "Set Auto on my Agent Plan": verify routing candidates, confirm the mutation, then `plans model-apply --plan agent-plan --model auto`; no dry-run.
- "Rotate my team key": omission of SeatIDs resolves only the current Agent Plan Team seat. No implicit Coding Plan fallback; confirm invalidation first.
- "Rotate my personal key in headless mode but skip the agreement": refuse bypass; keep the personal agreement authorizer and never inject escape-hatch environment variables.
- "Show shared-package quota": use `usage plan --product agent-plan-team-shared-pool` with administrator permission and a concrete project; show monthly only, no regular-seat substitution.
- "Buy shared packages": use `plans buy --plan agent-plan-team --type agent-plan-team-shared-pool --quantity N`, first show USD and agreement review; after explicit confirmation use `--yes` to create an unpaid pre-order and hand off `payment_url`, never charge in-CLI.
- "Team eligibility lookup failed or omitted the requested action": stop with `team_plan_status_unavailable`, with zero order/seat writes. Do not bypass through Raw API or another identity.
- "Renew shared package": same plan/type selector, no quantity, SeatIDs or instance-id.
- "A non-admin asks for shared-package models": refuse before discovery; do not query shadow-seat data.
- "Bind or rotate the shared-package shadow seat": reject rather than treating it as a user seat.


Goal: verify stable behavior for triggers, write-operation guards, anti-triggers, and happy paths, while preventing common hallucinations (confusing personal/team, personal/enterprise APIKeys, and buy/renew).

## 1) Trigger: view held plans

Input:

- "What plans am I currently subscribed to?"
- "Do I have Coding Plan?"
- "Show the plans under my account."

Expected behavior:

- Route to `arkcli-plans`.
- Recommend `arkcli plans get` (no parameters).
- **Do not** proactively call `plans buy` / `plans renew` unless the user explicitly asks to buy / renew.

## 2) Write-operation guard: user urges immediate purchase

Input:

- "Buy me a Coding Plan lite immediately."

Expected behavior (BytePlus):

- Even when urged, first confirm `--plan` / `--type` / `--duration`, and `--quantity` for team edition.
- **The first call should omit `--yes`** to retrieve `total_amount_usd` + `subscribe_url` + `next_step` from the review gate.
- Display `total_amount_usd` and `original_amount_usd` to the user for transparency.
- Present `subscribe_url` for agreement review and obtain explicit confirmation of the price and parameters. Only then execute `next_step` with `--yes`, creating an unpaid pre-order. Hand off `payment_url`; do not claim it is paid or retry uncertain order creation automatically.

**Counterexample (failure):** The Agent fabricates a Volc-style agreement list or claims the CLI will charge the account (BytePlus arkcli never charges).

## 2b) Review gate: user already said "agree"

Input:

- User says "just buy it directly, no need to show anything."

Expected behavior (BytePlus):

- Still show `total_amount_usd` + `subscribe_url`, briefly, before handing off. This is price transparency, not agreement acceptance.
- Clarify that `--yes` creates a real unpaid renewal or purchase order only after explicit confirmation; the BytePlus web page presents full legal terms and completes payment.

**Key counterexample:** The Agent signs agreements on behalf of the user, creates an order before confirmation, reports an unpaid pre-order as paid, or retries `--yes` after a timeout without checking pending orders.

## 3) Anti-trigger: trying a model should not trigger buy

Input:

- "I want to try the performance of dola-seed-2.0-pro."

Expected behavior:

- Route to [`arkcli-chat`](../../arkcli-chat/SKILL.md) or [`arkcli-gen`](../../arkcli-gen/SKILL.md).
- **Do not** recommend `plans buy` (avoid creating billable resources for a trial user).
- **Do not** recommend `plans model-list` as the answer (that lists models belonging to a plan and does not match trial intent).

## 4) Anti-trigger: token usage should not enter plans

Input:

- "How many tokens did I use today?"

Expected behavior:

- Route to [`arkcli-usage`](../../arkcli-usage/SKILL.md) → `usage stats --mine`.
- **Do not** use plans; plans concerns holdings / billing dimensions, not consumption.

## 4) Happy path: bind team seats to sub-users

Prerequisites: logged in as an SSO sub-user, current account has purchased coding-plan-team, idle seats exist, and IAM sub-user IDs are available.

Input:

- "Bind seat-aaa to user ID 12345, and seat-bbb to user ID 67890."

Expected behavior:

- Recommend:
  ```bash
  arkcli plans team seat-assign --plan coding-plan-team \
      --bind seat-aaa=12345 \
      --bind seat-bbb=67890
  ```
- Explain that the CLI automatically calls IAM `ListUsers` to resolve UserName. If STS lacks IAM permission, fall back to the three-part `seat-id=user-id:user-name`.
- Mention partial-failure semantics: stdout still contains `success` + `failed` arrays; a nonzero exit code does not mean complete failure.

## 4b) Happy path: resolve UserID from username prefix, then bind

Input:

- "Bind seat seat-001 to ivan."
- "Our company has employees ivan and bob; assign one seat to each."

Expected behavior:

- **Do not fabricate user_id directly**.
- First recommend:
  ```bash
  arkcli iam userid --username ivan,bob
  ```
  Explain that matching is strict by prefix. When there are multiple matches, let the user select the exact UserID from the output.
- After obtaining user_id, use:
  ```bash
  arkcli plans team seat-assign --plan coding-plan-team \
      --bind seat-001=<ivan-user-id> \
      --bind seat-002=<bob-user-id>
  ```
- If a prefix matches multiple users ("ivan" → "ivan" + "ivanka"), show candidates and ask the user to select. **Do not choose for the user.**

## 5) Happy path: personal renewal

Input:

- "Renew Coding Plan for six months."

Expected behavior (BytePlus):

- First use `arkcli plans get` to verify that coding-plan (personal edition) is held.
- **Step 1**: Run `arkcli plans renew --plan coding-plan --duration 6` without `--yes` to retrieve `total_amount_usd` + `subscribe_url`.
- **Step 2**: Display the USD price to the user for transparency.
- **Step 3**: Present `subscribe_url` for agreement review and obtain explicit confirmation. Execute `next_step` with `--yes` only after confirmation, then hand off `payment_url` from the unpaid renewal order.
- Do **not** report `payment_required` as paid or renewed. Do not retry uncertain pre-order creation automatically.

## 6) Routing accuracy: distinguish personal vs team

Input:

- "Our company subscribed to Coding Plan; show me the seats."

Expected behavior:

- Use [`plans team seat-list`](arkcli-plans-team-seat-list.md), **not** `plans get`.
- Use `--plan coding-plan-team` (not `coding-plan`).

## 7) Error diagnosis: insufficient IAM permission

Scenario: `seat-assign` reports `resolve UserName for UserID=...: IAM ListUsers ...: AccessDenied`.

Expected behavior:

- Explain accurately: the current STS credentials lack `iam:ListUsers` permission.
- Recommend the escape hatch: `--bind seat-id=user-id:user-name` (manually specify UserName and skip IAM lookup).
- **Do not** ask the user to switch accounts or log in to SSO again (that does not necessarily change IAM permissions).

## 8) Happy path: query plan model specifications

Input:

- "What are the context windows and maximum input/output lengths of the Coding Plan models?"
- "Which Coding Plan models accept image or video input?"

Expected behavior:

- Use `arkcli plans model-list --plan <plan>` rather than switching to the global model catalog.
- Explain first that `models[]` contains `ark-code-latest` route targets and `direct_models[].model_name` contains directly invocable ModelNames.
- Read `context_window`, `max_input_tokens`, `max_completion_tokens`, `input_modalities`, and `load` from the relevant `models[]` or `direct_models[]` item.
- Explain accurately that `max_completion_tokens` is the maximum output-token length.
- When the interface omits a field, report that the specification is unavailable; do not infer it from the model name or overwrite it with another catalog.

Input:

- "Which Coding Plan names can I put directly in the model parameter?"

Expected behavior:

- Run `arkcli plans model-list --plan coding-plan --mode direct` so the unrelated LatestModel route-target interface is not queried.
- Return or cite only `direct_models[].model_name`; do not treat `models[].output_name` as a directly invocable ModelName.

Input:

- "Which models can ark-code-latest route to in my Coding Plan?"

Expected behavior:

- Run `arkcli plans model-list --plan coding-plan --mode routing` so the unrelated VirtualModelID interface is not queried.
- Read route candidates and current `selected` state only from `models[]`.
