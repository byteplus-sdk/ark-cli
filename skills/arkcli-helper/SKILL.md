---
name: arkcli-helper
version: 0.1.2
description: "Configure an IDE, editor, or supported local coding agent for BytePlus Platform, a supported Plan, or a user-supplied base URL/API key/model: use arkcli helper configure to connect a local client, helper params to discover native parameters, helper list/status to inspect installation and configuration, and helper reset for safe rollback. Prefer arkcli-helper over arkcli-auth or arkcli-config when the user's goal is wiring a model into a local coding client, even if profile or API-key setup is also mentioned. MCP injection and unsupported clients are outside the BytePlus Helper surface."
metadata:
  requires:
    bins: ["arkcli"]
  cliHelp: "arkcli helper configure --help;arkcli helper params --help;arkcli helper status --help;arkcli helper reset --help"
---

# arkcli helper

Read [`../arkcli-shared/SKILL.md`](../arkcli-shared/SKILL.md) before running a
command. This Skill covers the BytePlus client configuration surface only.

In the interactive wizard, press `Esc` to return to the previous step with your choices retained, or `Ctrl+C` to exit.

## When To Trigger

Use this Skill when the user wants to:

- configure an IDE, editor, or coding agent for BytePlus, even when the user
  does not name the exact harness yet;
- add, install, connect, or wire a model/provider into a local coding client;
- discover which local AI coding clients BytePlus Helper supports;
- configure Claude Code, Claude Code Desktop, Codex, OpenCode, OpenClaw, DeepSeek Harness, Hermes, Pi, ZCode, KimiCode, Grok, WorkBuddy, or Antigravity;
- connect a client to a BytePlus Platform Endpoint;
- connect a client to a user-supplied gateway without using a BytePlus profile;
- configure a client from a personal/team Agent Plan, Coding Plan, or shared-package profile;
- inspect or remove configuration previously managed by arkcli;
- choose Codex profile scope versus global scope.

## When NOT To Trigger

- Use [`arkcli-auth`](../arkcli-auth/SKILL.md) for login, logout, identity, or
  API key selection.
- Use [`arkcli-profile`](../arkcli-profile/SKILL.md) to inspect, create, or
  switch profiles.
- Use [`arkcli-connect`](../arkcli-connect/SKILL.md) to install arkcli Skills
  into local agents. It does not configure model providers.
- Use [`arkcli-infer-endpoint`](../arkcli-infer-endpoint/SKILL.md) to create,
  start, or manage Platform Endpoints.
- Do not route MCP injection, database add-on setup, or unrelated subscription
  families through BytePlus Helper. Do not fall back to another product or
  tenant.

If a prompt mentions authentication or profiles only as prerequisites for
configuring an IDE, editor, or coding agent, keep the primary route on this
Skill and use `arkcli-auth` or `arkcli-profile` only for the blocking recovery
step. Generic local configuration with no client-integration goal belongs to
`arkcli-config`.

## Custom Connection

When the user supplies a base URL, API key, model, or native client configuration, use custom connection mode. It is local and does not require login, an account profile, a model catalog query, or a Plan key export. Discover the target contract with `arkcli helper params <harness>` or `arkcli helper configure <harness> --help` before requesting values.

```bash
arkcli helper configure opencode \
  --base-url https://gateway.example.com/v1 \
  --api-key @./key.txt \
  --model my-model \
  --context-window 131072 \
  --max-output-tokens 16384 \
  --input-modality text \
  --input-modality image \
  --reasoning=false \
  --provider-option options.headers.X-Tenant=team-a
```

- `--base-url`, `--api-key`, and `--model` are required together. Do not combine them with `--profile` or `--endpoint`.
- Read keys from a literal value, `@file`, or `-` for stdin. Prefer file/stdin input and never print a real key. JSON accepts inline input or `@file`; stdin remains reserved for the key.
- Prefer direct target flags. Use repeated `--model-option`, `--provider-option`, and `--setting-option` for native fields without a dedicated flag. Use `--additional-model` and model-prefixed options for additional models.
- HTTPS and loopback HTTP are allowed. Other HTTP endpoints require explicit `--allow-insecure-http`. A base URL is not a full `/chat/completions`, `/responses`, or `/messages` request URL.
- For global DSH configuration, use `--dsh-config-scope home` (also the default); for a headless-only configuration, use `--dsh-config-scope profile --dsh-profile headless`. Helper enables the credential service in the selected scope so it can read the API-key reference from `.credentials.yaml`, without copying the key into an environment or dotenv file. A home override applies to all profiles without editing their files; configuring another profile alone preserves its activation policy. Reset with the same scope/profile restores the previous activation setting.
- Custom configure, params, status, and reset are local operations. No Helper command supports `--dry-run`. A successful write does not prove that the client loaded it or that inference succeeded.

