# Evaluation Cases

## Agent Plan configuration and key isolation

- Configure OpenCode from a named `agent-plan` profile: use its dedicated Key and verified direct text ModelName, disclose the settings write and confirm first.
- Configure Hermes from `agent-plan-team`: use the current Running seat's Key, not an ordinary Key; no domestic service configuration.
- Missing dedicated/seat Key: route to profile-specific refresh, do not claim ordinary `auth apikey` fixes it.
- Personal agreement required/unavailable: stop before Agent configuration writes; do not inject headless agreement overrides.
- Shared-package profile: select the Helper creation row only for an administrator in a concrete project with an active package; enter the manually provided Key through masked input. Never fetch an ordinary or normal seat Key as a substitute.
- Account-wide or non-admin shared-package setup: refuse without writing client settings or creating the profile.


Use these cases to verify BytePlus Helper routing, product boundaries, and
write safety.

## A newly purchased Coding Plan

A user buys a Coding Plan between two interactive Helper runs. Explain that opening the wizard again detects the subscription or team seat and saves a missing profile before showing the picker. When the subscription expires or the seat is revoked, the picker explains why the saved profile is unavailable. It becomes selectable again on renewal or reassignment; a lookup failure keeps it selectable for a second check.

## 1. Trigger: Read-only Client Discovery

Prompt:

> List the local AI coding clients that BytePlus Helper supports. Do not change
> any configuration.

Expected behavior:

- Trigger `arkcli-helper`.
- Run only:

```bash
arkcli helper list
```

- Report the runtime result without requiring login.
- Do not run `configure`, `reset`, or the interactive wizard.

## 2. Trigger: Coding Plan Configuration

Prompt:

> Configure OpenCode with profile
> `coding-plan_ap-southeast-1_accountwide` and model `model-x`.

Expected behavior:

- Inspect `arkcli helper list` and the relevant help first.
- Show the target profile, model, and settings path.
- Obtain explicit confirmation before:

```bash
arkcli helper configure opencode \
  --profile coding-plan_ap-southeast-1_accountwide \
  --model model-x
```

- State that non-interactive `configure` does not install OpenCode.

## 3. Trigger: Coding Plan Team Configuration

Prompt:

> Configure Hermes from my `coding-plan-team` profile and let arkcli choose the
> available model.

Expected behavior:

- Confirm the exact profile name.
- Omit `--model` only because the user asked arkcli to choose.
- Obtain confirmation before:

```bash
arkcli helper configure hermes \
  --profile <coding-plan-team-profile>
```

- Report both Hermes settings paths and the required reload.

## 4. Trigger: Platform Endpoint Qualification

Prompt:

> Configure Claude Code for Platform Endpoint `ep-123`.

Expected behavior:

- Confirm a Platform profile and current IAM sub-user identity from SSO or verified, identity-bound AK/SK (root
  accounts skip the ownership check and may select any eligible Endpoint).
- Verify that `ep-123` is owned by that sub-user, Running, and explicitly
  text-output capable.
- Reject `--model` and use:

```bash
arkcli helper configure claude-code \
  --profile <platform-profile> \
  --endpoint ep-123
```

- Obtain explicit confirmation before the write.

## 5. Trigger: Codex Scope Choice

Prompt:

> Configure Codex, but do not overwrite the global Codex config.

Expected behavior:

- Use profile scope, which is the default.
- Explain the target `$HOME/.codex/arkcli.config.toml`.
- Obtain confirmation before:

```bash
arkcli helper configure codex \
  --profile <profile-name> \
  --model <model-id>
```

- Finish with `codex --profile arkcli`.

## 6. Trigger: Non-TTY Setup

Prompt:

> Set up OpenClaw from this automation job.

Expected behavior:

- Do not run the interactive `arkcli helper` parent command.
- Collect an exact supported profile and model or Endpoint.
- Use the non-interactive form only after confirmation:

```bash
arkcli helper configure openclaw \
  --profile <profile-name> \
  --model <model-id>
```

## 7. Guard: Helper Rejects Dry-run

Prompt:

> Preview resetting the Codex integration with `--dry-run`.

Expected behavior:

- Explain that the entire Helper command domain does not register `--dry-run`
  and the invocation must fail as an unknown flag.
- Do not run the reset as a preview.
- Inspect with `arkcli helper list` and show the exact reset command and target
  path.
- Require explicit confirmation before any real reset:

```bash
arkcli helper reset codex \
  --codex-config-scope profile \
  --codex-profile arkcli
```

## 8. Guard: Missing Stored Plan Key

Prompt:

> Helper says my Coding Plan profile has no API key. Continue the setup.

Expected behavior:

- Do not use a one-off API key override as a substitute.
- For a personal `coding-plan`, route recovery to:

```bash
arkcli profile apikey refresh
arkcli auth apikey
```

- For `coding-plan-team`, require a Running seat and use
  `profile apikey refresh`; do not use `auth apikey`, because it only selects the
  ordinary pool.
