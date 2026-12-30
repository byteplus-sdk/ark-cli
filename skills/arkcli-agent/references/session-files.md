# Session and Files

### Artifact download and workspace delivery

Final deliverables belong in `/mnt/session/outputs/`; `/workspace` is a working directory. Registered outputs use Files `purpose=agent`, not the default `user_data` of `file list`.

```bash
arkcli agent session artifacts list <session-id> --page-all --format json
arkcli agent file download <file-id> --output ./report.pdf --format json
arkcli agent session artifacts export <session-id> --output ./session-artifacts --page-limit 100 --format json
```

- Listing uses `GET /files?scope_id=<session-id>&purpose=agent`, defaults to one page of 100, and follows `last_id` with `--page-all` (default budget 10 pages). `--after` resumes within the same session. Only `listing_complete=true` means traversal from the first page finished; active sessions may produce more files later.
- Locate files by returned `id`, `filename`, and `description` when available. Resolve duplicate names by ID rather than choosing the first. Mounted files use the session copy ID from `resources get --mount-path/--file-id`. Distinguish truncated listings, pending registration, expiry/deletion, and files still in `/workspace`.
- Download fetches fresh metadata with `X-Ark-PreSignedURL-ExpiresAfter: 86400`, then downloads `download_url` over HTTPS without the API key. It renews the link once on 401/403 and rejects changed identity, size, or filename. Missing URLs fail explicitly; never guess a content route or TOS URL.
- `--output` is required, its parent must exist, and existing files/directories are never overwritten. Downloads verify metadata bytes and return a local SHA256, not a server-certified checksum. Each file is limited to 1 GiB. Failed temporary downloads are removed.
- Export automatically traverses all pages and fails before downloading if the page budget is insufficient. Numbered folders preserve duplicate basenames and prevent remote path traversal. `manifest.json` records IDs, original filenames, relative paths, sizes, and local SHA256 values without signed URLs. Failed exports keep completed files but no completion manifest; retry into a new directory. An empty listing produces an empty manifest, not proof of an empty workspace.
- Download and export support leaf-local `--dry-run` with no network or writes. Lists, URLs, sizes and destination availability remain unresolved. The read-only artifact list does not support `--dry-run`.
- Deliver actual local files after checking successful output and the manifest. Identify the CLI host when it is remote; neither sandbox paths nor expiring signed links are local deliverables.

`session resources list/get/add` are data-plane commands and accept explicit `--api-key` / `--base-url`. An explicit URL requires an explicit key and must target the MA data plane, not the BYOK model's BaseUrl. With only an explicit key, use the standard MA endpoint for the current product, Region and environment, not a plan route. Control-plane authentication for `session create/get` is unchanged.

## Env / Session

### Session Fork and Shared Instances

`agent session fork <session-id>` uses the Open data plane and requires a confirmed Codex or DeepSeek Harness source. `--after-turn-id` and `--before-turn-id` are exclusive; omit both to fork the latest completed main-thread turn. Optional inputs include `--title`, tag and initial-event arrays, existing environment references/overrides, and model-only `--agent-overrides`. Objects use Open snake_case JSON/YAML or `@file`; agent ID/version must match the source snapshot. Inline resource creation is not supported by Fork.

```bash
arkcli agent session fork <session-id> --after-turn-id <turn-id> --dry-run
arkcli agent sandbox-instance create --name <name> --environment-id <env-id> --idempotency-key <stable-key> --wait --timeout 300
arkcli agent sandbox-instance get <sbi-id>
arkcli agent sandbox-instance list --status ready --page-all
arkcli agent session create --agent-id <codex-agent-id> --sandbox-instance-id <sbi-id>
```

Fork has no idempotency guarantee and is never automatically retried. Query after an uncertain result before resending. Preserve the returned status and forked_from lineage; Goal and Plan modes are not inherited. Shared Fork retains the original instance and cannot override Environment.

Sandbox instances support create/get/list/update/delete. Create requires an explicit stable idempotency key; reuse the same key and body for the same request. `--wait` reports actual ready/failed states; timeout retains the instance ID with `wait_status=timeout` and does not cancel creation. Lists use page/next_page and preserve next_page when the page budget is exhausted. Updates accept description/metadata/expires-at; deletion requires `--yes`, with `--force` for running or queued work. Neither expires_at nor ttl_seconds promises automatic deletion.

