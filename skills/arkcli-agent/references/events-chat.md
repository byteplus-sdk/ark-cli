# Events and Chat

## Tool result retries

`agent session events send <session-id> --event @result.json --event-id <original-id>` sets one stable event ID. An existing ID must match; the flag cannot target a batch. IDs supplied in raw event objects are preserved. Sends use one attempt, without automatic retries for 400/409/503. If explicitly replaying a result, retain the original event ID, tool/custom-tool use ID, and unchanged content. Do not change content under the same ID or generate a new ID for the same result. Codex and Loop differ for in-flight and repeated requests; preserve the original error and RequestId rather than treating every conflict as transient.

`+new session --message` (or non-TTY stdin) returns exit code 5, `agent_execution_failed`, when the turn fails, including failures recovered through event-list backfill. Creating a Session does not prove successful model execution. `+iterate` shares this turn-wait behavior. Use the Session ID and sent cursor in the error to investigate; do not automatically recreate the Session or resend the message.

## Event/Chat Experience

### Starting without conversation history

Check `arkcli --version` and the loaded Skill source; upgrading the binary does not automatically refresh installed Skills. Follow shared authentication checks and verify account, project, environment and an MA-compatible key/profile. Never copy resource IDs or credentials from examples. Read a supplied Session with `session get`; otherwise query `session list` and confirm the intended target rather than choosing among multiple candidates. Follow session-files.md for authorized resource creation. Before sending, confirm the Session is not already running or upgrading so another turn's terminal event is not mistaken for this request's completion.

### Send versus execution exit status

Without waiting, exit 0 only means the message was accepted. `events send --stream`, `--wait`, and `--poll`, including SSE timeout recovery polling, check the turn outcome: failed/terminated execution or a non-normal stop reason such as `retries_exhausted` returns exit 5 with `agent_execution_failed`. The error includes the Session ID and sent cursor and states that the message was accepted; do not automatically resend it. Original error events remain in the event output.

A single tool/model attempt with `is_error=true` does not fail the turn if execution recovers. `requires_action` remains a confirmation boundary, neither failure nor task completion. Read-only `events list/stream` and `+tail` keep their existing exit semantics. Use `--format jsonl`, not `--format json`, for machine-readable streaming.

`session.error.error.retry_status.type=retrying` means the server is retrying: keep waiting, never resend the user message. A later normal `end_turn` is not a failed turn. Exhausted/terminal errors and abnormal terminal states still fail; missing retry_status retains conservative legacy handling. A timeout is not success. Consume backfill in server `order=asc` order, deduplicating without sorting by ID/timestamp or inferring cursor order from IDs.

Choose the entry point based on whether the user expects an Agent reply:

Internal waiting locates the last persisted event ID across list pages and skips its history. If the boundary is not yet persisted, keep waiting rather than accepting an old idle. Transient delta frames are not list cursors. Session-level waiting continues past thread idle to receive usage and the Session terminal event. Raw `events list --after` remains subject to the server contract; do not assume every returned event is new.

| Scenario | Preferred Entry | Completion Requirement |
| --- | --- | --- |
| Create a Session and start a conversation | `arkcli +new session <agent-id> --message "..."` | The CLI follows events until a terminal state and prints the reply |
| Send a question to an existing Session | `agent session events send <session-id> --type user.message --text "..." --stream` | Open SSE and wait for `agent.message` and `idle` or another terminal state |
| Large payload (about 50 KiB or more) or long-running research/report task | `agent session events send <session-id> ... --poll` | Poll `events list` without opening a stream; for even longer work, send without waiting and poll in separate calls |
| Deliver an event without waiting | `agent session events send ...` | Use only when the user explicitly requests asynchronous delivery or a script is writing events |
| Observe an existing Session in real time | `arkcli +tail <session-id>` | Continue until a terminal state or explicit error |

### Event Deltas

The data plane `/events/stream` endpoint accepts repeated query parameters for low-latency incremental frames. Real-time CLI entries request these by default:

```text
event_deltas=agent.message&event_deltas=agent.thinking
```

For these event types, the service may return an `event_start`, one or more `event_delta` frames whose text is in `delta.content[].text`, and then the complete `agent.message` or `agent.thinking` event. Delta frames refer to their start frame through `event_id`.