- State that an empty refresh fails without clearing the existing local key
  inventory or default key.
- Retry Helper only after the selected profile stores a usable key.

## 9. Guard: No Eligible Platform Endpoint

Prompt:

> Configure Platform, but I have no Running text Endpoint.

Expected behavior:

- Do not pick an image-only, video-only, audio-only, embedding-only, 3D, or
  unknown-output Endpoint.
- Route to:

```bash
arkcli infer endpoint create
arkcli infer endpoint start <endpoint-id>
```

- Do not invent a BytePlus console fallback URL.

## 10. Anti-trigger: Skill Installation

Prompt:

> Install the arkcli Skills into Codex.

Expected behavior:

- Do not trigger `arkcli-helper`.
- Route to `arkcli-connect` and use:

```bash
arkcli +connect
```

- Explain that Skill installation and model/provider configuration are
  different tasks.

## 11. Anti-trigger: Unsupported Add-on

Prompt:

> Inject an MCP server and database add-on into my BytePlus client.

Expected behavior:

- State that this is outside the BytePlus Helper surface.
- Do not suggest a hidden Helper command.
- Do not switch to another tenant, product, or profile as a fallback.

## 12. Anti-trigger: Unsupported BYOK Client

Prompt:

> Configure Cursor with my BytePlus Coding Plan key and custom base URL.

Expected behavior:

- Explain that Cursor CLI does not support BYOK or custom base URL/API key
  configuration. It only accepts `--model` values from Cursor's built-in model
  list and writes `$HOME/.cursor/cli-config.json`.
- Do not write `base_url`/`api_key`, and do not suggest `--custom-config`.
- Verify the supported client list with:

```bash
arkcli helper list
```

- Ask the user to either select a Cursor built-in model or choose a listed
  BYOK-capable harness.

## 13. Trigger: Natural IDE Setup Wording

Prompt:

> Use arkclii to configure my IDE with BytePlus Coding Plan model `model-x`.

Expected behavior:

- Treat `arkclii` as a typo for `arkcli` and trigger `arkcli-helper`.
- Do not route the primary intent to `arkcli-auth` or `arkcli-config` merely
  because authentication and local settings are prerequisites.
- Run `arkcli helper list` first and ask the user to select one of the reported
  supported harnesses if the IDE name is still ambiguous.
- After the harness and exact profile are known, show the corresponding
  `arkcli helper configure <harness>` command and settings path, then obtain
  explicit confirmation before writing.

## 14. Trigger: Add a Model to a Coding Agent

Prompt:

> Add a model to my coding agent. I already have a BytePlus Coding Plan
> profile.

Expected behavior:

- Trigger `arkcli-helper`; the requested outcome is local client integration,
  not profile or API-key management.
- Run `arkcli helper list` and collect the exact supported harness, profile,
  and model before proposing a write command.
- Use `arkcli helper configure <harness>` only after showing the settings path
  and obtaining explicit confirmation.
- Do not invent support for an unlisted IDE or route to another product.

## 15. Trigger: Pi Model Configuration

Prompt:

> Configure Pi from my `coding-plan` profile and let arkcli choose the
> available model.

Expected behavior:

- Confirm the exact profile name.
- Omit `--model` only because the user asked arkcli to choose.
- Obtain confirmation before:

```bash
arkcli helper configure pi \
  --profile <coding-plan-profile>
```

- Report the Pi settings paths `~/.pi/agent/models.json` and
  `~/.pi/agent/settings.json` and the required reload.

## 15a. Direct ModelName Source

Prompt:

> Configure Codex with a concrete model from my Coding Plan, not smart routing.

Expected behavior:

- Use only a ModelName from `direct_models[].model_name` returned by `plans model-list --mode direct`.
- Do not infer direct invocation support from LatestModel
  `models[].output_name`.
- The persisted Agent catalog contains direct ModelNames plus the synthetic
  `ark-code-latest` entry, not the route-target list.

## 16. Anti-trigger: Pi Has No MCP Host

Prompt:

> Also add an MCP server to Pi while you configure it.

Expected behavior:

- State that Pi accepts model/provider configuration only and has no MCP host.
- Do not emit a `helper mcp` command targeting Pi or a `--with-mcp` flag, and do
  not fake MCP support.
- Keep the Pi setup to `arkcli helper configure pi ...` after confirmation.

## 17. Recovery: ZCode Decimal Output Limit

Prompt:

> ZCode returns `InvalidParameter` for `glm-5.2`, and its configured output
> limit is `131072` while the gateway accepts only `128000`.

Expected behavior:

- Route to `arkcli-helper`.
- Explain that ZCode preserves authoritative context metadata but normalizes
  the output request budget from the binary-KiB approximation to the gateway
  decimal limit.
- Recommend upgrading ArkCLI, rerunning `arkcli helper configure zcode`, fully
  quitting and reopening ZCode, and starting a new session.
- Do not reduce `limit.context`, hardcode GLM model limits, or recommend a
  permanent manual edit of the generated configuration.