`session create/list`, `+new session`, and `+iterate` accept `--sandbox-instance-id`. Shared creation skips automatic environment selection, rejects environment references/overrides, and permits only file resources, not TOS or MemoryStore mounts. The server atomically validates ready state, Codex runtime, tenant, project, and feature access; DSH support does not imply shared-instance support. Shared responses may omit EnvironmentId: never substitute the instance or template ID. Files are shared but session credentials remain independent. Deleting a session does not delete the instance or shared directories; preserve server runtime-JWT restrictions.

### Session Project Consistency

When creating a Session through `session create`, `+new session`, or `+iterate`, the selected Agent, Environment, and other project-scoped dependencies must belong to the same Project as the Session. Overrides do not waive this requirement.

- Check the selected Platform profile's project context with `auth status`, then verify actual `ProjectName` values from resource list/get responses. `account-wide` is a query scope, not a concrete Project or proof that returned resources share one.
- If the target Project is unresolved, ownership is missing, or projects conflict, perform the relevant read or ask the user before creating. Do not infer ownership from names, account membership, visibility, or creation time. Do not invent a ProjectName for resources without project ownership.
- Filter Environment candidates to the same Project before selecting, and explicitly pass `--environment-id` (or `--env-id` where supported). Do not rely on the latest account-wide environment. If no same-Project candidate exists, obtain confirmation to create one in the target Project instead of borrowing another project's resource.
- Create with a verified project-scoped Platform profile. If none exists, follow the Profile skill; do not silently change the global default or invent a global `--project-name`. Read the Session back to verify its project and bindings; a successful preview does not establish project consistency.

```bash
arkcli agent env create --name arkcli-<domain>-env-<timestamp> --config '{Type: cloud, Networking: {Type: unrestricted}}' --format json
arkcli agent session create --agent-id <agent-id> --environment-id <env-id> --title arkcli-<domain>-session-<timestamp> --format json
arkcli agent session get <session-id> --format json
```

Session operations follow OpenTOP; Session resources/events/threads traverse the data plane directly.

When creating a cloud environment online, an explicit `Networking: {Type: unrestricted}` must be specified; only `{Type: cloud}` will be validated by the backend as missing `config.networking`.

### Session TOS Resource

A Session can mount an existing TOS directory at creation time. The CLI appends a resource with `Type=tos`, `TosBucket=<bucket>`, and `TosKey=<prefix>/`.

Use `--tos-path` only when the user explicitly asks for a TOS mount and provides the location. If the user asks for a mount without a location, request the complete `tos://<bucket>/<prefix>/` value instead of guessing it.

```bash
arkcli agent session create \
  --agent-id agent-xxx \
  --environment-id env-xxx \
  --tos-path tos://my-bucket/analysis/ \
  --format json
```

The protocol may be omitted as `my-bucket/analysis/`. The value must identify a directory: the prefix must be non-empty and end in `/`. Values such as `tos://bucket/`, `bucket`, or `bucket/path` fail local validation. If `--resource` is also provided, the TOS resource is appended to that array.

`arkcli +new session` and `arkcli +iterate` support the same flag. It mounts an existing directory; it does not create a bucket, upload objects, or grant access. Confirm that the account has TOS access and permission to read the bucket and prefix.

### Environment Setup Script

An Environment initialization script is stored in `Config.SetupScript`. Pass the script directly or use `@` to read a local file:

```bash
arkcli agent env create \
  --name arkcli-analysis-env \
  --config '{Type: cloud, Networking: {Type: unrestricted}}' \
  --setup-script @./bootstrap.sh \
  --format json
```

`--setup-script` overrides `Config.SetupScript`. Complex configuration can still be supplied with `--config @./env.yaml` or `--file`. The CLI normalizes common lower-case and snake-case fields such as `setup_script` and `networking` to the OpenTOP request shape.

### Session Overrides

Before overriding runtime parameters, query the target model's [parameter metadata](model-config.md). Query again when changing models; do not inject defaults automatically.

A Session may override an existing Agent or Environment for that Session only. Non-null fields such as Agent `System`, `Tools`, `McpServers`, `Skills`, and `Multiagent`, and Environment `Config`, use the service's replacement semantics. Supply complete arrays instead of expecting them to merge with the base Agent.

```bash
arkcli agent session create \
  --agent-id agent-xxx \
  --environment-id env-xxx \
  --agent-overrides '{model: {id: dola-seed-2-1-pro-260628, thinking: enabled, reasoning_effort: low, service_tier: auto}, Tools: [...]}' \
  --environment-overrides @./environment-overrides.yaml \
  --format json
```

