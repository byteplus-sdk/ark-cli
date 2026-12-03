# `arkcli helper` Reference

Read [`../SKILL.md`](../SKILL.md) first. This reference documents the BytePlus
Helper surface and its local configuration effects.

## Exact Command Grammar

```bash
arkcli helper
arkcli helper list
arkcli helper configure <harness> \
  [--profile <profile-name>] \
  [--model <model-id>] \
  [--endpoint <endpoint-id>] \
  [--codex-config-scope profile|global] \
  [--codex-profile <profile-name>]
arkcli helper reset <harness> \
  [--codex-config-scope profile|global] \
  [--codex-profile <profile-name>]
```

Supported harness IDs are `claude-code`, `codex`, `opencode`, `openclaw`, and
`hermes`. Verify them at runtime instead of assuming:

```bash
arkcli helper list
```

## Read-only Inspection

The following commands do not modify client configuration:

```bash
arkcli helper --help
arkcli helper configure --help
arkcli helper reset --help
arkcli helper list
```

`arkcli helper list` reads the local filesystem and does not require login. It
shows supported clients, whether each client is installed, and the settings
path that Helper knows about.

## Interactive Wizard

Run the parent command in a TTY when the user wants guided selection:

```bash
arkcli helper
```

The wizard can:

1. ensure the user is logged in;
2. select a supported profile;
3. select an eligible Platform Endpoint or Coding Plan model;
4. select a supported client;
5. offer to install a missing client;
6. write the chosen configuration after confirmation.

Without a TTY, the wizard cannot prompt. Use the explicit `configure` form
instead.

## Non-interactive Configure

`configure` is appropriate only when the exact target is already known:

```bash
arkcli helper configure <harness> \
  --profile <profile-name> \
  --model <model-id>
```

It writes configuration immediately. It does not install a missing client.
Before running it:

1. inspect `arkcli helper list`;
2. show the exact harness, profile, model or Endpoint, scope, and settings
   files;
3. obtain explicit user confirmation.

The entire Helper command domain rejects `--dry-run` as an unknown flag.
Helper configures local harness state and is not an API request-preview
surface. Do not generate either `arkcli --dry-run helper ...` or
`arkcli helper ... --dry-run`.

## Coding Plan Profiles

Accepted plan profile types are:

- `coding-plan`
- `coding-plan-team`

Example:

```bash
arkcli helper configure opencode \
  --profile coding-plan_ap-southeast-1_accountwide \
  --model <coding-model-id>
```

For a plan profile:

- `--endpoint` is invalid;
- `--model` is optional;
- concrete `--model` values come from the plan VirtualModelID catalog, not the
  LatestModel route-target list;
- if `--model` is omitted, arkcli prefers the direct ModelName matching the
  current route, then `ark-code-latest`, then the first direct model available;
- the selected profile must contain its stored default API key.

If a personal `coding-plan` stored key is missing, refresh its ordinary key
inventory and, when interactive selection is needed, use:

```bash
arkcli profile apikey refresh
arkcli auth apikey
```

For `coding-plan-team`, the key comes from
`GetSeatInfo.Result.ApiKey` on a Running seat. `auth apikey` only selects an
ordinary key and cannot repair the team profile. If the applicable remote
source returns no usable key, refresh fails and preserves the existing local
key inventory and default key.

A one-off API key override does not replace the stored profile key used by
Helper plan configuration.

### ZCode model limits

`helper configure zcode` writes `$ZCODE_HOME/v2/config.json` (default
`$HOME/.zcode/v2/config.json`). For Plan models, each limit comes first from
the Plan API `ModelCapability`; ArkModels fills only missing fields, followed
by the built-in compatibility table for fields still unknown. Helper does not
apply a uniform limit or dynamically infer limits from model names.

- `limit.context` preserves `context_window` exactly for ZCode context
  accounting and compaction.
- `limit.output` becomes the request `max_tokens` budget. Known binary-KiB
  approximations are normalized to the gateway decimal limit, including
  `131072 -> 128000`, `262144 -> 256000`, and `393216 -> 384000`. Decimal and
  unrecognized values remain unchanged.
- A missing field is omitted independently. If both fields are unknown, the
  entire `limit` object is omitted. `ark-code-latest` does not inherit a
  static model limit when authoritative target metadata is unavailable.