Pretty output for `+tail`, `events send --stream`, `+new session`, and `+iterate` labels incremental text as `[agent delta #N]` or `[thinking delta #N]`, then reports the final event once without printing the same content again. `--raw` preserves the original frames; the lower-level `agent session events stream` command emits raw NDJSON.

If a service deployment does not yet accept delta parameters, request complete events only:

```bash
arkcli +tail <session-id> --no-event-deltas
arkcli agent session events send <session-id> --text "..." --stream --no-event-deltas
arkcli agent session events stream <session-id> --no-event-deltas
```

`events list` is a history endpoint and never sends `event_deltas`. Stream recovery uses the last cursor to fetch persisted complete events, and the CLI deduplicates stream/list deliveries by event type, ID, and delta content.

**When a user asks an Agent to analyze, answer, or perform work, plain write-only `events send` is not a complete workflow. Use `--stream` for short requests, `--poll` for large or long-running requests, or follow an asynchronous send with cursor-based `events list` polling or `+tail`.**

- `agent session list --agent-id <agent-id>` filters by Agent; the CLI sends `AgentIds` array via `ListSessionsForTop` contract.
- Session lists are paginated with `--page` for `PageNumber` and `--limit` for `PageSize`. Use `--page-all` for global pagination and `--page-limit` to control the maximum number of pages.
- `events send` sends events actively. Common usage:

```bash
arkcli agent session events send <session-id> --type user.message --text "Help me analyze this data" --stream
```

- `+new session` and `+iterate` use a reliable event channel: consume `/events/stream`, compensate with `/events?order=asc&limit=100&after=...` after a disconnect or transport failure, then reconnect. Stream and list events are deduplicated by ID. Completion requires `idle`, `requires_action`, `failed`, `terminated`, or another terminal state; exhausting reconnect attempts is an error, not success.
- `+tail` uses the same channel for pretty and raw output. Pretty output truncates noisy user/thinking payloads while preserving event IDs and omitted-character counts; use `--raw` or `--max-event-chars 0` for full content.
- A successful `events send` response means the event was accepted, not that the Agent replied. `--stream` follows the returned cursor through the reliable SSE channel. It streams for up to 120 seconds by default and then falls back to event-list polling for another 120 seconds; use `--wait-timeout` and `--wait-fallback-timeout` to adjust those stages. `--wait` remains a compatibility alias.
- `--poll` skips streaming and polls the event list until a terminal state. It is useful for long work or unstable streaming connections. The default interval is two seconds and can be changed with `--poll-interval`.
- `--stream`/`--wait` and `--poll` are mutually exclusive. Explicit `--stream` always opens SSE, including for payloads above about 50 KiB; only legacy `--wait` may return immediately for those payloads. `--raw` keeps complete machine-readable events; `--max-event-chars` affects display only and never changes the payload sent to the Agent.
- Prefer `events send --poll --wait-timeout <seconds>` within the host process budget. For asynchronous work or a timeout, use the read-only recovery procedure below. Running `events send --poll` again sends a new message, not a continuation of waiting.
- On a polling timeout or connection interruption, retry the read with the same cursor. Stop immediately for authentication, authorization, validation, entitlement, or other explicit business errors. Never report a timeout as successful completion.
- Run each step as a separate invocation: create or identify the Session, send the event, extract the cursor, poll events, and optionally fetch final Session metadata. If a write times out, inspect `session get/list` or `events list` before deciding whether to retry it.

- `--events` or `--file` can provide multiple events. Currently, the online data plane API accepts a single event at a time, so the CLI sends them sequentially in array order; this order is not guaranteed to be atomic. The response marks `transport=serial`, `atomic=false`, and the number of sent events. If a middle retry fails, the error points to the failed `event[index]` and the number of sent events.
- Do not interpret this CLI compatibility as the server supporting atomic batches; for business requirements that need atomic submissions, wait for server support for batch requests.
- Multiple events can contain different `type`s, and the CLI does not reorder them. For example, sending `user.message` before `user.interrupt` makes the server start the corresponding turn before handling the interrupt; when checking, see the original `user.message`, `user.interrupt`, and interrupted model request. `user.interrupt` must be sent when an active turn exists; sending it for idle sessions produces `session.error: no active turn to cancel`.