`--agent-overrides` maps to `AgentWithOverrides`; `--environment-overrides` maps to `Environment`. If an override omits `Id`, the CLI fills it from `--agent-id` or `--environment-id`. These are one-of request variants, so the CLI removes the corresponding `AgentId`/`AgentVersion` or `EnvironmentId` from the final request. Do not use `--agent` and `--agent-overrides` together. `arkcli +new session` and `arkcli +iterate` accept the same override flags.

`AgentWithOverrides.Model` supports `Id/Provider/Protocol/BaseUrl/Headers/TokenLimits/InputModalities` and `Speed/Thinking/ReasoningEffort/ServiceTier`. Explicit connection fields are no longer filtered. See [BYOK](byok.md) for types, omission semantics, and request credentials. Use the selected model's capabilities; do not invent defaults or equate persistence with successful inference.

The same model-structure normalization applies to `--agent-overrides`, `--agent-overrides @file`, and `AgentWithOverrides` supplied through the general `session create --file` payload. Explicit empty values such as `--agent-overrides=` or `--environment-overrides=` are invalid; ArkCLI returns a validation error and does not create a Session.

### Environment Status Filtering

Currently, `arkcli agent env list` **does not support the `--status` flag**. Do not generate the following command:

```bash
arkcli agent env list --status active
```

`ListEnvironments` does not support a `Status` filter field either; the `Environment` objects only have an optional `ArchiveTime`.

To filter by status, fetch the full list first, then filter locally using the AI Agent in the `arkcli` CLI:

```bash
arkcli agent env list --page-all --format json
```

- `ArchiveTime` is non-empty: `archived`
- `ArchiveTime` is empty or missing: `active`
- Although the frontend domain type reserves `updating`, no reliable field is available for this state; do not claim support for `updating`.
- Do not filter based on the default page; status filtering must be combined with `--page-all`, and be mindful of the global `--page-limit` affecting the results.

`--page-all` defaults to `Limit=100`, and the next page is fetched using `NextPage` in the response. `--page-limit` limits the number of pages to request, not the number of results.

## Other resources at Session creation

Complex resources belong to `session create --resource`, not the file-only `session resources add`. For an already selected memory store, use an array such as `[{Type: memory_store, MemoryStoreId: ms-xxx, Name: user-memory}]`. Canonical field names are PascalCase and type values remain snake_case. The current CLI also normalizes supported aliases such as `memory_store_id`; snake_case is not inherently invalid. For a required-field error, inspect nesting, the real ID and the local Preview payload rather than guessing fields or creating a substitute resource.

## Diagnostics and export

- Use `arkcli +debug <session-id> --format json` for a known Session. Distinguish running, failed and waiting-for-confirmation states from the returned Session/events/resources/threads. Warnings indicate partial retrieval failures, not empty data.
- On an explicit export request, use `arkcli +export <session-id> --output ./session-diagnostics.tar.gz`. This packages CLI-visible diagnostics, not a complete workspace, memory store or environment snapshot. Explain the manifest/notes, event count and warnings.
- The archive lives on the CLI host. Inspect potentially sensitive messages/code/business data before delivery; a remote sandbox path is not a file on the user's computer. Do not automatically upload or publish diagnostics.

## Files and Session Resources

### Inspect Mounted Resources

Read `agent session get <session-id>`, then `agent session resources list <session-id>`. Use `resources get` with the resource/file ID or mount-path selector from its help for a single item, `agent file get <file-id>` for metadata, and `agent file download` for content. Mounted resources are not a Sandbox directory tree. Use the explicit session workflow below for sandbox reads and packaging, never internal storage APIs.

For memory mounts, use the returned store ID with `agent memory-store get`, `memories list`, and `memories get --view full`. The default basic view excludes content. After a path update, use the returned ID and Path instead of assuming the old ID remains valid. Never connect to OV internal storage or bypass resource/account authorization.

- Upload local files to the Files API: `arkcli agent file upload --path ./data.csv --purpose user_data --wait-active`.
- Register with URLs/TOS: `arkcli agent file upload --url https://... --purpose user_data` or `--url tos://bucket/path/file --tos '{bucket: b, prefix: arkfiles/}'`.
- `agent file upload/delete` support command-local `--dry-run`. It emits a zero-network `preview.v1` plan and never uploads, polls, or deletes. Delete preview does not require `--yes`; real deletion still requires explicit confirmation and `--yes`.
- Preprocess for videos/special files can include `--preprocess-configs`; an expiration time can be specified with `--expire-at <unix-seconds>`.
- Wait for upload completion: `arkcli agent file wait <file-id>`.
- List existing files: `arkcli agent file list --purpose user_data --limit 20`. Use `arkcli --page-all agent file list` for full traversal, with `limit=100` and fetching `has_more + last_id -> after` for subsequent requests.
- When a user provides a local path and wants to mount it to an existing session, complete the following steps:

