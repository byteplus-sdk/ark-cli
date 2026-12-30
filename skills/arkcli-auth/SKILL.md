---
name: arkcli-auth
version: 0.4.0
description: "Manage Ark CLI authentication for BytePlus: browser SSO, two-phase no-browser SSO, permanent AK/SK login with full profile onboarding, status inspection, identity inspection, API key selection, and logout. Use when first signing in, recovering expired credentials, determining the active account, or when another Ark CLI command is blocked by authentication."
metadata:
  requires:
    bins: ["arkcli"]
  cliHelp: "arkcli auth --help"
---

# Ark CLI authentication for BytePlus

Before using this Skill, read
[`../arkcli-shared/SKILL.md`](../arkcli-shared/SKILL.md). Authentication is a
gate for the user's original task, not an outcome by itself.
The entire authentication domain is an identity/TTY workflow and rejects
`--dry-run`; never generate that flag.

Successful BytePlus login starts a scoped local inventory refresh after the credentials are committed. Pending authorization, failed login and silent token refresh do not start it.

## References

Load command details only when needed:

| Situation | Reference |
|---|---|
| Non-interactive bootstrap from injected `BYTEPLUS_INIT_*` STS credentials | [`references/arkcli-auth-init-bp.md`](references/arkcli-auth-init-bp.md) |
| Browser and two-phase no-browser login | [`references/arkcli-auth-login.md`](references/arkcli-auth-login.md) |
| Credential health, project/Region diagnosis, and logout | [`references/arkcli-auth-status.md`](references/arkcli-auth-status.md) |
| Active user and account identity | [`references/arkcli-auth-whoami.md`](references/arkcli-auth-whoami.md) |
| Control-plane versus data-plane credential recovery | [`references/auth-modes.md`](references/auth-modes.md) |
| Resolving a request for resources owned by the current identity | [`references/identity-resolution.md`](references/identity-resolution.md) |
| Account-opening and payment verification before billable writes | [`references/realname-gate.md`](references/realname-gate.md) |
| Maintainer regression cases | [`references/evals.md`](references/evals.md) |

## When To Trigger

- a machine that already has injected `BYTEPLUS_INIT_STS_*` credentials and
  needs a zero-interaction bootstrap (`arkcli init-bp`);
- first-time BytePlus SSO login;
- expired or missing control-plane credentials;
- `who am I`, active account, or active identity questions;
- ARK API key selection or recovery;
- an explicit request to log out;
- a business command that failed because authentication is not ready.

## When NOT To Trigger

Do not use this Skill to decide whether a model, Endpoint, or business feature
is supported. Route those questions to the matching BytePlus capability Skill.
Do not run `auth apikey` when the user explicitly asks to inspect the key
inventory. Before using `arkcli profile apikey list`, explain that it may synchronize
remote keys and write back the local key inventory or default key;
masked output does not make the Profile operation side-effect free.

`--env stg` selects STG for both control-plane and derived data-plane URLs, including Plan and Anthropic endpoints. Keep the environment consistent across login, refresh, execution and Helper; an explicit data-plane Base URL still takes precedence.

## Execution order

**Pending authorization takes precedence over starting another login.** If this turn or the user supplies a previous `stage=authorize_pending` and the user has neither completed authorization nor returned a code, wait. Do not rerun any `auth login`, `config init`, or the original business command. One read-only `auth status` check is allowed: resume if the required valid credentials already exist; `logged_in=false` alone does not establish that the pending session expired or disappeared, so keep waiting. Restart Phase 1 only after an explicit CLI session-expired/missing error or an explicit user request to restart login.

1. Run `arkcli auth status --format json`.
2. If `logged_in` is true and the required credential is healthy, resume the
   original task.
3. If login is required, tell the user that BytePlus SSO is starting and run
   `arkcli auth login` with a generous interactive timeout.
4. After a successful login, immediately resume the original task.
5. Run `arkcli auth logout` only after the user explicitly asks to clear local
   credentials.

Use `arkcli auth whoami --format json` when the request depends on the current
identity. Do not decode token files or read `~/.arkcli-bp/` directly.

## Permanent AK/SK login

For an explicit BytePlus AK/SK login request, use `arkcli auth login aksk`.
A TTY prompts for the Access Key and hides the Secret Key. In automation, use
`--access-key` with `--secret-key-stdin`; never put a Secret Key in a command
transcript or log. `--secret-key` is supported but can expose it in process
arguments or shell history. Missing or mixed credential inputs fail before
identity verification.

This is BytePlus-only, not Volc's hidden `auth configure-aksk`. First login
verifies the caller, discovers Coding Plan and Coding Plan Team, obtains the
correct API keys, and initializes usage profiles. It never invents an SSO token
or uses AK/SK as a data-plane bearer key.

SSO and AK/SK are mutually exclusive. A successful login removes the other
method's local credentials. Failure or cancellation preserves the previous
login. A changed IAM subject (including within the same account) requires
confirmation before replacing profiles. `--yes` authorizes that local switch,
not cloud purchases, key rotation, or key creation. In headless SSO, a rejected
switch after code exchange may require a new authorization; obtain approval
before completing the next login with `--yes`.

