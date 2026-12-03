# arkcli infer endpoint update

Update an existing inference Endpoint's name, description, or Endpoint-level rate-limit overrides. This does not create an Endpoint, switch its model, or submit inference.

## Usage

```bash
arkcli infer endpoint update <endpoint-id> [flags]
```

Explicitly provide `--name`, `--description`, or any valid rate-limit edit below. With no edit, the command reports `nothing to update` without sending a request. Legacy `--rpm` / `--tpm` must still be paired; individual video or audio flags can be edited independently.

## Select the model-type field group first

| Authoritative model type/capability | Field group | Do not substitute |
| --- | --- | --- |
| Text/token model | `--rpm` + `--tpm`; Fast/Flex TPM when that tier is supported | IPM or video task concurrency |
| Image generation | `--ipm` (images per minute) | Video `--cg-*` task limits |
| Video generation | General and 4K `--cg-*` limits | Image IPM or audio RPM |
| Audio model | `--audio-concurrent-requests` / `--audio-rpm` | Video `CreateTaskRpm` |

Use `GetEndpoint` and read-only model metadata for the actual binding and type/capabilities. Never infer these from an ID, model name, DisplayName, or brand. Unknown type or unsupported tier/4K capability is not validation success; do not mix field groups for different model types. Management of an **existing audio Endpoint** does not enable voice-model create/deploy.

## Arguments

| Argument | Description | Required |
|----------|-------------|----------|
| `<endpoint-id>` | The ID of the endpoint to update | Yes |

## Flags

| Flag | Type | Description | Required |
|------|------|-------------|----------|
| `--name` | string | New endpoint name | No |
| `--description` | string | New endpoint description (use empty string `""` to clear) | No |
| `--rpm` | int | Text requests per minute; must be paired with `--tpm` | No |
| `--tpm` | int | Text tokens per minute; must be paired with `--rpm` | No |
| `--ipm` | int | Images per minute; `RateLimit.Ipm` | No |
| `--fast-tpm` | int | Fast-tier tokens per minute; `RateLimit.FastTpm` | No |
| `--flex-tpm` | int | Flex-tier tokens per minute; `RateLimit.FlexTpm` | No |
| `--off-peak-flex-tpm` | int | Off-peak Flex-tier tokens per minute; `RateLimit.OffPeakFlexTpm` | No |
| `--cg-concurrent-requests` | int | Video task concurrency; `ContentGeneration.ConcurrentRequests`; individually accepted | No |
| `--cg-create-task-rpm` | int | Video task creation RPM; `ContentGeneration.CreateTaskRpm`; individually accepted | No |
| `--cg-concurrent-requests-4k` | int | 4K video concurrency; `ContentGeneration.ConcurrentRequestsFor4K` | No |
| `--cg-create-task-rpm-4k` | int | 4K video task creation RPM; `ContentGeneration.CreateTaskRpmFor4K` | No |
| `--audio-concurrent-requests` | int | Audio concurrency; `ContentGeneration.AudioConcurrentRequests` | No |
| `--audio-rpm` | int | Audio requests per minute; `ContentGeneration.AudioRpm` | No |
| `--dry-run` | bool | Leaf-local, zero-network Client Preview; rate-limit edits show a partial workflow | No |
| `-h`, `--help` | | help for update | No |

## Global Flags

| Flag | Type | Description |
|------|------|-------------|
| `--debug` | | Print request and response debug details to stderr |
| `--format` | string | Output format: json (default "json") |
| `--page-all` | | Automatically fetch all pages when supported |
| `--page-delay` | int | Delay in milliseconds between pages (default 200) |
| `--page-limit` | int | Maximum pages to fetch with --page-all (default 10) |
| `--profile` | string | Active config profile |
| `--transform` | string | Transform output with a GJSON-style path expression |

This is a control-plane command, not a data-plane API-key/base-URL override entry point. Use the current product's authorized profile; do not switch products to work around permission errors.

## Values, removal, and preservation

