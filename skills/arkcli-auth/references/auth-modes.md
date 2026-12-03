# Authentication Boundaries and Recovery

> Read this reference when a command fails because a control-plane identity or a data-plane API key is missing, expired, or unauthorized.

## Two Authentication Planes

BytePlus Ark CLI uses different credentials for the control plane and the data plane:

| Plane | Typical operations | Credential |
|---|---|---|
| Control plane | List models, manage endpoints, query API keys, deploy resources | SSO-derived STS, or explicitly configured permanent BytePlus AK/SK |
| Data plane | Chat, generation, embeddings, multimodal inference | Ark API key sent as a bearer token |

Do not substitute one credential for the other. An API key cannot sign a control-plane request, and STS credentials are not a data-plane bearer token.

## Control-Plane Recovery

1. Run `arkcli auth status --format json`.
2. If the CLI reports that SSO is missing, expired, or cannot be refreshed, run:

   ```bash
   arkcli auth login
   ```

3. Retry the original command once.
4. If the command still fails with a permission error, treat it as a capability or account-permission issue. Do not repeatedly log in or switch to another product identity.

The CLI stores the refreshable BytePlus identity and STS cache under `~/.arkcli-bp/`. Never read or edit those files directly; use `auth status`, `auth whoami`, `auth login`, and `auth logout`.

## Data-Plane Recovery

Typical data-plane authentication failures include HTTP 401/403, `InvalidApiKey`, `Unauthorized`, `AuthenticationError`, and messages that mention an expired or missing API key.

Use this recovery sequence:

1. Check whether `ARK_API_KEY` or `--api-key` overrides the active profile. An override takes precedence over stored profile data.
2. If the key comes from the active profile, run:

   ```bash
   arkcli profile apikey refresh
   ```

3. Retry the original command once.
4. If the key is valid but lacks access to a model or endpoint, stop and report a permission issue. Refreshing the same key does not grant new permissions.
5. If control-plane authentication fails while refreshing keys, recover the selected control-plane method: SSO with `arkcli auth login`, or AK/SK with `arkcli auth login aksk`.

`profile apikey refresh` synchronizes existing backend keys; it does not rotate a
key or grant access. Use the BytePlus Coding Plan references for explicit key
rotation or team-seat management.

Key sources and empty-result handling are profile-specific:

- Personal `agent-plan` uses dedicated active Keys with scene `RealAgentPlanPersonal`; `agent-plan-team` uses the assigned Running seat Key with scene `agent_plan_enterprise`. Ordinary Key selection/creation cannot repair them.

- `platform` and personal `coding-plan` use ordinary `ListApiKeys` followed by
  `GetRawApiKey` for Active entries. In a real TTY login, an empty pool may be
  created only after explicit confirmation, with one mutation and at most
  three read-only status checks.
- An explicitly requested ordinary key may be created with
  `arkcli auth apikey create`. A non-interactive caller may add `--yes` only
  after explicit user authorization. The command creates once, verifies with
  at most three status reads, saves the key for the current identity, and never
  prints its raw value. Use `profile apikey refresh/use` to change an existing
  Profile's default key.
- `coding-plan-team` uses `GetSeatInfo.Result.ApiKey` from a Running seat. It is
  unrelated to the ordinary pool and cannot be repaired with `auth apikey`.
- If `profile apikey refresh` receives zero usable keys from the relevant source,
  it fails and preserves the existing local key inventory and default key.
- `auth apikey` only selects an ordinary key. Its `saved=true` result does not
  prove that a team-seat key is available.
- `auth apikey create` also affects only the ordinary pool. It cannot create or
  repair a `coding-plan-team` seat key.

## Rules for Agents

- Respect the selected BytePlus authentication method; never silently switch AK/SK to SSO.
- Never expose tokens, STS credentials, API keys, or local identity-store contents.
- Never fall back to another product or tenant identity.
- Retry a failed operation at most once after the relevant credential has been recovered.
- Keep structured output on stdout and recovery guidance on stderr.

## Permanent credentials are not SSO

AK/SK does not refresh. If the cloud key is disabled or its permissions change,
report the actual error and use `auth login aksk` with replacement credentials
only on explicit intent. A locally configured pair does not prove live IAM
permissions. SSO is removed on successful AK/SK login and cannot be a fallback.

Data-plane calls still use an API key obtained during onboarding. TOS upload
paths that require temporary SessionToken and other SSO-only interfaces are
not automatically enabled by AK/SK login. Report that boundary rather than
fabricating STS or starting SSO without user approval.