The interactive smart-routing picker uses only LatestModel route candidates.
The concrete-model picker and persisted Agent model catalog use only
VirtualModelID entries, plus a synthetic `ark-code-latest` entry. Load labels
are shown only for `Load.Status=1` with `Load.Level=1/2/3`.

Helper keeps only verified text conversation models in the concrete picker,
persisted Agent catalog, and explicit `configure --model` selection. Text models
may accept image, video, or audio input. Image/video generation, embedding,
dedicated speech, and unverified models are excluded. Plan capability metadata
takes precedence; ArkModels fills missing fields. Missing output metadata is
accepted only when the direct ModelName matches a LatestModel text route in the
same Plan, while `ark-code-latest` remains a dynamic routing entry. Catalog
failures and empty eligible catalogs stop configuration before Harness writes;
an explicit `--model` cannot bypass validation.

For an `InvalidParameter` 400 caused by an old ZCode output limit, upgrade
ArkCLI, rerun the original `arkcli helper configure zcode ...` command, and
fully quit the ZCode process, reopen it, and start a new session. Switching
models or continuing an existing session does not hot-reload the provider
configuration. Do not convert `limit.context` to decimal or maintain a manual
model-name override.

## Platform Profiles

For a Platform profile, the exact form is:

```bash
arkcli helper configure <harness> \
  --profile <platform-profile> \
  --endpoint <endpoint-id>
```

Platform rules:

- `--endpoint` is required;
- `--model` is invalid;
- the current identity must be an IAM sub-user from SSO or complete, identity-bound BytePlus AK/SK login (root accounts skip the
  ownership filter and see all eligible Endpoints in the project);
- the Endpoint must be owned by that current sub-user;
- the Endpoint must be Running;
- the Endpoint must explicitly support text output.

Text-output multimodal Endpoints are allowed. Image-only, video-only, 3D,
audio-only, embedding-only, and unknown-output Endpoints are excluded.

When no eligible Endpoint exists, use the dedicated Endpoint commands:

```bash
arkcli infer endpoint create
arkcli infer endpoint start <endpoint-id>
```

BytePlus Helper does not invent a console fallback URL for this case.

## Client Matrix and Settings Paths

| Client | Harness ID | Settings path written or inspected | Reload or activation |
|---|---|---|---|
| Claude Code | `claude-code` | `$HOME/.claude/settings.json` | Restart or reload Claude Code. |
| Codex | `codex` | `$HOME/.codex/<profile>.config.toml` by default, or `$HOME/.codex/config.toml` for global scope | Run `codex --profile <profile>` for profile scope. Restart an existing session. |
| OpenCode | `opencode` | `$OPENCODE_CONFIG` or `$HOME/.config/opencode/opencode.json` | Restart or reload OpenCode. |
| OpenClaw | `openclaw` | `$OPENCLAW_CONFIG_PATH` or `$HOME/.openclaw/openclaw.json` | Restart or reload OpenClaw. |
| Hermes | `hermes` | `$HOME/.hermes/config.yaml` and `$HOME/.hermes/.env` | Restart or reload Hermes. |
| ZCode | `zcode` | `$ZCODE_HOME/v2/config.json` or `$HOME/.zcode/v2/config.json` | Fully quit ZCode, reopen it, and start a new session; existing sessions do not hot-reload provider config. |

`arkcli helper list` reports the Codex catalog path
`$HOME/.codex/config.toml`. This is an inspection hint, not the default write
scope. `configure codex` defaults to the named profile file
`$HOME/.codex/arkcli.config.toml`.

Trae is not supported by the BytePlus Helper command surface because its
current integration cannot write model provider configuration.

## Codex Scope

Default profile scope:

```bash
arkcli helper configure codex \
  --profile <profile-name> \
  --model <model-id>
codex --profile arkcli
```

The default Codex profile name is `arkcli`, and the default target is:

```text
$HOME/.codex/arkcli.config.toml
```

Custom profile:

```bash
arkcli helper configure codex \
  --profile <profile-name> \
  --model <model-id> \
  --codex-profile byteplus
codex --profile byteplus
```

Codex profile names may contain only letters, digits, underscores, and
hyphens.

Global scope:

```bash
arkcli helper configure codex \
  --profile <profile-name> \
  --model <model-id> \
  --codex-config-scope global
```

Global scope writes `$HOME/.codex/config.toml`. Use it only when the user
explicitly asks to change configuration shared by all Codex profiles.

## Reset

```bash
arkcli helper reset <harness>
```

For Codex, reset the same scope and named profile used during configuration:

```bash
arkcli helper reset codex \
  --codex-config-scope profile \
  --codex-profile byteplus
```

Reset removes only arkcli-managed provider/model entries and preserves
unrelated user configuration. It still writes immediately, and the Helper
domain does not register `--dry-run`. Show the exact target and obtain
explicit confirmation before running it.

## Errors and Recovery

| Symptom | Meaning | Recovery |
|---|---|---|
| Parent command cannot prompt | No interactive TTY is available. | Use `arkcli helper configure <harness> ...`. |
| Login or session error | The selected operation needs a valid BytePlus identity. | Run `arkcli auth login`, then retry. |
| Unsupported profile type | Helper accepts only Platform, Coding Plan, and Coding Plan Team profiles. | Use `arkcli auth whoami --format json` for the current summary. If the user explicitly asks to switch, explain that Profile reads may synchronize remote keys and write back local key state before entering the `arkcli-profile` workflow. |
| Missing personal Coding Plan API key | The selected personal plan profile has no usable ordinary-pool key. | Run `arkcli profile apikey refresh`; use `arkcli auth apikey` only to interactively select an ordinary key. |
| Missing Coding Plan Team API key | No usable key was returned for a Running team seat. | Restore or assign the seat, then refresh. Do not use `auth apikey`; its ordinary pool is unrelated. |
| No user-owned Endpoint | No eligible Endpoint belongs to the current sub-user. | Run `arkcli infer endpoint create`. |
| Endpoint is not Running | The selected Endpoint cannot serve requests. | Run `arkcli infer endpoint start <endpoint-id>`. |
| Endpoint is filtered out | It is not an eligible text-output Endpoint. | Select or create a Running text-output Endpoint. |
| Unsupported harness | The client cannot receive model/provider configuration through BytePlus Helper. | Re-run `arkcli helper list` and choose a listed harness ID. |
| MCP or database add-on requested | That capability is outside the BytePlus Helper surface. | State the boundary; do not use another tenant or product as fallback. |

## Completion Receipt

After a successful write, report:

- the harness;
- the selected profile type and profile name;
- the model ID or Endpoint ID;
- the settings path or paths;
- the Codex scope and profile name, if applicable;
- the reload or `codex --profile <name>` activation step;
- whether the client was already installed or was installed by the interactive
  wizard.

Never print full API keys, tokens, or other credentials.

## Claude Code Desktop

Use `helper configure claude-code --claude-profile desktop` to write native configuration; use `--claude-profile all` to configure CLI and Desktop together. Reset requires an explicit `--claude-profile cli|desktop|all`. See [Desktop configuration](claude-code-desktop.md) for the full model list, native configuration, coexistence with the CLI, and reset semantics.

## Configuration ownership

Claude CLI and Codex require an ArkCLI write record and matching current connection, not merely an existing file, URL, key or reserved provider name. Codex stores `managed_by=arkcli`, a connection SHA-256 and before/applied snapshots beside the selected config as `.arkcli.json`. It verifies the selected provider, model, provider parameters and catalog path. Global and named profiles are independent. Older unmarked configurations remain usable but are not adopted until an explicit configure. Unrelated preferences do not invalidate detection; changed connection fields do. MCP installation alone is not model configuration.

Codex reset compares before/applied/current values, restores still-managed fields and preserves later user edits and other scopes. It leaves a credential-free cleared receipt so repeated reset cannot delete preserved edits through legacy cleanup. Explicit reset of older unmarked configurations retains its existing migration rules. Active receipts contain credentials for restoration and use mode `0600`; never upload or print them. Local markers and hashes describe management provenance, not cryptographic authenticity or authorization. Desktop preparation is still separate from activation.

Desktop native ownership regression: configure -> selected entry and deploymentMode=3p -> configured; URL/key/model/selection drift -> no ownership match; reset preserves later edits and other clients, restores the previous selection, and is repeatable. Invalid metadata must roll back all writes.
