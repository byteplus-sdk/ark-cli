# arkcli init-bp — non-interactive bootstrap from injected STS

`arkcli init-bp` consumes `BYTEPLUS_INIT_*` environment variables and
non-interactively creates a BytePlus **platform** profile, setting it as the
default. Use it on cloud dev machines, sandboxes, and CI runners where
temporary STS credentials are already injected, so later Ark CLI commands work
without SSO login or interactive prompts.

## When to use / not to use

- Use it when the environment already injects `BYTEPLUS_INIT_STS_*` and the
  caller wants Ark CLI ready in one command.
- Use it in CI or automation that holds temporary BytePlus credentials and must
  skip interactive login.
- Do not use it for a human first-time setup; that is `arkcli auth login`
  (browser SSO) or `arkcli auth login aksk` (permanent AK/SK).

## Command

```bash
arkcli init-bp
```

- No arguments, zero interaction; a missing required variable exits non-zero.
- Idempotent: re-running overwrites the same-named profiles of the resolved
  identity and never touches other identities.
- The command is a local initialization command and does not register
  `--dry-run`; check the environment variables and the target profile before
  running it.

## Environment contract (`BYTEPLUS_INIT_*`)

| Variable | Required | Meaning | Default |
|---|---|---|---|
| `BYTEPLUS_INIT_STS_ACCESS_KEY` | yes | STS AccessKeyId | — |
| `BYTEPLUS_INIT_STS_SECRET_KEY` | yes | STS SecretAccessKey | — |
| `BYTEPLUS_INIT_STS_SESSION_TOKEN` | yes | STS SessionToken | — |
| `BYTEPLUS_INIT_API_KEY` | optional | Data-plane API Key; fetched through the control plane when absent | empty |
| `BYTEPLUS_INIT_REGION` | optional | Region code | product default (`ap-southeast-1`) |
| `BYTEPLUS_INIT_PROJECT_NAME` | optional | Project; empty means all account resources | account-wide |
| `BYTEPLUS_INIT_STS_EXPIRE` | optional | STS expiry in epoch seconds | now + 12h |
| `BYTEPLUS_INIT_ENV` | optional | `prod` or `stg` | `prod` |
| `BYTEPLUS_INIT_ACCOUNT_ID` | optional | Assertion only; must match the resolved account | — |
| `BYTEPLUS_INIT_TRN` | optional | Assertion only; must match the resolved TRN | — |

## What it does

1. Verifies the injected STS with `sts:GetCallerIdentity` and derives the
   account, TRN, user, and root flag from the server. Injected account/TRN
   values are consistency assertions only; a mismatch fails the command.
2. Clears residual credentials of that identity (permanent AK/SK, SSO token)
   and the `.env` last-login mirror, so the injected STS cannot be bypassed by
   older credentials.
3. Persists the STS to the identity store and `.env` and writes the identity
   metadata, so control-plane commands sign with STS V4 plus
   `X-Security-Token`.
4. Resolves the data-plane API Key (injected wins, otherwise fetched through
   the control plane) and probes Coding Plan subscriptions. A control-plane
   failure degrades to platform-only and is reported in `detections`.
5. Saves `platform_<region>_<project|accountwide>` as the default profile plus
   every plan profile that backfilled cleanly.

## Output

```json
{"ready":true,"profile":"platform_ap-southeast-1_accountwide","type":"platform","region":"ap-southeast-1","project":"accountwide","identity_key":"byteplus-30001","auth_method":"sts","account_id":"30001","trn":"trn:iam::30001:user/alice","is_root":false,"has_api_key":true,"profiles":[{"name":"platform_ap-southeast-1_accountwide","type":"platform","is_default":true,"has_api_key":true}],"detections":[{"type":"coding-plan","status":"absent","detail":"not_subscribed"}]}
```

No credential plaintext is ever echoed.

## Expiry

Injected STS has no refresh token, so it cannot be renewed automatically. When
it expires, control-plane commands fail with an explicit "re-run
`arkcli init-bp`" error instead of a login prompt. The injector must supply
fresh `BYTEPLUS_INIT_STS_*` values and re-run the command.

## Agent routing hints

- "bootstrap this machine from the injected BytePlus credentials" -> this
  command.
- "sign in" / "first-time setup" / "pick a project or key" ->
  `arkcli auth login` (see [`arkcli-auth-login.md`](arkcli-auth-login.md)).