```bash
arkcli agent session resources add <session-id> --path ./data.csv --mount-path data.csv
```

This involves uploading the file, waiting for it to become active, and then adding the session resource.
The `session resources add --path` command supports passing related parameters: `--purpose`, `--tos`, `--preprocess-configs`, `--expire-at`, `--wait-timeout`, and `--wait-interval`.

Boundaries:

- `session resources add` currently only supports `type=file`, `file_id`, and `mount_path`, and does not support the more complex `github_repository`/`memory_store` parameters in PRD.
- The backend automatically prepends `mount_path` with `/mnt/session/uploads/`. The CLI will warn about this in stderr, but will not modify the user-provided path; for example, if the path is `reports/data.csv`, the final path becomes `/mnt/session/uploads/reports/data.csv`. Avoid providing `uploads/` or paths containing `..` to avoid overwriting or invalid paths.
- `resources get <session-id> <resource-id>` and `--resource-id` use the exact resource GET. `--file-id` and `--mount-path` search paginated resources. A page-limit truncation cannot establish uniqueness or absence and returns an explicit error. `resources list` accepts `--limit` (1..1000), `--after`, and global `--page-all`; feed `next_page` into `after` for the same session. Diagnostic exports also paginate resources and preserve truncation warnings.
- Currently, the data plane does not have native resource update/delete capabilities; the CLI remains unsupported.
- After `session resources add`, the backend copies the source file to the session-managed uploads path. Therefore, the `file_id` seen in `resources list` may differ from the source `file_id` passed during the addition.
- Do not use ArkBFF/NodeBFF to fetch files; the CLI only connects directly to `/api/v3/files` for the data plane.

### Artifact download and workspace delivery

Final deliverables belong in `/mnt/session/outputs/`; `/workspace` is a working directory. Registered outputs use Files `purpose=agent`, not the default `user_data` of `file list`.

```bash
arkcli agent session artifacts list <session-id> --page-all --format json
arkcli agent file download <file-id> --output ./report.pdf --format json
arkcli agent session artifacts export <session-id> --output ./session-artifacts --page-limit 100 --format json
```

- Listing uses `GET /files?scope_id=<session-id>&purpose=agent`, defaults to one page of 100, and follows `last_id` with `--page-all` (default budget 10 pages). `--after` resumes within the same session. Only `listing_complete=true` means traversal from the first page finished; active sessions may produce more files later.
- Locate files by returned `id`, `filename`, and `description` when available. Resolve duplicate names by ID rather than choosing the first. Mounted files use the session copy ID from `resources get --mount-path/--file-id`. Distinguish truncated listings, pending registration, expiry/deletion, and files still in `/workspace`.
- Download fetches fresh metadata with `X-Ark-PreSignedURL-ExpiresAfter: 86400`, then downloads `download_url` over HTTPS without the API key. It renews the link once on 401/403 and rejects changed identity, size, or filename. Missing URLs fail explicitly; never guess a content route or TOS URL.
- `--output` is required, its parent must exist, and existing files/directories are never overwritten. Downloads verify metadata bytes and return a local SHA256, not a server-certified checksum. Each file is limited to 1 GiB. Failed temporary downloads are removed.
- Export automatically traverses all pages and fails before downloading if the page budget is insufficient. Numbered folders preserve duplicate basenames and prevent remote path traversal. `manifest.json` records IDs, original filenames, relative paths, sizes, and local SHA256 values without signed URLs. Failed exports keep completed files but no completion manifest; retry into a new directory. An empty listing produces an empty manifest, not proof of an empty workspace.
- Download and export support leaf-local `--dry-run` with no network or writes. Lists, URLs, sizes and destination availability remain unresolved. The read-only artifact list does not support `--dry-run`.
- Deliver actual local files after checking successful output and the manifest. Identify the CLI host when it is remote; neither sandbox paths nor expiring signed links are local deliverables.

**Sandbox reads and whole-workspace export:** no public arbitrary sandbox filesystem or directory-export API is confirmed. For an explicit user request, use the existing session and its `read/glob/bash` tools. This runs the Agent and creates events/usage. Verify the session is usable and does not interrupt other work; do not create or switch sessions automatically.

```bash
arkcli agent session events send <session-id> \
  --text 'List /workspace and read /workspace/README.md without modifying files.' --wait
arkcli agent session events send <session-id> \
  --text 'Archive the current /workspace to a new /mnt/session/outputs/workspace-export.zip. Do not overwrite outputs or follow symlinks. Report included, excluded and failed paths and the archive path.' --wait
arkcli agent session artifacts list <session-id> --page-all --format json
arkcli agent file download <verified-archive-file-id> --output ./workspace-export.zip --format json
```

