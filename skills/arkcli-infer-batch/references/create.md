# Create a Batch Inference Job

## Commands

Foundation model:

```bash
arkcli infer batch create \
  --name <job-name> \
  --model <foundation-model-name> --model-version <version> \
  --input tos://<input-bucket>/<input-object.jsonl> \
  --output-dir tos://<output-bucket>/<output-prefix>/ \
  [--description <text>] [--completion-window 28d] \
  [--tag key=value] [--dry-run]
```

Custom model:

```bash
arkcli infer batch create \
  --name <job-name> --custom-model-id <cm-id> \
  --input tos://<input-bucket>/<input-object.jsonl> \
  --output-dir tos://<output-bucket>/<output-prefix>/ \
  [--description <text>] [--completion-window 28d] [--dry-run]
```

Input rules:

- `--model` and `--custom-model-id` are mutually exclusive. Foundation creation requires `--model-version`.
- The ModelReference does not accept an Endpoint ID; never substitute `ep-*` for a model.
- Input and output must already exist in TOS. The input ObjectKey is non-empty, the output ObjectKey ends in `/`, and neither contains consecutive `//`.
- CompletionWindow currently accepts `1d` through `28d` and defaults to `28d`.
- Repeat `--tag key=value` as needed; the key must be non-empty.
- This version does not upload local files, create storage, download results, or expose `--group`.

## Preview and real creation

1. Run the actual input with leaf-local `--dry-run`. The output is `preview.v1`, targets `CreateBatchInferenceJob`, and does not include the backend `DryRun` payload field.
2. Preview validates only local input and the request plan. It does not check the model, TOS, permission, or quota online.
3. Before a real create, show the model, input, output, window, and potential cost, then obtain explicit confirmation in this round. Use `--yes` non-interactively only after the user approves that exact command.
4. If a foundation model is not activated, ArkCLI uses the shared activation gate. Create `--yes` does not authorize activation; never bypass real-name, permission, or non-interactive restrictions.
5. Preserve the returned `id` and continue with:

```bash
arkcli infer batch get <job-id> --format json
arkcli infer batch wait <job-id> --interval 5s --timeout 1h
```

If Create times out, loses the connection, or omits the ID, do not immediately create again. First use `infer batch list` to read by name, model, input, and output. If the evidence remains incomplete, report the result as unknown.
