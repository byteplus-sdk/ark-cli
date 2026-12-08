# Query, Wait for, and Manage Batch Inference Jobs

## Commands

```bash
# List and filter
arkcli infer batch list --page-number 1 --page-size 100 --format json
arkcli infer batch list --phase Running --phase Queued --name <fuzzy-name> --format json
arkcli infer batch list --model <name> --model-version <version> --format json
arkcli infer batch list --custom-model-id <cm-id> --format json
arkcli --page-all --page-limit 10 infer batch list --format json

# A specific job
arkcli infer batch get <job-id> --format json
arkcli infer batch wait <job-id> --interval 5s --timeout 1h

# Name and description; at least one field, with explicit empty description clearing it
arkcli infer batch update <job-id> --name <new-name>
arkcli infer batch update <job-id> --description ""

# Lifecycle
arkcli infer batch stop <job-id>
arkcli infer batch resume <job-id>
arkcli infer batch retry <job-id>
arkcli infer batch delete <job-id>
```

## Output interpretation

- Use `Id` as the target for subsequent operations; do not infer uniqueness from a name.
- `Status.Phase` is the current state and `Status.Message` can contain a failure reason.
- Interpret `RequestCounts.Total/Completed/Failed` together. `Failed > 0` requires further inspection; never translate phase `Completed` into universal request success.
- `InputFileTosLocation` and `OutputDirTosLocation` are locations only. Do not claim complete or correct results without downloading and validating the content.
- If optional CompletionWindow, ExpireTime, or LaunchTime is absent, keep it unknown rather than inserting zero or the current time.
- With `--page-all`, aggregated output fixes `PageNumber` at 1 and returns every fetched item in `Items`; do not read it as a server page number or a fetched-page count.

## Wait and failure recovery

- `wait` is read-only polling and never stops or retries the job. The default interval is 5s and timeout is 1h; both must be positive.
- Completed exits successfully. Failed, Terminated, and timeout return non-zero while preserving the last job snapshot. Automation must inspect stdout `outcome/final_phase/job` rather than relying only on the process exit code.
- Polling errors, context cancellation, and timeout do not cancel the server-side job. Continue `get/wait` with the same ID.
- Stop, resume, retry, and delete are independent writes that each require explicit confirmation for the current operation; non-interactively, `--yes` authorizes only that operation.
- After an ambiguous Stop/Resume/Retry/Delete response, use `get` before any replay. Eligibility and phase restrictions belong to the public API.
- Delete only an explicitly identified terminal job. Restate its ID, state, and impact, then obtain confirmation. Neither Preview nor an earlier create confirmation authorizes deletion.

## Preview boundary

Update/Stop/Resume/Retry/Delete support leaf-local `--dry-run` for the local request plan. List/Get/Wait are already read-only and do not register `--dry-run`; never invent that flag for them.