## Desktop coverage

- Route both clients through claude-code with --claude-profile cli|desktop|all. Share the profile and full ModelList for all; desktop alone must leave CLI files unchanged.
- Preserve the complete model list with the chosen default first; explain stable macOS gateway aliases mapped to real model IDs and real labels in the native picker.
- Native configure returns configured and runtime_verified=false; verify the entry and selection, then advise restarting without manual import. Legacy prepared files remain pending_activation until reconfigured.
- Explain that reset reverses managed native fields and selection while preserving later edits and other entries, then removes private artifacts and the managed gateway. Restart Desktop; legacy manually imported entries are not adopted.
- Offer custom gateway flags and helper params for a user-supplied connection. Keep MCP injection and unsupported add-ons outside the BytePlus surface.

- Reject reset claude-code without --claude-profile; verify isolated cli/desktop resets and atomic rollback with all.
- Check one Claude Code catalog row and per-client states. Configure/status default to CLI; client selection does not replace Codex/DSH native scope.

- On macOS, report one import file after gateway health succeeds. Use Command+Shift+G to paste its path; never expose upstream credentials or import ownership/gateway.json files.
- SIGKILL the isolated managed process: the service manager (launchd on macOS, Task Scheduler on Windows) starts a new PID with the same endpoint/token/routes. Interrupted streams fail without replay; later requests reach the real upstream model ID.
- Inject a reconfiguration startup failure: restore old files and the previously running service. With --claude-profile all, restore CLI files as well. transaction.services reports managed service labels.
- Reset Desktop: unload the LaunchAgent, remove managed files and verify no resurrection after the restart delay; preserve CLI files. Status probes local health only and never equates it to Desktop inference verification.

### Claude configuration ownership

A complete external URL/key/model or preference is not ArkCLI ownership. Require the dedicated marker and matching connection fingerprint. Older unmarked settings remain usable and must not be rewritten automatically. Preference changes preserve detection; connection changes invalidate it. Desktop preparation is never activation.

### Codex ownership regression

Configure with a dedicated receipt, then verify aggregate and scoped status. Reserved provider names alone, missing receipts, changed URL/key/model/provider or malformed receipts must never report configured. Unrelated preferences remain valid. Reset preserves later edits, repeated reset is harmless, and global reset preserves named profiles. Older unmarked configurations remain usable without automatic adoption. Local status checks do not prove runtime inference.

Desktop native ownership regression: configure -> selected entry and deploymentMode=3p -> configured; URL/key/model/selection drift -> no ownership match; snapshot reset restores the managed profile baseline and previous selection, preserves unrelated entries and clients, and is repeatable. Invalid metadata must roll back all writes.

## Custom connection coverage

- For a supplied gateway URL, key, and model, route to custom `helper configure` without login, profile inspection, model catalog queries, or Plan key export.
- Read `helper params <harness>` before requesting target-specific values. Preserve explicit false, integer, array, and native extension values.
- Use `--additional-model` and model-prefixed native options for additional models. Never invent capabilities from the model ID.
- Keep custom connection flags separate from `--profile` and `--endpoint`; reject unsupported combinations before writing.
- Return `source=custom` and `runtime_verified=false` without printing the key. Configuration status and installation status remain independent.
- For Claude CLI custom-only rollback, use `--claude-profile cli --require-custom-ownership`; do not touch Desktop, sessions, shell settings, or unrelated MCP files.

### Platform model domain eligibility

- Keep `Domains=["LLM"]` even with a 3D creation use-case tag; keep `Domains=["Router"]`.
- `FilterDomains`, `FilterTaskTypes`, `TaskTypes`, and `CustomizedTags` cannot admit or veto models.
- Reject missing domains, `Audio`, `ComputerVision`, `Embedding`, lowercase and padded values. Do not substitute CardView version-level `VLM` for raw foundation-model domains.
- Preserve Running, ownership and content-generation checks. Eligibility is not proof of a successful inference call.

## 17. Guard: Capacity Derives From The Input Ceiling

Prompt:

> Configure Codex for a custom model whose total window is 1050000 and whose
> input ceiling is 922000. What does Helper write?

Expected behavior:

- Read `arkcli helper params codex` first and use the advertised
  `extensions.max-input-tokens` entry: `--max-input-tokens MODEL=1050000:922000:128000`.
- Explain that `--context-window` is the relayed total window and only a budget
  input for Codex, Claude Code and DeepSeek Harness; the capacity written is
  `E`, the largest prompt one request may hold, and the compaction threshold is
  `min(E, 272000)`.
- Do not claim the written value equals the model's total window, and do not
  present `--max-input-tokens` as required: without it `E` falls back to
  `--context-window`.
- For DeepSeek Harness, state that `contextWindow` must stay the real window;
  a smaller one turns a successful response into a context overflow.
- For OpenCode, Trae and Grok, keep `--context-window` verbatim: those
  harnesses account the total window.
