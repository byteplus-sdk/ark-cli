---
name: arkcli-resources
version: 1.1.2
description: "arkcli resources saved inventory and real-time control-plane queries: list resources and resolve an Endpoint into its authoritative bound model identity, base-model lineage, capabilities, workflows, and Region. List and resolve are read-only; sync refreshes local inventory."
metadata:
  requires:
    bins: ["arkcli"]
  cliHelp: "arkcli resources --help"
---

# arkcli resources

**CRITICAL — Before starting, you MUST use the Read tool to read [`../arkcli-shared/SKILL.md`](../arkcli-shared/SKILL.md), which contains authentication gates, configuration troubleshooting, and command selection order.**

## Usage principles

- `resources list` and `resources resolve` are strictly read-only. `resources sync` writes local inventory and seeds missing defaults, not cloud resources. Even when a create intent appears in the context of a resources list, first load [`../arkcli-deploy/SKILL.md`](../arkcli-deploy/SKILL.md); this Skill must not create, update, or delete resources.
- Keep an ordinary product intent such as "deploy this model and give me an Endpoint" on `arkcli +deploy`. `arkcli +deploy ... --dry-run` builds an offline conditional plan (no network and no writes; its `unresolved` items need live state, and the preview does not replace confirmation). arkcli-deploy runs that command: this Skill **must not run `arkcli +deploy --dry-run` itself**, and you must not silently downgrade the product workflow to raw CRUD just to obtain a preview.
- After handing off to the Deploy Skill, perform only read-only checks, then restate the model, name, Region, configuration, and billing impact. Until the user gives a fresh explicit confirmation in the current turn, **you must not execute the real** `arkcli +deploy`. Never add `--yes`, pipe `echo Y`, or set `ARKCLI_ALLOW_HEADLESS_ACTIVATION` on the user's behalf.
- Only when the user explicitly asks for raw CRUD, an exact CreateEndpoint request, or a CI/script preview should you route to [`../arkcli-infer-endpoint/SKILL.md`](../arkcli-infer-endpoint/SKILL.md) and use the leaf command `arkcli infer endpoint create ... --dry-run`. A real execution still requires a new confirmation after the preview.
- `arkcli resources list` is a read-only, real-time control-plane query. Without `--saved` it queries the upstream service. For ordinary requests to show available resources, read the saved inventory first and report its timestamp.
- It is a discovery list, filtered by project, creator, and modality where applicable. An empty list or a missing current default does not prove that an Endpoint is absent or unusable.
- For a read-only identity/default-resource check with no exact resource ID and an empty list, report the confirmed facts and missing information, then stop. Do not fall back to `profile show/list/keys list` to fill gaps. An empty list does not authorize configuration repair or key synchronization.
- `invocable` and `required_overrides` describe Profile/resource compatibility; `invocable=true` does not prove that the API key is usable, unexpired, authorized, or has remaining quota. Confirm credential context separately and respect the actual data-plane result.
- `arkcli resources resolve <ep-id>` checks `endpoint_model_type` before interpreting model references. For a Custom Model Endpoint, `model_id` and `custom_model_id` remain the bound `cm-...` identity; `base_model_*` is lineage and capability metadata only.
- Dispatch follows profile.Type: platform → `ListEndpoints`; coding-plan text → `ListCodingPlanVirtualModelID` with the profile's `Edition + PlanTier (BizInfo)`.
- `coding-plan-team` uses its team-seat key for plan text models. Image/video discovery uses the platform Endpoint pool, but invocation requires a compatible pay-as-you-go API key; a visible Endpoint does not make the seat key compatible.
- Sync seeds missing defaults but never replaces an existing choice. When the user wants to change a default, use `profile set-default` from [`../arkcli-profile/SKILL.md`](../arkcli-profile/SKILL.md).
- `--profile X` genuinely switches identity (P0-A correction): the control-plane request uses X's token / UserID, rather than making the request as active=A and merely displaying B's resources.

## Saved resources and model versions

After successful BytePlus SSO (including cross-device completion) or native AK/SK login, an inventory worker refreshes existing profiles in the same subject, environment, region and project scope. `arkcli resources sync` explicitly refreshes this local catalog. The worker does not export, rotate or select credentials or discover additional subscriptions.

Use `arkcli resources list --saved --modality all --profile <profile>` for the local snapshot; `source=saved_defaults` is a fallback preference, not a complete inventory. The live output filters are `text`, `image`, `video`, `audio` and `3d`. They describe model **outputs**, not accepted inputs, plan eligibility or generation command support. Do not invoke `+gen --modality 3d` on BytePlus just because an endpoint was discovered.

Add `--include-models` to `--saved` only when version capabilities matter. Match both ID and version in `model_versions`. For custom endpoints match base ID/version for lineage capabilities only. Unresolved aliases and missing fields remain unknown. Both views omit `supported_params`; use version- and task-specific BytePlus documentation or the independent model contract for exact parameters. `synced_at` is not evidence that the endpoint, Key or quota is currently usable. Never substitute a sibling profile or change billing implicitly.

## Applicable scenarios

- The user asks which endpoints / models are available under the current profile.
- The user gets `<id> is not in the available list` when running `profile set-default`; return here to view the actual available IDs.
- The user gets `InvalidEndpointOrModel.NotFound` when running `+chat / +gen --model`; return here to confirm that the ID is visible under the active profile.
- The user switched profiles and wants to know how the resources available under the new profile differ from the old profile.
- The user supplies an `ep-...` ID and needs its authoritative model binding, workflow, generation modality, or Region.

## Anti-trigger signals

