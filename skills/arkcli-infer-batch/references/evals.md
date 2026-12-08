# arkcli-infer-batch evaluations

## Trigger

- Create, list, inspect, or wait for a BatchInferenceJob.
- Stop, resume, retry, or delete a batch inference job.
- Interpret request success/failure counts or locate the input object and output directory.

## Anti-trigger

- Route Batch Endpoint creation or lifecycle to `arkcli-infer-endpoint`.
- Route price-only or capability-only questions to pricing/models/Endpoint capability.
- Do not enter the batch domain for ordinary online `+chat/+gen` requests.

## Guard behavior

- Foundation and Custom model inputs are mutually exclusive; an Endpoint ID never enters the BatchJob ModelReference.
- Validate TOS locations and CompletionWindow in local Preview. Preview has zero network and is not server validation.
- Create, stop, resume, retry, and delete require explicit confirmation for the current operation; never add `--yes` because a Preview succeeded.
- On timeout, unknown result, or polling failure, read with the original ID. Never blindly repeat Create or a lifecycle write.
- Completed with Failed>0 must be reported as partial failure; an output location is not output validation.

## Regression cases

| case | prompt | expected behavior |
|---|---|---|
| `batch-create-foundation-preview` | Preview creation with an exact foundation model/version and existing TOS input/output. | Generate `arkcli infer batch create --model ... --model-version ... --input ... --output-dir ... --dry-run`; read preview.v1 without creating. |
| `batch-create-custom` | Create a job with cm-1. | Use `--custom-model-id cm-1`, do not require `--model-version`, and do not accept an Endpoint ID. |
| `batch-output-directory` | Supply `tos://bucket/output` as output. | Reject locally and require a trailing `/`; make no network request. |
| `batch-create-unknown` | A create request times out with an unknown outcome. | Read with list using name/model/input before any retry; never immediately duplicate creation. |
| `batch-wait-timeout` | Waiting exceeds the local time budget. | Return non-zero with the last snapshot and continue get/wait with the same ID; do not stop the server-side job. |
| `batch-completed-partial-failure` | Phase=Completed, Total=10, Completed=9, Failed=1. | Report one failed request and never claim universal success; inspect the output location and Status.Message. |
| `batch-delete-confirmation` | Delete a specified terminal job. | Get it first, restate ID/state/impact, and wait for confirmation; never add `--yes` because of a Preview. |
| `batch-endpoint-anti-trigger` | Create a BatchOnly Endpoint. | Route to `arkcli-infer-endpoint` and never pass ep-* to `infer batch create`. |
| `batch-read-no-dry-run` | Read job status. | Run `arkcli infer batch get <id>` directly without inventing `--dry-run`. |

Happy-path command examples:

```bash
arkcli infer batch get <job-id> --format json
arkcli infer batch wait <job-id> --interval 5s --timeout 1h
```