- `events list` exposes `--after/--before`, but these flags do not guarantee server-side event-ID filtering. Time conditions include `--since/--created-after/--created-before`; `--type` accepts repeated or comma-separated types. Do not filter out error events when recovering a turn. With `--page-all`, the default `limit` is `100`, following `next_page -> page`.
- `threads list` supports `--page-all` and `next_page -> page`. `resources list` does not have a pagination contract; do not fake page parameters.
- `events stream` outputs a human-friendly SSE data or NDJSON line.
- For a known Session ID, use `arkcli agent session compact <session-id> [--instructions <text|@file>] [--session-thread-id <id>]`. It preflights an idle Session, sends the frontend-compatible slash envelope, and waits after the final sent event cursor. Normal `session.thread_status_idle` and `session.status_idle` events with `stop_reason=end_turn` complete the manual command. `agent.thread_context_compacted` is optional confirmation that compaction actually occurred and may be absent when the backend has no compactable messages. Failure/termination events and timeouts return nonzero.
- `session compact` waits through SSE for 120 seconds by default; `--poll` uses event-list polling, and `--raw`/`--format jsonl` preserves raw events. `--dry-run` is a zero-network Workflow Client Preview of idle preflight, escaped payload, cursor wait, the two-idle success predicate, and the optional compacted confirmation event.
- REPL `/compact <instructions>` XML-escapes and forwards all instructions in `<command-args>`; `/clear` remains unchanged. Send acceptance alone does not complete the command, and idle-only completion must not be reported as confirmed history compaction.
- `+tail` outputs human-readable short lines by default, classifying them as `[user]`, `[agent]`, `[thinking]`, `[tool]`, `[tool_result]`, `[model]`, `[status]`, `[action]`, `[error]`, and `[outcome]`. For machine-readable output, use `+tail --raw`.
- `+debug <session-id>` reports `event_delta_count` and `event_delta_by_type` in addition to the event type summary, which helps verify whether the service actually returned incremental frames.
- `+chat <prompt>` retains the Responses API for quick dialogues, not entering Managed Agent.
- `+new session` is the Managed Agent session entry point (early PRD usage of `+chat` is understood as this command):
  - `arkcli +new session`: opens an interactive selector, first `ListSessions`, choose an existing session to enter REPL; or select `[New]` to `ListAgents`, `ListEnvironments`, and then `CreateSession` to enter REPL.
  - `arkcli +new session <agent-id> --environment-id <env-id>`: directly creates a new session and sends the first message or enters REPL.
  - TTY mode enters REPL.
  - Non-TTY stdin or `--message` is one-shot.
  - `/exit` exits, `/interrupt` sends `user.interrupt`.
  - `/compact` and `/clear` send `user.message` via slash envelope; do not judge backend completion based solely on successful transmission. Manual `/compact` completes on normal thread idle plus session idle. `agent.thread_context_compacted` is stronger confirmation emitted only when the service actually compacts and may be absent when there are no compactable messages. `/clear` follows the service-side event response. Both continue the REPL after completion.
  - `/allow [tool_use_id]` and `/deny [tool_use_id] [reason]` send tool confirmation.
- Scripts or non-interactive scenarios with known `session-id` should use `arkcli agent session events send <session-id>` or `arkcli agent session events stream <session-id>` or `arkcli +tail <session-id>` instead of the selector.
- `[All]` in the selector re-fetches sessions based on known states, ideally including terminated/archived sessions. If the backend introduces new state enumerations, they need to be updated synchronously.
- `[Create new agent]` in the selector currently redirects to `arkcli +new-agent "..."` without a natural language flow for agent creation within the selector.
- `events send` supports multi-modal convenient parameters:
  - `--image file-xxx` sends an image file source directly; `--image @./a.png` or `--image ./a.png` uploads the file via the Files API and waits for activation before sending.
  - `--document file-xxx` sends a document/PDF file source directly; `--document @./a.pdf` or `--document ./a.pdf` uploads the file via the Files API and waits for activation before sending.
  - Image content schema: `{type: image, source: {type: file, file_id: ...}}`.
  - Document/PDF content schema: `{type: document, source: {type: file, file_id: ...}}`.
  - `--image/--document` cannot be mixed with `--event/--events`; for manual event sending, the full content schema is used in `--event/--events`.
