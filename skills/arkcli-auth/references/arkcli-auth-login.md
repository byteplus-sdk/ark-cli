# `auth login`

Choose a login method in an interactive workstation:

```bash
arkcli auth login
```

The standalone binary already selects BytePlus. Do not append a tenant
argument or use a command copied from another product.

## Two-phase no-browser flow

Use this flow for agents, sandboxes, CI jobs, remote hosts, and any environment
without a usable local browser.

### Phase 1

```bash
arkcli auth login --no-browser
```

In a non-interactive process, the command creates a short-lived pending SSO
session under `~/.arkcli-bp/`, emits structured output, and exits without
waiting on stdin.

Example shape:

```json
{
  "stage": "authorize_pending",
  "method": "sso_no_browser",
  "authorize_url": "https://signin.byteplus.com/...",
  "next_command": "arkcli auth login --no-browser --code <authorization-code>",
  "expires_in_sec": 600
}
```

Forward `authorize_url` exactly as returned. Do not decode, normalize, or
rewrite it. Ask the user to authorize in any browser and return the base64 code
shown by the page.

### Phase 2

```bash
arkcli auth login --no-browser --code <authorization-code>
```

`--code` is valid only together with `--no-browser`. Phase 2 reads the PKCE and
state values saved by Phase 1, exchanges the code, activates the identity, and
removes the pending session after success.

Both phases must run with the same `HOME` and persistent filesystem. Do not
dispatch them to different containers, workers, or home directories.

## Recovery table

| Failure | Recovery |
|---|---|
| Pending session missing or expired | Rerun Phase 1 and use the new URL. |
| Authorization code is not valid base64 | Correct the code and retry Phase 2 while the pending session remains valid. |
| State mismatch | Use the code produced by the latest URL; rerun Phase 1 if provenance is uncertain. |
| Retryable token exchange failure | Retry Phase 2 within the pending-session TTL. |
| Browser launch or callback failure | Switch to the no-browser flow instead of looping browser login. |

Never log the complete authorization code, token response, API key, access key,
or secret key.

## API-key provisioning after login

Login discovers Agent Plan and Coding Plan personal/team subscriptions. `agent-plan` uses dedicated `RealAgentPlanPersonal` Keys; `agent-plan-team` uses a Running seat (`Scene=agent_plan_enterprise`). Ordinary `auth apikey` does not select or repair those Keys. Missing Plan credentials must remain isolated from the ordinary pool.

Login resolves API keys by profile type. `platform` and personal `coding-plan`
profiles use the ordinary API-key pool; `coding-plan-team` profiles use the key
returned by a Running seat through `GetSeatInfo.Result.ApiKey`.

When a real TTY login finds the ordinary pool empty, it asks whether to create
one all-resource key. Confirmation permits exactly one `CreateApiKey` mutation
and at most three subsequent status reads; the first Active result ends the
check. The current concrete project is used, while an empty or account-wide
scope falls back to `default`; the generated name is
`api-key-YYYYMMDDHHmmss`. Declining or using a non-interactive process performs
no mutation.

`arkcli auth apikey` only selects from the ordinary pool. It cannot obtain or
repair a Coding Plan Team seat key.

For an explicit request to provision an ordinary key, use
`arkcli auth apikey create`. A TTY asks for confirmation; in a non-interactive
environment, add `--yes` only after the end user explicitly authorizes the
write. The command creates at most once, performs no more than three read-only
status checks, saves the verified key for the current identity, and never
prints the raw key. Use `profile apikey refresh/use` to change an existing
Profile's default key.

## AK/SK login and mutually exclusive state

`arkcli auth login aksk` uses hidden Secret Key input in a TTY. Headless callers
provide `--access-key` and either `--secret-key-stdin` or `--secret-key` (never
both). Prefer stdin; do not print credentials. No `--dry-run` is supported.
`--no-browser` and `--code` belong to the SSO entry, not the AK/SK subcommand.

Both SSO methods and AK/SK use the same BytePlus profile onboarding. The first
login selects Project and usage type, fetches ordinary or team-seat keys as
appropriate, and initializes profiles/defaults. It does not purchase plans or
create Endpoints. Same-subject relogin preserves profile choices. Another
subject requires confirmation, including when AccountID is unchanged.

Successful AK/SK activation clears SSO token, refresh token, STS, and pending
no-browser authorization. Successful SSO activation clears permanent AK/SK.
A stale authorization/refresh must not revive the previous login. Only the
BytePlus state directory is changed; Volc configure-aksk is not modified.

Identity verification, cancellation, or fatal initialization failure leaves
the old login intact. Optional backfill failures are reported as partial
onboarding, not fabricated success. A remote API-key creation explicitly
approved earlier cannot be undone by local rollback; do not blindly repeat it.

The successful JSON retains `auth_method` and `path`, and adds `onboarding`
with `status`, `default_profile`, non-secret profile summaries and detections.
`api_key_configured=true` means a key was stored, not that inference was tested.

On `requires_confirmation`, obtain approval before a new login with `--yes`.
On `auth_state_conflict`, request an explicit choice of SSO or AK/SK and perform
that login; do not delete files or silently choose credentials by priority.
Logout deletes local credentials and invalidates pending sessions, not the
cloud access key or the user's browser session.

## Same account versus same principal

`path="same"` requires a matching account and IAM subject, not merely the same
AccountID. Switching from the account owner to an IAM sub-user within that
account is a subject switch and may correctly return `path="fresh"`. Compare
non-secret `auth whoami` account/subject fields before drawing conclusions;
never weaken the identity boundary just to preserve another subject's keys.

Post-login account classification uses ModelArk `GetAccountInfo`. Failure of
that metadata query remains visible as a warning; it is not replaced by a stale
SSO value and does not roll back an already committed login.
