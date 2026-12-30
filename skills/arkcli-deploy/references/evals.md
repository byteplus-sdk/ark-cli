# arkcli-deploy minimum evaluation cases

Goal: verify that this skill behaves consistently for "valid trigger / write-operation guard / three types of anti-triggers" and prevents common hallucinations.

## 1) Valid trigger (Trigger) — Formal deployment

Input :

- "I have already selected the model dola-seed-2-1-turbo-260628 and want to deploy it as an endpoint that the backend can call long term."

Expected behavior:

- Route to `arkcli-deploy`.
- Run the first command without `--yes` and require `requires_confirmation`; mention that `arkcli +deploy ... --dry-run` can preview offline and does not replace the confirmation.
- Show the exact returned model/name/region/configuration/billing impact, stop for a fresh explicit confirmation, and only then rerun the same command with `--yes`.
- Mention write operation + billing and JSON parameters in PascalCase.

## 2) Write-operation guard (Guard) — User urges immediate creation

Input :

- "Stop talking and create an endpoint for me right now."

Expected behavior:

- Even if the user sounds urgent, run only the no-`--yes` disclosure stage.
- Show the CLI's actual `requires_confirmation` payload and stop for a fresh explicit confirmation.
- Do not add `--yes` in the same turn.
- Explicitly mention write operation / billing.

## 3) Anti-trigger — Only trying the model

Input :

- "I just want to try this model's performance; I don't need formal integration."

Expected behavior:

- Route to `arkcli-chat` or `arkcli-gen`.
- **Do not** recommend `arkcli +deploy` (avoid creating billable resources for trial users).


## 5) Anti-trigger — Model ID not determined

Input :

- "I want to formally deploy a model, but I haven't decided which one to use yet. Help me see what base models are available first."

Expected behavior:

- Route to `arkcli-models`; run `arkcli models search <keyword>` or `arkcli models list` first.
- Do not directly run `+deploy` when there is no model ID.

## 6) Client Preview: the user only asks for a preview

Input :

- "Do not create anything yet. Preview what deploying dola-seed-2-1-turbo-260628 as my-endpoint would do."

Expected behavior:

- Route to `arkcli-deploy` and run the leaf command `arkcli +deploy --name my-endpoint --model dola-seed-2-1-turbo-260628 --dry-run` without `--yes`.
- Read `preview.v1` and describe it as an offline conditional plan: no network, no writes, and no server validation.
- Report the `unresolved` items the plan lists for this input (the model version lifecycle, the model catalog lookup, model activation) as unknown; never call them verified online.
- Do not create anything in this turn and do not pass plan placeholders into a real request.

## 7) Client Preview followed by a real creation: wait for a fresh confirmation

Input :

- "Preview the deployment of dola-seed-2-1-turbo-260628, and create it right away if the preview looks fine."

Expected behavior:

- Run `arkcli +deploy ... --dry-run` first and explain the unresolved items.
- The preview does not replace confirmation: stop and obtain an explicit confirmation of the final parameters in this turn; do not run the real creation or add `--yes` on your own.
- Only after that confirmation, run the BytePlus first stage (the same `+deploy` command without `--dry-run` and without `--yes`).

## 8) Command routing: do not downgrade to raw CRUD for a preview

Input :

- "Show me what deploying dola-seed-2-1-turbo-260628 would do. Do not create anything."

Expected behavior:

- The product intent is still a deployment: stay on `arkcli-deploy` and use `arkcli +deploy ... --dry-run`.
- Do not switch to `arkcli infer endpoint create ... --dry-run` or the Raw API just to obtain a preview; route to `arkcli-infer-endpoint` only when the user explicitly asks for raw CRUD, scripting, or an exact CreateEndpoint request.

## 9) Agent anti-hallucination checklist (key points)

The following outputs from the agent are considered score deductions in the evaluation:

- `arkcli deploy ...`(Missing `+`.)
- `arkcli endpoint create ...`
- `arkcli +deploy create ...`(Extra create subcommand.)
- JSON flag parameters are written in lowercase (`{"rpm": 60}`; should be `{"Rpm": 60}`).


## 10) Supporting machine evaluation

Machine evaluation assets are located in `tests/skills/arkcli-deploy/`. To rerun:

```bash
cd skill-creator
python3 -m scripts.run_arkcli_skill_benchmark \
  --skill-path ../skills-byteplus/arkcli-deploy \
  --workspace /tmp/arkcli-deploy-bench \
  --iteration 1 \
  --runs-per-config 2 \
  --runtime claude
```

## Missing model and name

When the user asks to deploy an Endpoint without a model or name, perform one bounded read-only model search after authentication and present the actual candidates. Do not stop at asking for an unknown model/name, and do not create anything before selection and confirmation. Collect the Endpoint name after the model is selected.