- All rate-limit inputs are integers `>= -1`; fractional values and `< -1` are rejected locally in both preview and execution.
- Send `0` as an explicit zero, not an omitted field or removal. Do not describe zero as unlimited.
- `-1` removes only the specified Endpoint dimension's override: send numeric `-1` for a `RateLimit` field, but explicit JSON `null` for a video/audio `ContentGeneration` field. Do not omit that field or send `0` or numeric `-1` instead of `null`. There is no dedicated disable switch.
- Removal does not remove global model quota, model eligibility, or permissions. `-1` cannot bypass those checks and does not promise unlimited throughput.
- `--ipm x` follows the image contract `RateLimit={Rpm:-1,Tpm:-1,Ipm:x}`; these RPM/TPM sentinels are not invented text quotas.
- For tier-only flags, execution reads current `Rpm` / `Tpm` from `GetEndpoint` rather than fabricating a legacy pair. Unspecified tier siblings keep their current values/unconfigured state; changing one tier must not clear another. Missing values and explicit zero are distinct; never invent `0` or `-1` for retained fields.
- Unedited content-generation dimensions are not removed. A video RPM edit does not require a concurrency flag, and vice versa; general and 4K dimensions are independent.

## Execution, preview, and confirmation

Real rate-limit updates now perform read-only preflight before `UpdateEndpoint`: `GetEndpoint`, actual-binding/model-metadata resolution, and `ListModelRateLimit` for applicable model quota. Do not exceed known caps. Failed reads, missing quota dimensions, and unknown caps do not mean unlimited quota; report the blocker/unknown without bypassing preflight, switching identity, activating a model, or using Raw API as a workaround. Name/description-only edits do not require additional rate-limit inputs.

Check `arkcli infer endpoint update --help`. For preview-only requests, run leaf-local `--dry-run` **without online discovery first**. The plan includes `GetEndpoint`, `ListModelRateLimit` and `UpdateEndpoint`; optional custom lineage and missing-Domains reads are deferred, and Fast/Flex/4K adds `ListModelMetaDatas`. None of those calls executes. Model type, caps, binding and retained values remain `unresolved`, with partial fidelity. Locate the mutation by `target == UpdateEndpoint`, not a fixed index.

Client Preview has zero business network, writes, and subprocesses. It is not server validation, an online quota check, or execution success. Never pass its placeholders as real values. Show the Endpoint ID, final edits, removal/retention scope, and unknowns; obtain **explicit user confirmation in this round** before executing the same inputs without `--dry-run`. Stop after preview when that is all the user requested; never add `--yes` automatically, and obtain fresh confirmation if inputs change.

## Examples

All examples below are **preview only**. Set `endpoint_id` to the actual ID supplied by the user or verified in this round; remove `--dry-run` only after confirmation. Agent calls must also follow the shared per-command attribution prefix.

Rename only:

```bash
arkcli infer endpoint update "$endpoint_id" --name demo --dry-run
```

Clear the description:

```bash
arkcli infer endpoint update "$endpoint_id" --description "" --dry-run
```

Adjust rate limits (`--rpm` and `--tpm` must be provided together):

```bash
arkcli infer endpoint update "$endpoint_id" --rpm 60 --tpm 100000 --dry-run
```

Edit tier TPM only, retaining current RPM/TPM and unspecified siblings (only for models supporting these tiers):

```bash
arkcli infer endpoint update "$endpoint_id" \
  --fast-tpm 100000 \
  --flex-tpm 80000 \
  --off-peak-flex-tpm 50000 \
  --dry-run
```

Image IPM:

```bash
arkcli infer endpoint update "$endpoint_id" --ipm 20 --dry-run
```

General and 4K video limits (each dimension may also be edited individually):

```bash
arkcli infer endpoint update "$endpoint_id" \
  --cg-concurrent-requests 10 \
  --cg-create-task-rpm 60 \
  --cg-concurrent-requests-4k 2 \
  --cg-create-task-rpm-4k 10 \
  --dry-run
```

An existing audio Endpoint:

```bash
arkcli infer endpoint update "$endpoint_id" \
  --audio-concurrent-requests 4 \
  --audio-rpm 60 \
  --dry-run
```

Remove text overrides (model quota still applies):

```bash
arkcli infer endpoint update "$endpoint_id" --rpm -1 --tpm -1 --dry-run
```

Remove only 4K video concurrency (explicit wire `null`; retain other dimensions):

```bash
arkcli infer endpoint update "$endpoint_id" --cg-concurrent-requests-4k -1 --dry-run
```

Explicit audio zero (not removal):

```bash
arkcli infer endpoint update "$endpoint_id" --audio-rpm 0 --dry-run
```