- Event-associated fields are validated by the CLI before sending, consistent with typed flags, `--event`, `--events`, and `--file` behaviors:
  - `user.custom_tool_result` must include `custom_tool_use_id` (typed flag: `--custom-tool-use-id`). It is not a global required field for all events but is semantically required for custom tool results; otherwise, the results cannot be associated with the specific custom tool call.
  - The service once incorrectly allowed events without this field and filled it with an empty string; do not rely on this compatibility. The CLI fails fast on requests without `custom_tool_use_id`, preventing the generation of orphaned events; the server should also reject such requests.
  - The CLI only validates non-null fields; the existence of IDs, session membership, and processing status are determined by the server.
  - `user.tool_confirmation` must include `tool_use_id`, and `result` can only be `allow` or `deny`.
  - `user.tool_result` is allowed only for `self_hosted` environments. Real execution checks `Config.Type` via `GetSession -> GetEnvironment`; `--dry-run` does not perform that read and does not prove the constraint is satisfied. Real execution and the server remain authoritative.
  - Raw payload can use snake_case; the PascalCase alias is normalized to snake_case before sending.

### Read-only recovery after send

Keep the Session ID, the persisted user event ID returned by send, and the send time. Recovery reads only; it never resends the message.

1. Run `arkcli agent session events list <session-id> --order asc --limit 100 --page-all --page-limit 10 --format json`. Check `next_page` for incomplete pagination and increase the page budget when appropriate.
2. Locate the exact sent event ID in server order and discard that event and all preceding history. Even when supplying `--after`, perform this check. Never sort or compare IDs/timestamps to infer the boundary.
3. If the ID is missing, do not accept an old idle: persistence may lag or pages may be missing. Retry reads within a bounded deadline, then report an unconfirmed result. Without a sent ID, use time, original text and thread to identify a unique user event; ambiguity requires clarification, not choosing the latest event or resending.
4. Consume only subsequent complete events in server order, deduplicate by type + id, and preserve seen identities and failure state between reads. Transient delta frames are not persisted cursors. Session success requires the current turn's normal session.status_idle/end_turn and reply, not thread idle alone; retain usage. Retrying can recover; exhausted/terminal/unknown legacy errors remain conservative failures. Requires_action is pending confirmation.
5. Read every 2-5 seconds within the total budget. On timeout, report the last state and sent ID. Session metadata showing idle, or exit 0 from read-only +tail/events stream, does not prove this turn succeeded.

### Remote tool confirmation

When a remote Agent requests confirmation under `always_ask` or another policy, `requires_action` means waiting for the user, not successful execution. Present the actual pending tool name, redacted arguments, target, and side effects. Obtain an explicit allow/deny decision through the host, then send `user.tool_confirmation` to the same Session with the event's real `tool_use_id` and `result`. In non-TTY environments, do not treat the REPL `/allow` command as a shell command or default to allow without user input.

Authorize only this tool invocation; do not silently relax the Agent's persistent policy. Continue observing the turn's terminal outcome after confirmation: acceptance is not tool success. Remote tool consent and the calling CLI's write confirmation are separate authorization layers and do not replace each other.

### Custom tool result

`user.custom_tool_result` is used to return the result of a specific custom tool call, and it must include the corresponding `custom_tool_use_id`:

```bash
arkcli agent session events send <session-id> \
  --type user.custom_tool_result \
  --custom-tool-use-id <custom-tool-use-id> \
  --content "tool output" \
  --format json
```

Equivalent structured event:

```json
{
  "type": "user.custom_tool_result",
  "custom_tool_use_id": "ctu-xxx",
  "content": [{"type": "text", "text": "tool output"}]
}
```

Sending without or with an empty `custom_tool_use_id` results in a validation error and no invocation of the data plane API. Do not use `user.tool_confirmation`'s `tool_use_id` to replace it; they belong to different event types.


## permission_request_id, Self-hosted Hooks, and Multi-stage Tool Events

- **`permission_request_id` echo**: `agent +chat` automatically captures `permission_request_id` from `agent.tool_use` / `agent.mcp_tool_use` and echoes it on `/allow` and `/deny`. Raw submissions can pass `--permission-request-id` to `agent session events send`.
- **Self-hosted Hooks**: event rendering recognizes `span.hook` and `span.hook_result`; submitting `span.hook_result` via `events send` validates `point`, `hook_request_id`, `payload.status` (`ok|error|timeout|canceled`), and `user_input` `block`/`continue` rules.
- **Multi-stage tool_use dedupe**: `agent.tool_use`, `agent.mcp_tool_use`, and `agent.custom_tool_use` include a content digest in channel dedupe keys so later stages sharing the same `event_id` are not dropped.