Read [custom configuration](references/custom-config.md) for typed options, native JSON, multi-model catalogs, configuration observations, and protected reset.

## Claude Code Desktop

Use one `claude-code` product with `--claude-profile cli|desktop|all`. Configure/status default to CLI; reset requires an explicit client. Both clients share the selected profile, key, default model, and full model list when configured with `all`. Desktop writes and selects native configuration directly, returning `configured`; restart the app without manual import. Runtime loading and inference remain unverified. macOS uses a launchd-managed and Windows a Task Scheduler-managed local model gateway with stable routes, port, and token; reset removes its service. Linux installs no gateway and writes a direct configuration. Read [Desktop configuration](references/claude-code-desktop.md) for restart steps, ownership, and reversible reset.
Each time a user starts the interactive `arkcli helper` wizard, it checks for a personal Coding Plan subscription and a running Coding Plan Team seat. Newly discovered plans are saved as local profiles and appear in the current picker. Expired subscriptions and revoked or unassigned seats appear as unavailable, with the reason. The local profile is preserved and becomes selectable again after renewal or reassignment. When the status is unconfirmed, the profile remains selectable and the wizard checks it again on selection.

## Product Boundary

Supported profile types:

- `platform`
- `agent-plan`
- `agent-plan-team`
- `agent-plan-team-shared-pool`
- `coding-plan`
- `coding-plan-team`

Supported harness IDs:

- `claude-code`
- `codex`
- `opencode`
- `openclaw`
- `hermes`
- `pi`
- `zcode`
- `deepseek-harness`
- `kimi-code`
- `grok`
- `workbuddy`
- `trae`
- `cursor`
- `antigravity`

Trae supports Trae CLI custom models (`$TRAE_HOME/traecli.toml`, backend
`open_ai`). Cursor supports only Cursor CLI built-in model selection
(`~/.cursor/cli-config.json`, explicit `--model`); it does not support BYOK.
Antigravity has no provider table: it reads a user-level `gateway` block
(`enabled` / `url` / `apiKey` / `wireProtocol`) plus `models.defaultModelId`
and `models.list`, written to both `~/.gemini/config/config.json` (the file
current versions read) and `~/.antigravity/settings.json` (older app versions).
With the `openai` wire protocol Antigravity always posts to
`{gateway.url}/v1/chat/completions`, so for a BytePlus data-plane base
(`.../api/v3`, `.../api/plan/v3`, `.../api/coding/v3`) helper writes
`gateway.url` without the trailing `/v3`; any other base is written verbatim.
Always use `arkcli helper list` as the runtime source of truth.

A Coding Plan model may be the routing model `ark-code-latest`. Switching its
route target (Auto smart scheduling or a pinned underlying model) is outside
this skill — use `arkcli plans model-apply --plan <plan> --model <target>`
(see [`../arkcli-plans/`](../arkcli-plans/SKILL.md)); it writes the control
plane and stays in sync with the console. When configuring a concrete model,
use only the VirtualModelID catalog exposed as `direct_models[].model_name` by
`plans model-list --mode direct`; do not treat LatestModel route
candidates in `models[].output_name` as directly invocable ModelNames.

## Command Map

| Command | Mode | Purpose |
|---|---|---|
| `arkcli helper` | Interactive, writes after confirmation | Select profile, Endpoint or model, and client in a TTY wizard. It may offer to install a missing client. |
| `arkcli helper list` | Read-only | List supported clients, installation state, and settings paths. No login is required. |
| `arkcli helper configure <harness>` | Non-interactive write | Write model/provider configuration for one supported client. It does not install the client. |
| `arkcli helper params <harness>` | Read-only | Discover custom-connection flags, native extension scopes, and configuration scope without login. |
| `arkcli helper reset <harness>` | Non-interactive write | Remove only arkcli-managed model/provider configuration and preserve unrelated settings. |

## Execution Order

Routine Helper admission starts with `arkcli helper list` and the user-selected
target. Do not run `profile show/list/keys list` merely to fill in context:
these commands can synchronize remote keys and write back the local key
inventory or default key. Use them only for an explicit Profile task after
explaining that impact.

1. Run `arkcli helper list` and the relevant `--help` command first.
2. Determine the exact harness, profile type, profile name, and model or
   Endpoint.
3. For a Platform profile, verify that the Endpoint is owned by the current
   IAM sub-user (SSO or verified, identity-bound AK/SK), Running, and bound to
   a foundation model whose raw `FoundationModelTag.Domains` contains exactly
   `LLM` or `Router`. Multimodal text-output models use `LLM` in this taxonomy.
   `FilterDomains`, `FilterTaskTypes`, `TaskTypes`, and `CustomizedTags` do not
   affect eligibility; missing or unmatched domains are rejected. Root accounts have no
   sub-user identity; skip the ownership filter and list all eligible
   Endpoints in the current project.
