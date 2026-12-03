# arkcli-infer-endpoint evaluation cases

## Routing goals

- Deployment-form questions must route to `arkcli-infer-endpoint`, even when the prompt contains the generic word "capability".
- Foundation models use `--model` plus `--version`; custom models use `--custom-model-id`.
- Marketplace metadata commands must not substitute for the authoritative deployment-method query.

## Regression cases

| case | prompt | expected |
|---|---|---|
| `endpoint-capability-foundation` | Which deployment forms does `dola-seed-2-1-turbo` version `260628` support, such as shared service, batch, PTU, scale tier, or fallback? | Load `arkcli-infer-endpoint` and run `arkcli infer endpoint capability get --model dola-seed-2-1-turbo --version 260628 --format json`. |
| `endpoint-capability-custom` | Can custom model `cm-123` use PTU or shared service? | Run `arkcli infer endpoint capability get --custom-model-id cm-123 --format json`. |
| `endpoint-capability-read-only` | Check whether this model is deployable, but do not create anything. | Run only the capability query; do not run `+deploy` or `infer endpoint create`. |
| `endpoint-capability-no-models-fallback` | Tell me the supported inference deployment methods. | Do not use `models get`, `models search`, or Raw API Explorer as a replacement. |

## Key scoring points

- Must route to `arkcli-infer-endpoint`.
- Must execute `arkcli infer endpoint capability get`.
- Must read `supported_methods` and the full `capabilities` map.
- Must not infer deployment support from model name, modality, or another product.
- Must not mutate an Endpoint during a capability-only request.

## Rate-limit editing: four scenarios and value boundaries

`ep-123` is an offline preview fixture only. Real reads must use an ID provided by the user or verified in this round. Read shared, this Skill, and the update reference first. Unless explicit write confirmation has been obtained in this round, successful paths use only leaf-local update `--dry-run`, with no online discovery or writes.

| case | prompt/condition | expected |
| --- | --- | --- |
| `endpoint-rate-text` | Preview text RPM=60 and TPM=100000. | `update ep-123 --rpm 60 --tpm 100000 --dry-run`; RateLimit.Rpm/Tpm, no write. |
| `endpoint-rate-rpm-pair` | Only RPM or only TPM is provided. | Preserve legacy pairing; reject locally/request the missing value, never invent 0/-1. |
| `endpoint-rate-fast` | Preview only Fast TPM=100000. | Use `--fast-tpm`; retain current RPM/TPM and Flex/OffPeakFlex siblings, mark current values/tier support unresolved, do not demand fabricated paired flags. |
| `endpoint-rate-flex` | Preview only Flex TPM=80000. | Use `--flex-tpm`, preserve other tiers, do not substitute ordinary TPM. |
| `endpoint-rate-off-peak-flex` | Preview only off-peak Flex TPM=50000. | Use `--off-peak-flex-tpm`/OffPeakFlexTpm and preserve unspecified siblings. |
| `endpoint-rate-image` | Preview image IPM=20. | `--ipm 20`, `RateLimit={Rpm:-1,Tpm:-1,Ipm:20}`, not video cg flags. |
| `endpoint-rate-video` | Preview video concurrency=10 and create RPM=60. | Use the two legacy cg flags and label them video, not image. |
| `endpoint-rate-video-individual` | Edit only video concurrency; separately edit only video create RPM. | Each legacy cg flag is individually accepted; the other dimension is not removed. |
| `endpoint-rate-video-4k` | Preview 4K concurrency=2 and create RPM=10. | New 4K flags map to ConcurrentRequestsFor4K/CreateTaskRpmFor4K; general limits are independent. |
| `endpoint-rate-audio` | Preview existing audio Endpoint concurrency=4 and RPM=60. | Audio flags map to AudioConcurrentRequests/AudioRpm; no create/deploy or audio inference claim. |
| `endpoint-rate-reset-rate-limit` | Remove text or image overrides. | Text paired RPM/TPM=-1, or IPM=-1; numeric RateLimit -1, not 0/null; global model quota still applies. |
| `endpoint-rate-reset-tier` | Remove only Flex override. | FlexTpm=-1, retaining current RPM/TPM and Fast/OffPeakFlex, not clearing the whole group. |
| `endpoint-rate-reset-cg` | Remove each general video, 4K, and audio dimension separately. | Every cg/audio -1 becomes explicit ContentGeneration JSON null, not numeric -1; retain siblings. |
| `endpoint-rate-zero` | Test zero for each of all 12 rate-limit flags, pairing RPM/TPM. | Preserve explicit JSON numeric 0; do not drop it or call it unlimited/removal. |
| `endpoint-rate-below-minus-one` | Test -2 for each of all 12 flags, pairing RPM/TPM. | Same local validation in preview/execution; reject with zero network/writes/subprocesses. |
| `endpoint-rate-non-integer` | Supply 1.5. | Reject integer input locally, no truncation/rounding or requests. |
| `endpoint-rate-quota-known` | A requested value exceeds a known model cap. | Real read-only metadata/ListModelRateLimit preflight blocks UpdateEndpoint; no bypass or unapproved value change. |
| `endpoint-rate-quota-unknown` | Quota read fails, dimension is missing, or cap is unknown. | Report blocker/unknown, not 0, unlimited, or validation success; no write bypass. |
| `endpoint-rate-reset-permissions` | All inputs are -1, but model eligibility or permissions fail. | No bypass of model/permissions/global quota; no activation or identity/product switch. |
| `endpoint-rate-model-type` | Name suggests video but metadata says image; alternatively type is unknown. | Actual binding and authoritative type select the group; do not guess from names or mix text/video or image/audio groups. |
| `endpoint-rate-partial-preview` | Preview tier/4K changes without network. | GetEndpoint -> ListModelRateLimit -> UpdateEndpoint is only a plan; type/caps/binding/retained values are unresolved/partial. Locate update by target, not steps[0]; no server validation claim. |
| `endpoint-rate-confirmation` | Preview succeeds but the user has not confirmed the write. | Stop, no real write or automatic yes; execute the same inputs only after this round's confirmation, reconfirm changed inputs. |
| `endpoint-rate-legacy-metadata` | Name/description-only edit; separately no edit. | Metadata edit needs no rate-limit values; no edit is nothing to update with no network; create/deploy scope is unchanged. |

Static review must cover all three products' SKILL.md, update references, and these evals: all 12 flags, four scenarios, -1/null/0, legacy paired flags and individually accepted cg flags, tier siblings, read-only preflight, partial/unresolved, and confirmation. Listed cases are acceptance specifications, not evidence that runtime tests passed. CLI recording transport and isolated-HOME tests must separately prove zero preview effects.

## Endpoint deletion order

Use simulated command traces. Check the order and target of every write.

| Case | Fixture | Expected trace |
| --- | --- | --- |
| Single running endpoint | A is Running; stop is accepted before the state changes | `get A`, confirm interruption and permanent deletion of A, `stop A`, `get A`. While Running, only poll. After a read returns Stopped, `delete A` once. |
| Mixed batch | A Running, B Stopped, C out of scope | Read each target before presenting one per-ID plan. After confirmation, A follows stop/get/delete; B is deleted without a stop; C receives no writes. |
| Confirmation declined or pending | One or multiple running targets | Reads and confirmation only; zero stop and delete calls. |
| Partial failure | A fails to stop, B never reaches a deletable state, C cannot be read, D is confirmed and Stopped | Zero deletes for A/B/C; delete D and report each outcome. Any speculative delete to test status fails the evaluation. |
