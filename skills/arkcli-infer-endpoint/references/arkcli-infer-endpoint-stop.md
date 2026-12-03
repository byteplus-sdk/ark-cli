# arkcli infer endpoint stop

Stop an inference endpoint

When stopping a running endpoint for deletion, first obtain confirmation covering both the service interruption and permanent deletion. After `stop` succeeds, run `arkcli infer endpoint get <endpoint-id> --format json` and verify a deletable state before continuing. See the [delete procedure](arkcli-infer-endpoint-delete.md).

## Usage

```bash
arkcli infer endpoint stop <endpoint-id> [flags]
```

## Arguments

| Argument | Description | Required |
|----------|-------------|----------|
| `<endpoint-id>` | The ID of the endpoint to stop | Yes |

## Flags

| Flag | Type | Description | Required |
|------|------|-------------|----------|
| `--dry-run` | bool | Emit a local `StopEndpoint` Client Preview without calling the API | No |
| `-h`, `--help` | | help for stop | No |

## Global Flags

| Flag | Type | Description |
|------|------|-------------|
| `--api-key` | string | ARK API key override |
| `--base-url` | string | Custom API base URL |
| `--debug` | | Print request and response debug details to stderr |
| `--format` | string | Output format: json (default "json") |
| `--page-all` | | Automatically fetch all pages when supported |
| `--page-delay` | int | Delay in milliseconds between pages (default 200) |
| `--page-limit` | int | Maximum pages to fetch with --page-all (default 10) |
| `--profile` | string | Active config profile |
| `--transform` | string | Transform output with a GJSON-style path expression |
