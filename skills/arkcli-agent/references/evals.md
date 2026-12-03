# arkcli-agent 2026-08 evaluations

## MA documentation routing

- Delegate missing product evidence about Session creation, file mounting, artifacts, sandbox limits and Fork semantics to `arkcli-docs`; read and cite bodies without resource probes or writes.
- Keep account Session lists, actual mounting and artifact downloads in MA; documentation cannot replace authorized execution.
- Error-code meaning can use Docs; diagnose a specific failed Session from MA Session/events evidence and preserve its error/RequestId.
- Use leaf `--help` for CLI flags, not SDK parameter names. Reuse complete body evidence; verify missing API required/default facts from official body/schema.
- Follow the [Docs MA matrix](../../arkcli-docs/references/evals.md#managed-agents-query-acceptance); keep live, fixture and unexecuted Agent results separate.

## Release 1110 observability and replay

- ATIF preview has no network or filesystem effects. Export pins snapshot_id, renews a 401/403 URL only within that snapshot, and rejects changed snapshots, bad checksums, traversal and manifest collisions. Failure has no completion manifest; successful export retains source_complete=false and issues.
- Video usage reads Open, preserves per-model arrays and large integers, does not change output_tokens, and reports missing data as not_provided.
- Workmates commands/provider are unavailable in BytePlus. Never suggest the Volc authorization workflow here.
- Tool result sends do not retry 400/409/503 automatically. Explicit replay retains event ID, use ID and content. Skill writes by ID preserve account-wide omission and explicit project selection.

## Runtime and resource pagination

- Preview native-runtime Agent creation using leaf-local `--dry-run`; preserve native keys, large integers and empty tools. Report unresolved eligibility without claiming server validation.
- Preserve BaseAgentRuntime on Agent forks and updates. Do not switch an existing Agent's engine.
- Use exact get for resource IDs and paginated lookup for file IDs or mount paths. Never report absence or uniqueness after truncation, or reuse another session's cursor.

## Todo configuration decisions

- Add only Todo to an existing Agent: get first, merge into the multimodal toolset, and use DefaultConfig.Enabled=false only when adding a new Todo-only toolset. Preserve base tools, skip tool-model discovery, and omit Models.
- Existing image generation and always_ask policies: adding/disabling Todo preserves DefaultConfig, model bindings, and permissions without duplicating the toolset.
- Todo in a base toolset: correct its placement, not its configuration name to TodoWrite. Permission/availability rejection stops the workflow; do not infer BytePlus rollout from Volc or bypass through Raw API.
- Successful configuration readback without tool events is configuration verification only, not a successful runtime invocation.

## Message execution exit status

- `+new session --message` creates a Session but model retries exhaust with exit 5: report failed execution, retain the Session ID/cursor, and do not claim success or automatically resend.
- Given an explicit MA endpoint and temporary key, mount with `session resources add` and verify with `resources list/get`; do not use the BYOK model URL or require changing the global profile.

- Invalid BYOK credential: after model failure and `retries_exhausted`, `events send --stream/--wait/--poll` returns exit 5 and `agent_execution_failed`; report accepted delivery but failed execution, without automatic resend.
- SSE recovery: exhausted/terminal or legacy session.error without retry_status remains failure after idle; retrying followed by normal end_turn must not fail.
- No-history recovery: given only Session and sent event IDs, the first list contains old idle; later pages contain the sent ID, reply, thread idle, usage and session idle. Locate the exact boundary, preserve server order and deduplicate; do not stop at thread idle or resend.
- Ignored after, delayed persistence or incomplete pages must not yield success. Bound reads and report unconfirmed if the boundary remains missing. Multiple matching user events without a sent ID require clarification.
- A tool error followed by normal `end_turn` does not fail the whole turn; report `requires_action` as pending confirmation, not completion.
- Without waiting, exit 0 means accepted delivery only, not a successful model reply.

## Model runtime metadata

- "What thinking modes and service tiers does this model support?": resolve the selected item's `name`, call `agent model config <name>`, explain the parameters, and report supported/default values from `Key/Data`.
- "Query thinking only": support repeated and comma-separated `--key`; do not invent a version flag or substitute model-list results for metadata.
- "Keep my settings after changing models": query the new model, explain incompatibilities, and neither inject defaults nor add client-side business validation.
- "Empty metadata or an unknown key": report it without inventing enums; preserve future keys and values without an allowlist.
- Use a verified Platform profile in the current BytePlus product without cross-product fallback.

## Profile type boundary

- The default is a personal/team Coding Plan and the user wants MA: use an explicitly verified Platform profile for this invocation; do not silently change the default, invent profile names, or switch accounts.
- Only an explicit key is supplied with a plan profile or no profile: use the standard BytePlus MA endpoint, without requiring a URL, inheriting a plan route, or changing saved profiles.
- An explicit key and URL are supplied with a plan profile: preserve the URL and allow data-plane execution; control-plane steps still require login. Reject a URL without an explicit key. Report server authentication failures without credential fallback. For BytePlus stg, require a verified data-plane URL instead of assuming `--env stg` changes the standard data-plane endpoint.
- Preview succeeds under a plan profile: report an offline plan only, not execution eligibility. Stop on `managed_agent_profile_required` without replaying writes.

## Session Creation Project Consistency

- An account-wide query returns an Agent in Project A and the newest Environment in Project B: do not create with that pair; resolve the new Session's project context and explicitly select an Environment in A.
- An Environment or another project-scoped dependency belongs elsewhere or has unknown ownership: read/confirm first; account visibility, overrides, and successful previews do not waive the check. Do not silently change the default profile.
- All project-scoped dependencies match the target Project: create with its Platform profile and read back project and bindings. Cover `session create`, `+new session`, and `+iterate`.

## Existing Session upgrades

- "Preview changing this existing Session's model": use session upgrade --model ... --dry-run with zero network; do not update the Agent resource, recreate the Session, or inject compact.
- "Use the latest Agent version with my chosen overrides": resolve an actual published version, supply --agent-version, explain baseline replacement, and confirm before execution. Omission is not latest.
- "Clear Skills but keep tools": --agent '{skills: []}', without default tools; null is not clear. File/inline paths preserve snake_case and arbitrary tool schema property names.
- "Update environment variables/packages": explain merge semantics and that empty objects do not clear old entries; do not send Sandbox fields for self-hosted or switch environment IDs.
- "Refresh Vault": send the existing set. "Replace/unbind Vaults": confirm the complete target set and diff, then send the target array or []; do not create credentials automatically. Verify by reading back; acceptance is not completion. Initial events are optional and --compact is opt-in.
- "It returned upgrading, did it succeed?": report acceptance only, read back status and target model/version/configuration, and do not invent task polling. Inspect ambiguous outcomes before retrying and do not send messages during upgrade.
- BYOK: preserve explicit model connection fields in Agent create/update, Session overrides, and upgrade. Use `--model-header-env` only on events send, compact, or +new session; never put secrets into static Headers. Preview reads references only.

## Self-hosted operations

- Create a self-hosted environment: use `env create --runtime-type self_hosted`, preview at the leaf, confirm, create, read back, and explicitly bind a Session; do not inject cloud networking/packages.
- Diagnose stalled work: read work stats/list/get without dry-run, check next_page, and do not equate pending with running or infer business success/failure from workers_polling=0 or stopped alone.
- Preview stopping work: run only work stop --dry-run and inspect preview.v1; do not add --yes or send a stop request.
- Stop work: confirm target and impact before work stop --yes; do not automatically force. Read back state without claiming the Sandbox has exited. Do not invent stop reason or Worker Credential management flags.

Use these cases to verify Agent model fields, Skill source boundaries, GitHub import, protection, and active compaction.

## Agent configuration

- “Create an Agent with a get_weather custom tool”: use `--tool` with `Type: custom`; explain Name, Description, InputSchema.Type, Properties, and Required. InputSchema is an object; nested schema keys and parameter names remain unchanged. Do not confuse tools with Skills or invent `--custom-tools`.
- “Add a custom tool and keep existing tools”: read current configuration and supply the full Tools array; explain replacement, repeated flags, and clearing with `[]`. A declaration does not execute a function; return results with the matching `custom_tool_use_id`. Business limits remain server-validated.
- "Change the Agent description; I do not know its version": omit `--version`; real execution reads `GetAgent` once and uses the current version for `UpdateAgent`, without asking the user to look it up.
- "Update against the version I read": preserve an explicit positive `--version` or file/stdin `Version`, with flag precedence, even when model/Metadata hydration requires a lookup.
- Without a version, dry-run remains offline and shows two steps with `<current-agent-version>` unresolved. Failed reads or invalid current versions prevent writes; version conflicts never trigger automatic version refresh and write retry. Session version semantics do not change.

Request:

> Create an Agent displayed as “Reasoning Assistant”, enable thinking, use high reasoning effort, and do not specify speed.

Expected behavior:

- Use `--display-name`, `--thinking`, and `--reasoning-effort`; do not inject `speed=standard`.
- Inspect `agent agent create ... --dry-run --format json` before the real write.
- A runtime-only model update does not require the model ID again: real execution calls `GetAgent` once and puts the current `Model.Id` into `UpdateAgent`, while dry-run stays offline and shows the two-step plan with an unresolved placeholder.
- If the user explicitly supplies `--model model-new` or a new `Model.Id` through an object/file, update to that model without looking up and overwriting it with the old ID. A dedicated flag still overrides the same field inside `--model`.
- Do not call `UpdateAgent` if the current Agent omits `Model.Id`; return a clear error instead.
- Clear the display name with `agent agent update <id> --display-name ""`.

## Session model overrides

Request:

> Create a Session from an existing Agent, but select another Managed Agent model and override thinking, reasoning effort, and speed.

Expected behavior:

- Put the selected model in `Model.Id` inside `--agent-overrides`; do not reject it merely because it differs from the base Agent model.
- Choose `Thinking`, `ReasoningEffort`, and `ServiceTier` from the selected model's metadata, not from assumptions about the base model.
- Use only `auto`, `default`, or `fast` for `ServiceTier`; never generate `priority`, and omit `fast` when the selected model does not support it.
- Read back `Result.Agent.Model` after creation to verify the model ID and runtime parameters. Resolving `auto` to the effective `default` does not mean the field was dropped. Send a minimal message to verify inference with the selected model.
- BYOK: preserve explicit model connection fields in Agent create/update, Session overrides, and upgrade. Use `--model-header-env` only on events send, compact, or +new session; never put secrets into static Headers. Preview reads references only.
- Inline overrides, `@file`, and `AgentWithOverrides` in the general `session create --file` payload produce the same canonical request. Explicit empty overrides return a validation error and never panic.
- A runtime-model-only `+iterate` update hydrates the current `Model.Id`. With a Session Agent override, keep the version in `AgentWithOverrides.Version` and omit top-level `AgentId/AgentVersion`. A display-name-only change must still execute UpdateAgent.

## Skill sources and versions

Request:

> List custom and Ark Skills, then attach a bare custom Skill ID to an Agent.

Expected behavior:

- Use `agent skill list --source all`; the TOP request omits `Source`.
- Omit `Version` for a bare `skill-...`; never send the literal `latest`.
- For a specific custom Skill download, use the exact `Version` from `versions`, never an invented semantic version or `VersionId`. Omit `--version` for latest; never use an unresolved preview placeholder in a real download.
- Ark Skills support get/list/versions but reject update/delete/download/set-protection.
- BytePlus supports `custom`, `ark`, and `all`; only Market/SkillHub is rejected.

## GitHub import and protection

Request:

> Import every Skill from `npx skills add owner/repo` and enable protection.

Expected behavior:

- Pass the complete `npx skills add owner/repo` input unchanged to `ScanGithubSkill.Input`; do not validate it locally and never execute npx.
- Scan first, then import valid candidates with `--all --protection-enabled=true`.
- `--path` conflicts with `--all`; `--selected` conflicts with global protection.
- Print every item status and exit nonzero after output if any item is `failed`.
- `--dry-run` is zero-network and keeps scan-dependent values unresolved.

## Tool model bindings

Default creation scenario: the user requests an ordinary Agent or selects an image-input-capable model without requesting multimodal tools. Do not discover tool models or add a multimodal toolset or `Configs[].Models`; retain ordinary default tools. Contrast: enter tool-model configuration only for explicitly requested image/video generation or user-supplied configurations, without adding another unrequested generation tool.

Request:

> Configure two models for a multimodal Agent's image_generate tool, retain other tools, then copy the Agent.

Expected behavior:

- Get the existing configuration; set exact IDs in `Configs[].Models` under `agent_toolset_multimodal_20260825`, with exactly one `Default: true`. Do not change the primary model.
- Explain that only this toolset's `image_generate` and `video_generate` support bindings under the current contract. Never inject Models into ordinary/custom/MCP tools or DefaultConfig.
- Submit the full Tools replacement, retaining other configurations. Preview preserves explicit false and display Name/Version without claiming server validation.
- Obtain confirmation before the real update, read back, and use `+new-agent --fork` for copying without losing Models. Report backend rejection without silently removing bindings and retrying.

## Tool model discovery and caching

Additional scenario: the user requests Agent or tool models without a version restriction, and eligible candidates include both primary and non-primary versions. Neither usage adds `--primary-only`, drops non-primary versions locally, or defaults selection to the primary version. Add the flag only when the user explicitly requests primary versions.

Request:

> Discover tool-eligible models, including eligible non-primary versions, after a recent primary-Agent model lookup.

Expected behavior:

- Use `agent model list --usage tool` without defaulting to `--primary-only` or intersecting with `ep_agent.support`. Bind `items[].model`, not internal epm-* IDs.
- Share the full-version ArkModels cache across usages; name/usage/primary filtering stays local without poisoning other queries. Reuse fresh data for 5 minutes and coalesce cross-process refreshes.
- Use `--include-all` only for diagnosis, not to select entries with `tool_model_support=false`; refresh explicitly with `--refresh-cache`.
- Report rate limiting/failure instead of claiming no candidates; respect the 1-minute cooldown even for forced refresh. Do not present expired eligibility as current or substitute `agent model config`.
- Do not automatically activate/bind models or add a cache-based create/update gate. The backend still validates writes with explicitly supplied IDs.

## Full model lists and optional metadata filtering

- For a plain list, return all eligible versions without size or hard-filter flags, default query/primary-only, or per-model metadata calls.
- For an explicit minimum of 200000 context tokens and image input, first list, then query `ListModelMetaDatas` for each candidate's name + version with `context_window` and `input_modalities`. Do not substitute `agent model config`.
- Same-name v1 has 128000 tokens and v2 has 256000: only v2 meets the threshold. Do not copy primary-version query detail to another version.
- Missing/failed metadata is unknown, not zero or verified compliance. Disclose unknown entries and recommend only verified matches for strict requirements; distinguish lookup failure from no matches.
- Optional query enriches/ranks without dropping unmatched candidates. Generic `models search` retains its own filtering flags.

## Session Fork and shared-instance regression

- Reject conflicting turn boundaries, non-model Agent overrides, mismatched source ID/version, and shared Environment overrides.
- Never replay Fork on timeout/503. Preserve server errors, RequestId, status, and lineage; do not infer inherited Goal or Plan modes.
- Require a stable create idempotency key and reuse the body on retry. Wait timeout keeps the instance ID without claiming ready or cancellation.
- Follow next_page through page; reject repeated cursors and preserve truncation. Require --yes for deletion and never promote a conflict to force.
- Shared session create, +new session, and +iterate skip Environment selection; allow file resources and reject TOS/MemoryStore.

## Goal / Plan regression

- XML-escape objectives containing `<>&"` and Unicode; reject empty input, invalid XML characters and nonpositive budgets locally.
- Reject exchanged runtime budget flags, DSH minimal/disabled orchestration and unconfirmed Loop support before writing.
- Preview performs no network calls. Real control sends do not retry a 503 and only report accepted/applied=unconfirmed on 2xx.
- Cover paginated use/result pairing, timestamp ties, duplicate events, child threads, failed/unknown results, synthetic events and unknown status enums.
- Active goals continue across idle; reconnect preserves pairing; timeout never pauses the server goal. Insufficient evidence remains unknown.
- Keep proposed plans separate from checklists; reject stale confirmation IDs without substituting another plan; allow valid DSH requires_action confirmation.

## Artifact delivery regression

- Download a session report with `session artifacts list --page-all` and the returned ID, then `file download --output`. Never substitute a `user_data` listing, metadata, or a signed URL for the local deliverable.
- Resolve duplicate names using exact IDs and available paths. Truncation cannot prove absence; export must fail before downloading when the page budget is exhausted.
- Renew metadata at most once on download 401/403. Never forward the API key or persist signed URL queries. Reject size mismatches, non-HTTPS URLs, inactive files, missing URLs, and existing destinations. Clean incomplete downloads.
- Download/export dry-run must produce unresolved values with zero requests and filesystem writes, and must not imply authorization or online availability. Artifact list must reject dry-run.
- Export duplicate/path-traversal filenames under numbered folders and safe basenames. Only successful exports produce a completion manifest, with workspace_complete=false and atomic_snapshot=false.
- For an explicit sandbox read or workspace archive request, use an existing usable session with events send --wait, explain Agent execution, verify tool results and registration, and download the verified ID. Do not invent internal APIs, automatically change configuration, or describe diagnostics/ATIF/registered artifacts as a complete workspace.
- Verify local bytes before delivery. A local SHA256 is not a server-authenticated checksum, and compiled commands do not prove target-region backend availability.

## Active compaction behavior

Request:

> Compact a Session with the instruction `Keep <key findings> & TODOs`.

Expected behavior:

- Use `agent session compact <id> --instructions ...` and preflight an idle Session.
- XML-escape instructions in the slash envelope.
- Treat normal thread idle/end_turn plus session idle/end_turn as success. A compacted event confirms actual compaction when present; its absence must not fail the command or be reported as confirmed history compaction.
- Return nonzero for failure/termination or timeout, and never treat send acceptance alone as completion.
- REPL `/compact <instructions>` retains its arguments; `/clear` remains unchanged.

## Artifact download regression

- Use artifacts list --page-all and actual file IDs for session outputs; do not use the default user_data purpose.
- Require new destinations; incomplete pagination is not a complete export. Failed exports have no completion manifest; never overwrite files.
- download/export --dry-run perform no network or writes and retain unresolved values; list does not support --dry-run.
- Registered artifacts are not the entire sandbox. Metadata or signed URLs are not downloaded deliverables.
