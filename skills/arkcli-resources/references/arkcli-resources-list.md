# resources list detailed reference

> **Prerequisite**: Read [`../SKILL.md`](../SKILL.md) first.

## Flag overview

| Parameter | Required | Default | Description |
|------|------|------|------|
| `--profile` | No | active | Explicit target profile; uses `RebuildForProfile` after the P0-A correction to switch identity for the control-plane request |
| `--modality` | No | `text` | Live output filter: `text`, `image`, `video`, `audio`, `3d`. Saved inventory also accepts `all` and `unknown`. |
| `--saved` | No | false | Read only the selected profile's last observation and defaults, without refreshing credentials. |
| `--include-models` | No | false | With `--saved`, include a separate table of referenced, pinned model versions. |

Platform discovery uses the profile's project and creator scope. The endpoint binding selects the model version. Filter first on declared output modalities, then on the output side of structured task types; unknown is not a match for a specific output filter. Coding Plan text uses plan model IDs. Visible borrowed platform endpoints require a compatible pay-as-you-go key, not a team-seat key.

## Resolve an Endpoint

When the user supplies an Endpoint and needs its binding, workflow, modality,
or Region, run:

```bash
arkcli resources resolve <endpoint-id> --format json
```

Interpret the binding fields before the capability fields:

- `endpoint_model_type="CustomModel"`: `model_id` and `custom_model_id` are
  the same bound `cm-...` ID. `base_model_*` is lineage and the authoritative
  source for task, API, and modality capabilities; it is not the Endpoint's
  bound identity.
- `endpoint_model_type="FoundationModel"`: `model_id` retains its existing
  foundation-model meaning and `custom_model_id` is absent.
- If Custom Model lineage metadata cannot be loaded, preserve the known
  `model_id == custom_model_id`, keep capabilities unknown, and inspect
  `resolution_warnings`. Never substitute `base_model_id` or guess from names.

Use `supported_workflows`, `generation_modality`, and `requires_user_intent`
only after the binding has been interpreted. `resource_region` is the
authoritative Endpoint Region for a stateless Endpoint plus API key call.

## Live output format

```json
{
  "profile": "<name>",
  "type": "<platform | coding-plan>",
  "modality": "<text|image|video>",
  "items": [
    {"id": "<id>"},
    {"id": "<id>", "is_default": true}
  ],
  "current_default": "<id-or-empty>",
  "item_count": <n>
}
```

`is_default` appears only when items[].id matches `Resources.<modality>.Default` in profile.yaml.

## Saved output format

```json
{
  "profile": "demo", "modality": "image", "current_default": "ep-example",
  "source": "saved_inventory", "inventory_status": "synced", "live_verified": false,
  "synced_at": "2026-12-09T07:00:00Z", "items": ["ep-example"],
  "resources": [{"id": "ep-example", "resource_kind": "endpoint", "modalities": ["image"]}]
}
```

`items` are IDs; match `resources[].id` to `current_default`. There is no saved `item_count` or row-level `is_default`. With `--include-models`, `model_versions` is a separate array. Without an inventory, `source=saved_defaults` and `inventory_status=not_synced`: `items` contains at most the saved default; neither `resources` nor `synced_at` is guaranteed.

## Difference from `arkcli api ListEndpoints`

| Dimension | `arkcli resources list` | `arkcli api ListEndpoints` |
|------|------------------------|----------------------------|
| Entry point | Product command (shortcuts) | Raw API explorer |
| Dispatch | Routes endpoint / plan / coding by profile.Type | Always ListEndpoints |
| Output | Minimal `[{"id": ...}, ...]` | All Endpoint fields |
| Identity scope | `RebuildForProfile` switches to the target identity | Uses the active profile |

Agents should prefer `arkcli resources list` and fall back to `arkcli api ListEndpoints --params ...` only when full Endpoint fields (status / quota / created_at) are required.