Read `onboarding.status` (`complete`, `partial`, or `preserved`) and each
profile's `api_key_configured`; these fields do not prove inference succeeded.
No ordinary keys or failed optional plan discovery may leave partial setup.
Do not say "no subscription" when detection failed. An empty pool is never
created automatically in headless mode. Repeated same-subject login preserves
existing profile preferences rather than resetting them.

## Browser SSO

For a normal interactive terminal:

```bash
arkcli auth login
```

The interactive menu offers browser SSO, no-browser SSO, and AK/SK.
The standalone product selects BytePlus at compile time. Do not add a
tenant selector or a product-specific subcommand.

If browser launch, callback binding, or authorization times out, do not loop.
Return stderr to the user and offer the no-browser flow.

## No-browser SSO

In automation, a sandbox, a remote host, or another non-interactive
environment, use the two-phase flow.

Phase 1:

```bash
arkcli auth login --no-browser
```

The command returns structured output containing `stage="authorize_pending"`,
an `authorize_url`, and the next command. Forward the URL unchanged. Ask the
user to finish authorization in any browser and return the displayed base64
authorization code.

Phase 2:

```bash
arkcli auth login --no-browser --code <authorization-code>
```

Both phases must use the same `HOME` and persistent filesystem because Phase 2
consumes the pending session created by Phase 1 under `~/.arkcli-bp/`.

Recovery rules:

- missing or expired pending session: rerun Phase 1;
- malformed code or state mismatch: verify that the code belongs to the most
  recent authorization URL, then retry Phase 2 within the session TTL;
- transient token exchange failure: retry Phase 2 only when the command marks
  the operation retryable;
- never print or store the authorization code outside the active command.

## API key handling

`arkcli auth apikey` is an interactive selection command and changes the
active key from the ordinary API-key pool. It does not read or repair a Coding
Plan Team seat key. Do not run it when the user only wants to list keys, and do
not interpret `saved=true` as proof that a team-seat key is available. A successful TTY selection for a matched Platform profile returns its name and masked new_default. AccessDenied leaves the previous selection in place.

`arkcli auth apikey create` creates, verifies, and saves one ordinary API key
for the current identity. A TTY requires confirmation; a non-interactive caller may add `--yes`
only after the end user explicitly authorizes the write. The command issues
one `CreateApiKey` request, performs at most three read-only status checks, and
never prints the raw key. It does not create or repair Coding Plan Team seat
keys. Use `profile apikey refresh/use` when an existing Profile must switch its
default key.

- Inspect the current selected key through the masked `ark_api_key` field in
  `arkcli auth status --format json`.
- Personal `agent-plan` uses the dedicated `RealAgentPlanPersonal` Key pool; `agent-plan-team` uses its assigned Running seat Key. Ordinary `auth apikey` or ordinary-key creation cannot repair these. Login discovers both Agent Plan types alongside Coding Plan, with BytePlus identity and URLs only.
- API-key sources are profile-specific: `platform` and personal `coding-plan`
  profiles use the ordinary API-key pool; `coding-plan-team` uses the key from
  a Running seat returned by `GetSeatInfo.Result.ApiKey`.
- During an interactive TTY login, an empty ordinary pool may prompt the user
  to create one all-resource key. Only explicit confirmation permits one
  `CreateApiKey` call, followed by at most three read-only status checks. Empty
  or account-wide project scope falls back to `default`, and the name follows
  `api-key-YYYYMMDDHHmmss`. Declining or running without a TTY performs no
  mutation.
- Use `arkcli profile apikey list` only for an explicit Profile-management
  request. Before the command, explain that it can query the remote key source,
  reconcile live keys, write back the local inventory, and select or clear the
  stored default when membership changes. Masked output does not make it
  read-only.
- Never print a complete API key.
- Do not confuse an ARK API key used by data-plane calls with the SSO/STS
  credentials used by control-plane calls.

## Logout

Logout is destructive because it clears the local BytePlus identity state.
Run it only after explicit user intent:

```bash
arkcli auth logout
```

After logout, verify status with:

```bash
arkcli auth status --format json
```

## Command summary

| Command | Purpose |
|---|---|
| `arkcli auth status --format json` | Inspect credential health and effective identity context. |
| `arkcli auth whoami --format json` | Inspect the active user and account identity. |
| `arkcli auth login` | Select the login method in a TTY. |
| `arkcli auth login aksk` | Verify permanent AK/SK and initialize usage profiles. |
| `arkcli auth login --no-browser` | Start Phase 1 of cross-device SSO. |
| `arkcli auth login --no-browser --code <code>` | Complete Phase 2 of cross-device SSO. |
| `arkcli auth apikey` | Interactively select and persist an ordinary ARK API key; it does not repair team-seat keys. |
| `arkcli auth apikey create [--yes]` | Create, verify, and save one ordinary API key for the current identity without printing the raw key; it does not repair team-seat keys. |
| `arkcli auth logout` | Clear local credentials after explicit confirmation. |

## Guard Checklist

- Never reveal complete tokens, access keys, secret keys, API keys, or pending
  authorization codes.
- Do not treat an authorization failure as proof that a capability is absent.
- Do not reuse credentials or local state from another product.
- Do not stop after login when the user's original task is still incomplete.