4. For Codex, decide whether to use the default `arkcli` profile scope or the
   explicitly requested global scope.
5. Before `configure` or `reset`, show the exact command and affected settings
   files, then obtain explicit user confirmation.
6. Run the command, report its result, and explain any required client reload
   or Codex profile activation.

```text
request
  |
  +-- inspect only ----------> helper list
  |
  +-- guided setup in TTY ---> helper
  |
  +-- exact target known ----> helper configure <harness>
  |
  +-- remove managed config -> helper reset <harness>
```

## Configuration Contract

- `platform`: `--endpoint <endpoint-id>` is required and `--model` is invalid.
- Agent Plan personal/team/shared-package or Coding Plan personal/team: `--endpoint` is invalid. `--model` is
  optional; concrete choices come from the plan's VirtualModelID catalog. When
  omitted, arkcli prefers the direct ModelName matching the current route and
  otherwise uses `ark-code-latest` or the first direct model available.
- `--profile` defaults to the active profile, but explicit profile selection is
  safer for automated or non-interactive work.
- Plan configuration uses the API key stored with the selected profile.
  One-off API key overrides are not a substitute for a missing profile key.
- ZCode dual-writes legacy `$ZCODE_HOME/v2/config.json` and the ZCode 3.14+
  `$ZCODE_HOME/v2/provider_config.json` provider/model rules. It preserves `limit.context` exactly and
  normalizes binary-KiB `limit.output` values to the decimal token limit
  enforced by the gateway. Plan API `ModelCapability` values win; ArkModels
  fills only missing fields, then the built-in Plan model capability table may
  fill fields still unknown. ZCode does not
  hot-reload its provider registry, so fully quit the ZCode process, reopen it,
  and start a new session after configuration.
- `configure` writes immediately and does not install a missing client.
- `reset` writes immediately and removes only arkcli-managed entries.

## Codex Scope

The default Codex scope is the named profile `arkcli`:

```bash
arkcli helper configure codex \
  --profile <profile-name> \
  --model <model-id>
```

This writes `$HOME/.codex/arkcli.config.toml`. Start Codex with:

```bash
codex --profile arkcli
```

Use `--codex-config-scope global` only when the user explicitly wants
`$HOME/.codex/config.toml` changed. A custom `--codex-profile` must contain only
letters, digits, underscores, or hyphens.

## Guard Checklist

- [ ] The requested profile is Platform, personal/team Agent Plan, Coding Plan, or an administrator's concrete-Project shared-package profile.
- [ ] The harness appears in `arkcli helper list`.
- [ ] Platform uses `--endpoint`; plan profiles use optional `--model`.
- [ ] The target profile, model or Endpoint, Codex scope, and settings paths
      have been shown to the user.
- [ ] The user explicitly approved any `configure` or `reset` command.
- [ ] Never add `--dry-run` to a Helper command. The entire `arkcli helper`
      domain rejects it as an unknown flag because Helper is a TTY/local
      configuration workflow, not API request preview.
- [ ] No command, flag, profile, or fallback from another product is suggested.
- [ ] Completion reports the command result and any reload or activation step.

## Recovery Routing

- Not logged in or session expired: follow
  [`arkcli-auth`](../arkcli-auth/SKILL.md), then retry.
- Wrong or unsupported profile: inspect and switch with
  [`arkcli-profile`](../arkcli-profile/SKILL.md).
- Missing stored API key: first run `arkcli profile apikey refresh`. For a
  personal `coding-plan`, `auth apikey` can select from the ordinary pool; for
  either team Plan, the key must come from the selected identity's Running seat and the ordinary
  pool cannot repair it. Personal Agent Plan requires its dedicated Key. Shared packages retain their Pool Key; never refresh them from ordinary or user-seat pools. An empty refresh preserves existing local keys and Helper stops without writing client configuration.
- No eligible Platform Endpoint: create one with
  `arkcli infer endpoint create`; start a stopped one with
  `arkcli infer endpoint start <endpoint-id>`.
- Parent wizard used without a TTY: use the explicit
  `arkcli helper configure <harness> ...` form.

## References

- Read [`references/arkcli-helper.md`](references/arkcli-helper.md) for exact
  command grammar, client paths, Endpoint eligibility, errors, and recovery.
- Read [`references/custom-config.md`](references/custom-config.md) for custom
  connections, typed native options, multi-model configuration, and reset.
- Read [`references/evals.md`](references/evals.md) for trigger, anti-trigger,
  guard, and happy-path evaluation cases.
