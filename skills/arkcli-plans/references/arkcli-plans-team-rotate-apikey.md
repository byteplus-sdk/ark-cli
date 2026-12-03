# Personal and team API-key rotation

Read [`../SKILL.md`](../SKILL.md) and [`../../arkcli-shared/SKILL.md`](../../arkcli-shared/SKILL.md) first.

## Scope

- `arkcli plans personal rotate-apikey`: rotate the personal Agent Plan dedicated Key. It does not apply to personal Coding Plan.
- `arkcli plans team rotate-apikey`: omit `--seat-ids` to resolve and rotate the current identity's Agent Plan Team seat.
- `arkcli plans team rotate-apikey --seat-ids seat-001,seat-002`: admin batch rotation for Agent Plan Team or Coding Plan Team; the backend determines the product from SeatIDs.

A missing own Agent Plan Team seat is an error; the CLI does not silently rotate a Coding Plan Team or another user's seat.

## Safe execution

1. Identify applications affected by invalidating the old keys and prepare an approved secret destination.
2. Verify admin targets with `plans team seat-list --plan <agent-plan-team|coding-plan-team>`.
3. Warn that rotation immediately invalidates old keys and obtain explicit confirmation.
4. Execute the selected command with `--yes` only after that confirmation. Neither rotation command supports `--dry-run`.

Personal rotation also checks the personal Plan usage agreement before mutation. `plan_agreement_required` requires a human interactive agreement flow; `--yes` does not bypass headless agreement authorization. Authentication or agreement lookup failure must not be worked around with a different Key or product.

## Results

Personal success includes `status`, `key_id`, and plaintext `api_key`. Team success includes `success_count`, `failed_count`, `success`, and `failed`; inspect both arrays even on a nonzero exit and do not retry successful rows blindly.

Never paste or log plaintext keys in chat. Send replacement keys only to the approved secret destination and report masked suffixes, SeatIDs, counts and failure reasons. Refresh the affected profile after successful rotation:

```bash
arkcli profile apikey refresh --profile <profile-name>
```

Refresh can write the local inventory/default Key. Explain that effect before running it. Ordinary `auth apikey` cannot repair personal Agent Plan or team-seat keys.
