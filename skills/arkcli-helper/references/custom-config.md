# Custom Client Configuration

Use custom connection mode when the user supplies a base URL, API key, model,
or native Harness configuration. It does not initialize an account profile,
require authentication, query the BytePlus model catalog, or export a Plan key.
Profile and Platform workflows keep their existing authentication rules.

## Direct Flags

Run `arkcli helper params <harness>` or
`arkcli helper configure <harness> --help` first. The local parameter catalog is
the source of truth for types, choices, required values, and configuration
scope. Do not infer capabilities or capacity from a model family.

```bash
arkcli helper configure opencode \
  --base-url https://gateway.example.com/v1 \
  --api-key @./key.txt \
  --model my-model \
  --context-window 131072 \
  --max-output-tokens 16384 \
  --input-modality text \
  --input-modality image \
  --output-modality text \
  --reasoning=false \
  --provider-option options.headers.X-Tenant=team-a
```

`--base-url`, `--api-key`, and `--model` must be explicit and nonempty. Do not
combine custom mode with `--profile` or `--endpoint`. Root data-plane flags and
`ARK_API_KEY` do not fill in missing custom connection values.

| Harness | Primary direct parameters |
| --- | --- |
| Claude Code | `--auth-mode`, `--auto-compact-window`, `--context-window`, `--max-context-window`, `--max-output-tokens`, `--subagent-model`, `--api-timeout-ms`; capacity and compaction window derive from `E` (see above) |
| Claude Code Desktop | `--model-name`, `--gateway-auth-scheme` |
| Codex | `--context-window`, `--wire-api`, `--reasoning-effort`, `--provider-name`; root `model_context_window` and catalog capacity carry `E` (see above) |
| OpenCode | `--context-window`, `--max-output-tokens`, `--input-modality`, `--output-modality`, `--reasoning`, `--model-name`, `--provider-name`, `--provider-package` |
| OpenClaw | `--context-window`, `--max-output-tokens`, `--input-modality`, `--reasoning`, `--api`, `--model-name` |
| Pi | `--context-window`, `--max-output-tokens`, `--input-modality`, `--reasoning`, `--api`, `--compaction-enabled` |
| DeepSeek Harness | `--context-window`, `--max-output-tokens`, `--api`, `--model-name`, `--provider-name`, `--default-context-window`, `--stream-idle-timeout-ms`, `--force-adaptive-thinking`, `--supports-strict-mode` |
| Hermes | `--context-window`, `--provider-name` |
| Trae | `--context-window`, `--max-output-tokens` (custom model in `$TRAE_HOME/traecli.toml`) |
| ZCode | `--context-window`, `--max-output-tokens`, `--model-name`, `--provider-name`, `--provider-package`, `--api-format`, `--supports-images`, `--supports-video`, `--supports-pdf` |
| KimiCode | `--context-window`, `--max-output-tokens`, `--capability`, `--api`, `--support-efforts`, `--default-effort` |
| Grok | `--context-window`, `--max-output-tokens`, `--model-name`, `--api` |
| WorkBuddy | `--max-input-tokens`, `--max-output-tokens`, `--supports-tool-call`, `--supports-images`, `--model-name`, `--vendor` |
| Antigravity | `--wire-protocol` (`genai` by default; explicitly select `openai` for Ark), `--input-modality` (`text` / `image`), `--output-modality` (metadata only), `--context-window`, `--max-output-tokens`, and optional `--model-option` fields |

ZCode's `--supports-images`, `--supports-video` and `--supports-pdf` flags
project to ZCode 3.14+ model rule `inputFormat` (`supportsImage` /
`supportsVideo` / `supportsPdf`) and are not written into legacy config.json.

KimiCode requires a positive context window, either through `--context-window`
or native `max_context_size`. Trae supports Trae CLI custom models. Cursor
supports only Cursor CLI built-in model selection with an explicit `--model`;
Cursor does not support BYOK and rejects `--custom-config`.

**Exception: Codex, Claude Code and DeepSeek Harness derive capacity from the
input ceiling.** For these three, `--context-window` is the control plane's
relayed **total window** and only a budget input. The capacity written to the
host is `E`, the largest prompt one request may hold, and the compaction
threshold is `W = min(E, 272000)`. Without an input ceiling `E` falls back to
`--context-window`; with neither, no capacity field is written (Codex still
writes `auto_compact_token_limit = 272000` so it never stops compacting).
Every other harness accounts the total window and keeps `--context-window`
verbatim.

### Model capacity budget (optional)

`--max-input-tokens MODEL=CONTEXT:INPUT:OUTPUT` repeats once per model: total
window, input ceiling, output cap. It only fills the helper's internal budget
and never reaches a native field; an empty part is a limit the control plane
does not know (for example `deepseek-v4.1-flash=1048576::393216`). Giving it
together with `--model-option MODEL::__ark_max_input_tokens:int=N` and
disagreeing is an error. The entry is optional: without it the fallback above
applies. `helper params` advertises it as `extensions.max-input-tokens`.

Derivation:

| Harness | Capacity fields | Compaction threshold |
| --- | --- | --- |
| Codex | root `model_context_window` and catalog `context_window` / `max_context_window` = `E` | catalog `auto_compact_token_limit` = `min(E, 272000)`; the root `model_auto_compact_token_limit` is not written because it overrides the catalog |
| Claude Code | `env.CLAUDE_CODE_MAX_CONTEXT_TOKENS` = the largest `E` in the list | `env.CLAUDE_CODE_AUTO_COMPACT_WINDOW` = `clamp(smallest min(E_i, 272000), 100000, 1000000)`; always written, and the variable outranks `modelSettings` |
| DeepSeek Harness | `contextWindow` = `E` (the real window, never shrunk: a smaller one turns a successful response into a context overflow) | no threshold field of its own: it compacts at `min(0.8E, E - maxTokens - 65536)`; `maxTokens` keeps the model's real cap and is held to half the unreserved threshold when that cap would leave too little |

Antigravity has no native provider object, so `provider` must be empty. Helper
writes the `gateway` block plus `models.defaultModelId` and `models.list`
(read by `modelId`) into both `~/.gemini/config/config.json` and
`~/.antigravity/settings.json`. With the `openai` wire protocol Antigravity
always posts to `{gateway.url}/v1/chat/completions`, so for a BytePlus
data-plane base (`.../api/v3`, `.../api/plan/v3`, `.../api/coding/v3`) helper
writes `gateway.url` without the trailing `/v3`; any other base is written
verbatim.

Positive integer and boolean values retain their types. An explicit
`--reasoning=false` is different from an omitted flag. Repeat array flags
instead of comma-splitting them. Direct flags apply to the default model.

OpenCode defaults input and output modalities to `text`; Pi and OpenClaw default
input modality to `text`. Codex defaults `input_modalities` to `["text"]`.
Claude Code and DeepSeek Harness do not receive synthetic modality fields.

## Typed Native Options

Use repeated options for native fields that have no dedicated flag:

```bash
--model-option cost.input:number=0.25
--model-option reasoning:bool=false
--model-option label:string=001
--model-option limit.context:int=131072
--model-option modalities.input[]=text
--model-option modalities.input[]=image
--provider-option options.headers.X-Tenant=team-a
--provider-option /options/headers/example.com:string=team-a
--setting-option alwaysStartWithDefaultModel:bool=false
--additional-model other-model
--model-option other-model::limit.context=8192
```

Paths use dot notation. Use a JSON pointer when a key contains dots or slashes;
`~0` and `~1` represent `~` and `/`. A trailing `[]` appends an array item.
Automatic values preserve booleans, null, int64 integers, representable floating
point numbers, and strings. Use `:string` when a numeric-looking value must stay
a string. Explicit types are `string`, `int`, `bool`, `number`, and `json`.

Direct flags and native options override matching fields from compatibility
JSON. Conflicting direct assignments, invalid paths, duplicate JSON keys, and
unrepresentable numbers fail before a write. Errors do not echo secret values.
Identity, credentials, and default model references remain Helper-managed.

## JSON Compatibility Input

`--custom-config` accepts an inline JSON object or `@file`; `-` is reserved for
`--api-key`. The limit is 4 MiB for `--custom-config` and 1 MiB for `--api-key`.
Use `@file` for larger configurations to stay within OS command-line limits.
Prefer direct flags for normal use.

```json
{
  "version": 1,
  "harness": "opencode",
  "provider": {
    "npm": "@ai-sdk/openai-compatible",
    "name": "My Gateway",
    "options": {"headers": {"X-Tenant": "team-a"}}
  },
  "models": {
    "my-model": {
      "limit": {"context": 131072, "output": 16384},
      "modalities": {"input": ["text", "image"], "output": ["text"]},
      "reasoning": false
    }
  },
  "settings": {}
}
```

The envelope accepts only `version`, `harness`, `provider`, `models`, and
`settings`, plus the Claude client scopes described below. `version` must be 1
and `harness` must match the command target. Native objects are not projected
through Ark model metadata. TOML cannot represent native null and rejects it
before writing; JSON/YAML targets and the Codex JSON catalog can retain null.

Without a model map, Helper writes the minimum connection and model identity
configuration and does not invent model capabilities. Provider and model
containers, selected defaults, and credential fields cannot be replaced through
native settings.

## Multiple Models And Scopes

Add model IDs with repeated `--additional-model`. Set their native fields with
`--model-option <model-id>::<path>=<value>`. Claude Code appends valid managed
rows to `settings.modelPicker` without replacing built-in options. Codex always
generates a native model catalog. Array catalogs are sorted by model ID while
arrays inside each model retain their order.

Claude Code uses `--claude-profile cli|desktop|all`. With `all`, shared `models`
declare the model IDs and `profiles.cli` / `profiles.desktop` contain only
client-native attributes. The legacy `clients` envelope is accepted alone but
cannot be combined with `profiles`. Ungrouped native options are rejected for
an all-client write when their schemas could differ.

Codex uses `--codex-config-scope global|profile` and `--codex-profile`. DeepSeek
Harness uses `--dsh-config-scope home|profile` and `--dsh-profile`. These native
configuration scopes are independent of the ArkCLI credential profile and of
Claude client selection.

