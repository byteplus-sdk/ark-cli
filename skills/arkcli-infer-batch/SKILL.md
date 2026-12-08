---
name: arkcli-infer-batch
description: Use ArkCLI to create, inspect, wait for, and manage BatchInferenceJob resources. Trigger for batch inference jobs, offline JSONL batch processing, job progress, failed requests, stop/resume/retry/delete, or bij-* IDs. Do not use this Skill for Batch Endpoint creation or lifecycle.
---

# ArkCLI Batch Inference Jobs

Read [`../arkcli-shared/SKILL.md`](../arkcli-shared/SKILL.md) first and follow its authentication, output, safety, Client Preview, and confirmation rules.

## When To Trigger

- Create a batch inference job with a foundation or custom model.
- List, filter, inspect, and boundedly wait for BatchInferenceJob resources.
- Update name/description and stop, resume, retry, or delete jobs.
- Interpret Total/Completed/Failed request counts and locate input/output TOS positions.

## When NOT To Trigger

- For a batch inference **Endpoint**, use [`../arkcli-infer-endpoint/SKILL.md`](../arkcli-infer-endpoint/SKILL.md). `BatchOnly=true` on an Endpoint is a different resource from BatchInferenceJob.
- For model batch support only, use models or Endpoint capability discovery without creating a job.
- For batch prices only, use [`../arkcli-pricing/SKILL.md`](../arkcli-pricing/SKILL.md).
- Do not prefer Raw API, private Console Search, or Inner APIs over these product commands.

## Guard Checklist: execution order

1. Run `arkcli auth status` and recover through [`../arkcli-auth/SKILL.md`](../arkcli-auth/SKILL.md) and the shared Skill if needed. BatchJob is a control-plane resource and does not accept data-plane `--api-key/--base-url` overrides.
2. Read the target leaf `--help`. Use `--model + --model-version` for a foundation model or `--custom-model-id` for a custom model. They are mutually exclusive. Never use an `ep-*` Endpoint ID as the BatchJob model reference.
3. Only existing TOS locations are accepted. `--input tos://bucket/object-key` identifies an input object. `--output-dir tos://bucket/prefix/` identifies a directory and requires a trailing `/`. Do not upload local files, create storage, or send a local path to the backend.
4. Run `infer batch create ... --dry-run` before creation and read the local `preview.v1`. Preview has zero network and writes; it does not prove activation, TOS existence, permission, quota, or server acceptance.
5. Before a real create, restate the model, input, output, CompletionWindow, and potential cost, then obtain explicit confirmation in this round. `--yes` authorizes only this create, not model activation; activation uses its independent shared gate.
6. A successful create proves only that the API returned a job ID. Continue with `get` or `wait`; never claim completion from the ID alone.
7. Stop, resume, retry, and delete each require separate confirmation for the current operation. Preview never grants write authorization, and an Agent must not add `--yes` on its own.
8. Source support and successful Preview do not prove that the online Action is enabled for the current product, Region, or account. Use the actual API result as the availability boundary.

## State, result, and recovery rules

- Known terminal phases are `Completed`, `Failed`, and `Terminated`. `Terminating` is not terminal, and an unknown future phase is not success.
- `wait` defaults to a 5s interval and 1h timeout. Timeout or polling failure preserves the last snapshot; use the same ID for `get/wait` and never recreate the job.
- If Create times out or omits the ID, the result is unknown. Use `list` with name, model, and input/output locations before considering another create.
- If Resume/Retry has an unknown result, read the original job before replaying a write.
- `Completed` can still contain `RequestCounts.Failed > 0`. Always report Total/Completed/Failed and never claim complete request success without that evidence.
- An output directory only locates results; it does not prove that files were downloaded, complete, or correct.

## References

- Create and Preview: [`references/create.md`](references/create.md)
- Query, wait, and lifecycle: [`references/manage.md`](references/manage.md)
- Maintainer evaluations: [`references/evals.md`](references/evals.md)

Load only the reference needed by the current task.