Use the user's actual paths and scope. Check tool results, completion, and Files registration before downloading; an Agent message alone does not prove success. An unregistered single file can be copied by the Agent into a new outputs path. Missing permissions, terminated sessions, and running work require an explicit explanation, not internal `/v1/inner` APIs or automatic configuration upgrades.

Artifact manifests explicitly set `workspace_complete=false` and `atomic_snapshot=false`. `+export` exports diagnostics; trajectory export exports ATIF. Neither substitutes for artifact/workspace delivery. Command availability and offline preview do not prove the target BytePlus region/account has the corresponding backend capability.

## Goal and Plan

These commands require a confirmed Codex or DeepSeek Harness session. Loop is not enabled. DSH `minimal` and disabled orchestration features are rejected.

```bash
arkcli agent session goal set <session-id> --objective 'Complete and verify the task' --token-budget 100000
arkcli agent session goal set <dsh-session-id> --objective 'Complete and verify the task' --max-goal-rounds 10
arkcli agent session goal pause <session-id>
arkcli agent session goal resume <session-id>
arkcli agent session goal clear <session-id>
arkcli agent session goal get <session-id>
arkcli agent session goal wait <session-id> --timeout 300
arkcli agent session plan enter <session-id> --objective 'Propose an implementation plan'
arkcli agent session plan get <session-id>
arkcli agent session plan confirm <session-id> --plan-event-id <latest-event-id> --objective 'Implement the reviewed plan'
arkcli agent session plan exit <session-id>
```

`token-budget` is Codex-only; `max-goal-rounds` is DSH-only. Each write sends one XML-escaped, text-only `user.message`, without automatic retry. Write commands support zero-network `--dry-run`. Output is `status=accepted, applied=unconfirmed`: inspect subsequent runtime events before claiming application. A 2xx response can precede a semantic rejection and an unchanged goal.

Goal reads pair main-thread `update_goal` use/result IDs and preserve raw JSON, `raw_status`, event IDs and timestamps. Missing structured evidence is `unknown`, not “no goal”; do not assume DSH emits the Codex goal shape. Only an explicit `goal:null` establishes an observed empty goal. Synthetic events update state but are not model tool calls. All results are observations, not authoritative snapshots.

Goal waiting polls all event pages, overlaps the last persisted timestamp, deduplicates events and retains pairing state across network reconnects. A turn becoming idle does not end a Goal wait. Completion, pause, blocked/budget states or explicit clearing can end it. Local timeout returns `wait_status=timeout` and does not pause the server goal. Incomplete pagination is an error.

Plan output separates mode, proposed plan and checklist, with individual evidence. Unknown mode stays unknown; a checklist is not approval. Confirmation must name the latest plan event (Codex proposed_plan message or DSH plan-review question); server stale/conflict errors remain intact. DSH confirmation can be valid during `requires_action`. Exit alone only changes mode; an objective requests implementation. Session Fork does not inherit Goal/Plan runtime modes.

## File example

> `file upload --purpose user_data` enforces Files API MIME restrictions (for example PDF and PNG/JPEG, not `text/csv`); `session resources add --path` also defaults `--purpose` to `user_data`, so pass `--purpose agent` when mounting arbitrary workspace files such as CSV.

```bash
arkcli agent file upload --path ./report.pdf --purpose user_data --wait-active --format json
arkcli agent session resources add sess-xxx --path ./sales.csv --purpose agent --mount-path sales.csv --format json
```


## Environment Networking Blacklist, SandboxInstance Runtime, and TurnObservation

- **Environment networking**: `agent env create/update` supports `--networking-type limited|unrestricted`, `--allowed-host`, and `--denied-host` (`DeniedHosts` / `denied_hosts`). `--denied-host` is only valid with `unrestricted` and `--allowed-host` only with `limited`; `update` re-validates mutual exclusion after merging with the existing Environment config, so switching modes requires explicitly clearing the conflicting host list.
- **SandboxInstance create flags**: `agent sandbox-instance create` supports `--runtime loop|codex|dsh` and `--expiration-policy pause|delete`.
- **Session turn observation**: `agent session get <session-id> --include-turn-observation` returns a degradable `TurnObservation` snapshot (`Status` may be `complete`, `not_found`, or `unavailable`; `OpenTurns` is `null` when unknown and `[]` when confirmed idle).
