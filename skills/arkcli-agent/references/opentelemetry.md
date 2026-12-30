# Agent OpenTelemetry Export Destinations

Use `arkcli agent opentelemetry` to manage per-Agent external OTLP Traces and Metrics export destinations over data-plane `POST /api/v3/agents/{agent_id}/opentelemetry/*`.

## Commands

- `arkcli agent opentelemetry create <agent-id>`: create a destination. Requires `--state` (`enabled|disabled`), `--traces-enabled`, `--traces-endpoint-url`, and `--traces-headers` (`{}` explicitly clears). When configuring metrics, `--metrics-enabled`, `--metrics-endpoint-url`, and `--metrics-headers` are required.
- `arkcli agent opentelemetry get <agent-id>`: fetch the current destination and response `etag`. Only `header_names` are returned; credential values are never echoed.
- `arkcli agent opentelemetry update <agent-id> --if-match <etag>`: update with optimistic concurrency (`If-Match`). Changing a signal's `endpoint_url` requires explicitly submitting that signal's `headers`.
- `arkcli agent opentelemetry delete <agent-id> --yes [--if-match <etag>]`: delete the destination.
- `arkcli agent opentelemetry test <agent-id>`: send a synthetic OTLP trace probe and return `result`, `counts_known`, `accepted`, `rejected`, and `retryable`.

## Contracts and Safety

- **Per-signal credentials**: top-level shared `headers` are rejected; specify `traces.headers` and `metrics.headers` independently.
- **Metrics interval**: `--metrics-time` only accepts `1`, `2`, `4`, `12`, or `24` hours (defaults to 24 when omitted).
- **Redacted `--dry-run` preview**: `create`, `update`, `delete`, and `test` support `--dry-run`. All signal `headers` (including mixed-case keys from `--file`) are redacted fail-closed to `header_names`.
