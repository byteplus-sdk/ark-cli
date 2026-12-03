# Resolving “My Resources”

> Read this reference when the user asks for resources created, owned, or used by the current BytePlus identity.

"My resources" must be resolved against the active IAM sub-user identity, obtained through SSO or a complete `auth login aksk`. Never return an account-wide list and label it as the current user's resources.

## Decision Order

1. If the capability command provides `--mine` or another documented ownership filter, use it.
2. Otherwise, read that capability's reference and use its documented server-side ownership field or tag filter.
3. If no ownership rule is documented, inspect a small read-only response and report that the capability still needs a BP ownership audit. Do not reuse a filter from another resource type.

Ownership is resource-specific. Endpoints, API keys, models, usage records, and managed agents may expose different ownership fields, or may only support account-level scope.

## Identity Inspection

Use public CLI commands only:

```bash
arkcli auth whoami --format json
arkcli auth status --format json
```

For AK/SK, the current credentials must match the identity-store binding from
the completed login, including AccountID, UserID, UserName, and TRN. An arbitrary
AK/SK pair or a data-plane API key with copied identity fields is insufficient.
Root identities remain unsupported by `--mine`.

If authentication or the binding is unavailable, preserve the selected method:
use `arkcli auth login aksk` for explicit AK/SK intent, or the SSO login flow for
SSO. Do not automatically switch methods. Successful login replaces the other
method, and no previous SSO token is needed for AK/SK ownership filtering.

Endpoints and fine-tuning use `sys:ark:createdBy=IAMUser/<UserID>/<UserName>`.
Custom models use the backend's `Filter.Mine=true`; usage and billing retain
their documented Endpoint/API-key attribution rules. These filters do not grant
cloud permissions. The same subject can see different results when its SSO and
AK/SK credentials have different permissions.

## Rules for Agents

- Do not read or decode files under `~/.arkcli-bp/`.
- Do not ask the user to paste a user ID, token, or STS credential.
- Do not use `whoami` plus a client-side filter when the command already supports `--mine`.
- Do not assume that an ownership filter verified for another product is valid for BytePlus.
- Document the ownership rule in the capability-specific reference after the BP audit confirms it.
- For shell variables, avoid reserved names such as `UID`, `EUID`, `HOME`, `PATH`, `PWD`, and `USER`.