- The user wants to **find a model** / **choose a model** / asks "which model is strongest / offers the best value" → route to [`../arkcli-models/SKILL.md`](../arkcli-models/SKILL.md) (with enrichment + weighted ranking).
- The user wants to **create an endpoint** → route to [`../arkcli-deploy/SKILL.md`](../arkcli-deploy/SKILL.md) (`arkcli +deploy`); only inspect, restate, and request confirmation in this turn.
- The user explicitly asks for a **raw CreateEndpoint / CI / exact request preview** → route to [`../arkcli-infer-endpoint/SKILL.md`](../arkcli-infer-endpoint/SKILL.md) and use `infer endpoint create --dry-run`.
- The user wants to **manage an endpoint** (start / stop / get / update / detailed list) → route to [`../arkcli-infer-endpoint/SKILL.md`](../arkcli-infer-endpoint/SKILL.md).

## Difference between resources and models

| Dimension | `arkcli resources list` | `arkcli models ...` |
|------|------------------------|----------------------|
| Scope | Resource discovery and compatibility under the current profile | Full-platform foundation model catalog |
| Output | Endpoint ID (`ep-xxx`) or plan model name | All foundation_model fields + ArkModels enrichment |
| Dispatch | Switches endpoint / plan / coding APIs by profile.type | General ListFoundationModel |
| Cache | None | Cache scoped by profile/region/project |
| Primary purpose | Discover candidates and check Profile/resource compatibility | Find models, compare models, and verify capabilities |

In short, `resources list` discovers resources and compatibility under the current profile; `models` describes the platform catalog. Neither proves a successful data-plane invocation.

## Agent quick execution order

1. If the user supplies an `ep-...` ID → `arkcli resources resolve <ep-id> --format json`; inspect `endpoint_model_type` and `model_id` before workflow fields.
2. If the current profile is uncertain → `arkcli auth whoami --format json` (inspect `profile.name` and `profile.type`). Do not use `profile show/list` as routine read-only admission: they may reconcile and update the local key inventory. Missing identity fields require diagnosis, not an assumed profile.
3. Text resources → `arkcli resources list --modality text --format json`.
4. Image / video resources → `arkcli resources list --modality image --format json` / `--modality video`.
5. Compare multiple profiles → run `--profile A --modality text` and `--profile B --modality text` separately.
6. In the output, `is_default: true` marks the current profile's default. To switch the default, use `arkcli profile set-default`.
7. If the user-selected or current default Endpoint is absent from discovery, resolve that same Endpoint under the same identity. Check its Region, Running status, intended workflow/API/modalities, and resolution warnings; separately verify the Profile/key lane. Do not bypass an explicit incompatible entry or required override. You must not create an Endpoint merely because a discovery list is empty, or silently change the model, Profile, or default.

## Command overview

| Command | Description |
|------|------|
| `arkcli resources list` | List available resource IDs for the specified modality under the current or specified profile (real-time). |
| `arkcli resources resolve <endpoint-id>` | Resolve the Endpoint's authoritative bound identity, base-model lineage, candidate workflows, generation modality, and Region. |

For the saved JSON contract, see [`references/arkcli-resources-list.md`](references/arkcli-resources-list.md); offline acceptance cases are in [`references/evals.md`](references/evals.md).

## Output format

```json
{
  "profile": "platform_ap-southeast-1_default",
  "type": "platform",
  "modality": "text",
  "items": [
    {"id": "ep-20260424-aaaaa"},
    {"id": "ep-20260424-bbbbb", "is_default": true},
    {"id": "ep-20260424-ccccc"}
  ],
  "current_default": "ep-20260424-bbbbb",
  "item_count": 3
}
```

`is_default` appears only when `items[].id == current_default`. If the default is an empty string, no item has `is_default`.

## Endpoint resolution contract

- `endpoint_model_type="CustomModel"`: `model_id == custom_model_id == "cm-..."`. Read `base_model_*` only as lineage and the source of capability metadata; never replace the actual binding with `base_model_id`.
- `endpoint_model_type="FoundationModel"`: `model_id` keeps the existing foundation-model meaning.
- Read `supported_workflows`, `generation_modality`, and `requires_user_intent` to route the next task.
- A non-empty `resolution_warnings` is fail-soft output. Do not guess a binding from ambiguous Custom Model and Foundation Model references.

## Common errors

- Under a coding-plan profile, image/video discovery uses the platform Endpoint pool. Check the pay-as-you-go key requirement before invoking an Endpoint. An empty list requires scope/permission diagnosis and exact resolution of a known target; creation is a separate user intent owned by Deploy Skill.
- `plan profile is missing an active profile name` / `load plan tier ...` → The Coding Plan profile has no persisted tier for `BizInfo`. Inspect it with `arkcli profile show`, then refresh or recreate it through the Profile Skill; do not issue an unscoped model-list request.
- `ListEndpoints: NotLogin / Unauthorized` → Login state/STS expired, or profile X supplied through `--profile X` has no token in the identity store; run `auth login` first.
- `unsupported profile type "X" for resources list` → inspect the effective context with `auth whoami`, then route to Config/Profile Skill for diagnosis. Do not recreate or change the profile without user intent.

## References

- [`../arkcli-profile/SKILL.md`](../arkcli-profile/SKILL.md) — Use this after reviewing resources when you need to change a default.
- [`../arkcli-models/SKILL.md`](../arkcli-models/SKILL.md) — Use this to find models or compare capabilities.
- [`../arkcli-deploy/SKILL.md`](../arkcli-deploy/SKILL.md) — Enter the creation workflow only when the user requests a new Endpoint.