## URL And Secret Safety

HTTPS is allowed by default. Loopback HTTP is allowed; other HTTP endpoints
require explicit `--allow-insecure-http`. Helper normalizes the base URL but
does not replace it with localhost or append a request operation. Do not pass a
full `/chat/completions`, `/responses`, or `/messages` URL as the base URL.

Read keys from a literal value, `@file`, or `-` for stdin. Prefer file/stdin
input and never expose a real key in examples, logs, output, or documentation.
Configuration and ownership records may contain credentials and must remain
private. Successful JSON contains `source=custom` but never the plaintext key.

## Status, Snapshots, And Installation

Custom configuration records a v0 baseline before writing and publishes a v1
readback snapshot only after every write succeeds. Reconfiguration retains the
original baseline. Status never accepts disk changes as a new baseline.

`configuration_status` is `configured`, `not_configured`, or `error` in
configure/list/status output. `configuration.state` is `clean`, `dirty`, or
`unknown`; `configuration.connection` is `matches_snapshot`, `changed`,
`unknown`, or `overridden`. Changes contain paths, JSON pointers, change kinds,
and connection impact, never before/after secret values. Parse failures,
incomplete writes, and connection drift are errors. Unrelated preference edits
can be dirty while the connection remains configured.

For Claude CLI and Codex custom connections, connection comparison focuses on
the managed base URL and authentication fields. Model tuning, picker metadata,
catalog contents, and inactive Codex providers do not by themselves prove a
connection change. Aggregate Claude status reports an error if either client
has an error. Scoped Codex/DSH status reports the selected scope; aggregate
queries do not attach a default scope's snapshot to another profile.

Installation is independent of configuration. CLI and Desktop entries expose
separate `installed` and `installed_known` observations. `installed_known=false`
means installation could not be determined, not that it is absent; it happens
when the platform has no registered install layout, not for a missing app on a
supported platform. Configuration files, sessions, and snapshots are not
installation evidence. A successful configure still returns
`runtime_verified=false`.

## Reset

Reset only the selected target and scope. Recorded custom reset restores the v0
baseline, including removing files that did not exist before configuration.
DeepSeek Harness restores only the selected scope's credential reference.
Desktop restores the managed native profile and original selection while
retaining unrelated library entries. Later edits to the managed Desktop profile
are overwritten by its baseline. Independent sessions, shell settings, MCP
files, and the other Claude client are outside the selected reset.

For a protected Claude CLI custom-only rollback, use:

```bash
arkcli helper reset claude-code \
  --claude-profile cli \
  --require-custom-ownership
```

This form never falls back to legacy environment or MCP cleanup. A missing or
already-cleared record is an idempotent no-op. Other products and targets use
their normal scoped reset contract. Reset does not prove that a running client
has reloaded the restored files; restart or start a new session as required.

To restore only model/provider configuration while keeping MCP servers and
native-search settings, add `--model-only` to the normal reset (Codex and DSH
keep their scope/profile flags). This mode skips `RemoveMCP`, managed routing,
and native-search restoration; for Codex and DSH the service layer rolls back
only the model entries in the shared config file.

### Antigravity model and protocol options

The protocol is optional in managed and custom mode. Omit it to let Agy default
natively to `genai`; Ark connections must explicitly pass `--wire-protocol
openai` (Chat Completions, not Responses). This command never writes MCP.
The input flag accepts only `text` and `image`, defaults to text, and maps
image to the native `supportsImages` field. The output flag is metadata only.
Use `--model-option` for supplied native model fields such as
`thinkingBudget`, `provider`, or `supportsPdf`; omitted optional fields are
not synthesized. Inline models do not require a context window: omit
`--context-window` and do not write native `maxTokens`, letting Agy use its
default. Set `models.tiers` or an explicit remote `models.listSource` with
`--setting-option`; the remote source replaces the generated inline list and
cannot take inline model options.

### Antigravity custom subagents

- Repeat `--subagent-config <JSON|@file>` with the existing `helper configure antigravity` gateway arguments in managed or BYOK mode. Each object requires `name`, `description`, and `instructions`, and optionally accepts `model` and `tools`. For example: `{"name":"reviewer","description":"Review changes","instructions":"Read the diff and summarize without editing files.","model":"inherit"}`. Use a lowercase, non-reserved name; specifying tool names does not install or change MCP.
- The per-subagent `model` accepts `inherit`, `flash`, or `pro`; omitted means Agy's native `inherit` default. Map `models.tiers.flash` or `models.tiers.pro` separately to choose concrete gateway models. The gateway and credentials remain shared.
- Configure writes only the named `~/.gemini/config/agents/<name>.md` definitions and refuses to replace user-owned or user-edited definitions. Both `reset` and `reset --model-only` remove only unchanged subagents owned by this product and release their ownership record. Handwritten or edited definitions are kept; `--model-only` leaves MCP untouched.
- Discover the flag in `helper params antigravity --format json` under scope `subagent`. A successful write does not verify subagent execution.
