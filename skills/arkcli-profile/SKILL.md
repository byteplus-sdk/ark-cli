---
name: arkcli-profile
version: 0.2.1
description: "Manage product-isolated BytePlus profiles: inspect and select profiles, create supported profile types, re-select project scope, synchronize API keys and Agent Plan / Coding Plan models, and choose default resources."
metadata:
  requires:
    bins: ["arkcli"]
  cliHelp: "arkcli profile --help"
---

# BytePlus profiles

Read [`../arkcli-shared/SKILL.md`](../arkcli-shared/SKILL.md) before using this
Skill.
The entire profile domain manages local identity state and rejects
`--dry-run`. Use `auth status/whoami` for ordinary admission and `resources`
for resource/default discovery. Reserve `profile show/list/keys list` for an
explicit Profile task: explain first that these commands can synchronize
remote keys and write back the local key inventory or default key. Obtain
explicit confirmation for mutations.

A profile is a local BytePlus configuration slice that binds a profile type,
the fixed BytePlus Region, project scope, identity, API keys, and default
resources. Selecting a profile does not switch product or tenant.

## Distinguish inspection from management

- A read-only check of identity, default-resource visibility or credential compatibility is not Profile management, even when the user supplies a profile name or type. Load the Auth and Resources Skills and hand off to them. Missing information does not authorize `profile show/list/keys list`.
- Before invoking `show/list/keys list` for an explicit Profile management task, send user-visible text stating both effects: online synchronization with the remote API key source, and possible writeback to local key inventory or the default key. For example: "This management query may synchronize remote API keys online and write back local key inventory or the default key."
- Saying "I will explain" is only a plan. Tool descriptions, private reasoning and the final answer after execution do not replace this disclosure. Do not describe these management queries as purely read-only or claim that local keys were unchanged without evidence.

## Supported profile types

| Type | Purpose |
|---|---|
| `platform` | Pay-as-you-go Platform Endpoint and inference usage. |
| `agent-plan` | Personal Agent Plan, using its dedicated API Key. |
| `agent-plan-team` | Agent Plan Team, using the assigned Running seat's API Key. |
| `coding-plan` | Personal Coding Plan usage. |
| `coding-plan-team` | Coding Plan Team usage through an assigned seat. |

Shared-package profiles use `agent-plan-team-shared-pool`, created only through the interactive Helper manual-Key flow with administrator permission, an active shared package and a concrete project. Existing shared-package profiles can be selected and inspected, but ordinary/seat Key refresh cannot repair them.

Do not suggest another profile type. The BytePlus profile Region is
`ap-southeast-1` or `eu-west-1`.

## When To Trigger

- listing profiles or identifying the active profile;
- switching the local default profile;
- creating or deleting a supported BytePlus profile;
- changing the active project scope;
- synchronizing or selecting profile API keys;
- inspecting Coding Plan model defaults;
- selecting a default text, image, or video resource.

## When NOT To Trigger

Use [`../arkcli-auth/SKILL.md`](../arkcli-auth/SKILL.md) for login and credential
health. Use [`../arkcli-resources/SKILL.md`](../arkcli-resources/SKILL.md) to
list resources currently visible to a profile.
Do not use profile mutation as a fallback for a missing resource, permission
error, or unsupported capability.

## Profile resolution

The effective profile is selected in this order:

```text
--profile
  > ARK_PROFILE
  > config default_profile
  > first valid platform profile
  > default sentinel
```

For commands that accept `--profile <name>`, Ark CLI uses that profile's
identity and configuration for the operation. It does not merely change the
name of the output target.

## Project scope

BytePlus can operate in a named project or across the account:

- `All account resources` is the user-facing account-wide option;
- account-wide profile names use the `accountwide` segment, for example
  `platform_ap-southeast-1_accountwide`;
- the account-wide internal sentinel is an implementation detail and must not
  be copied into commands or output explanations.

First login selects account-wide by default. Manual `profile create` keeps its
documented `default` project fallback unless the user selects or supplies
another project.

`arkcli profile project [<project-name>]` changes project scope without
reauthenticating, but it is not a simple field update:

```text
existing platform profile
  |
  +-- delete
  |
  +-- create a fresh platform profile for the selected project
  |
  +-- refresh Agent Plan / Coding Plan subscription and team-seat profiles
        |
        +-- update or create profiles available in the new project
        +-- remove profiles not available in the new project
```

The command requires confirmation and does not support `--dry-run`. Without a
positional project name, it loads the selectable BytePlus projects and includes
`All account resources`.

## Command map

| Command | Behavior |
|---|---|
| `arkcli profile list` | List local profiles and identify the default. |
| `arkcli profile show [profile]` | Show one profile with masked secrets and the derived data-plane URL. |
| `arkcli profile use [profile]` | Change the local default profile. |
| `arkcli profile create` | Create any supported type: `platform`, `agent-plan`, `agent-plan-team`, `coding-plan`, `coding-plan-team`. |
| `arkcli profile delete <profile>` | Delete a local profile; use `--yes` only after confirmation. |
| `arkcli profile rename <profile> --to <display-name>` | Change only the display label, not the internal profile key. |
| `arkcli profile project [<project-name>]` | Replace the Platform project slice and refresh Agent Plan / Coding Plan profiles. |
| `arkcli profile apikey list|use|refresh` | Inspect, select, or synchronize the profile-specific ordinary or team-seat API key source; an empty refresh fails without clearing local keys. |
| `arkcli profile models list|refresh` | Inspect or refresh Agent Plan / Coding Plan model defaults. |
| `arkcli profile set-default <id>` | Save a default resource for one modality. |

## Guard Checklist

1. For ordinary admission, do not inspect or change Profile state. Use:

   ```bash
   arkcli auth status --format json
   arkcli auth whoami --format json
   arkcli resources list --modality text --format json
   ```

2. When the user explicitly asks to inspect or manage Profile state, explain
   the possible key synchronization and writeback before running:

   ```bash
   arkcli profile show --format json
   arkcli profile list --format json
   ```

3. Before `create`, `delete`, or `project`, state the exact local configuration
   impact and obtain confirmation.
4. Before `use`, `rename`, `keys use`, `keys refresh`, `models refresh`, or
   `set-default`, state the target profile.
5. Override personal subscription detection with `--plan-tier` only when explicitly requested: small/medium/large/max for `agent-plan`, lite/pro for `coding-plan`.
6. For `agent-plan`, use the dedicated `RealAgentPlanPersonal` API Key source; for `agent-plan-team`, use the assigned Running seat Key. Never substitute an ordinary Key. Personal Plan credential export requires the common agreement gate; do not bypass it with a headless environment override.
7. Do not edit `~/.arkcli-bp/` or `config.yaml` directly.
8. Treat API-key sources as profile-specific: `platform` and personal
   `coding-plan` use the ordinary pool; `coding-plan-team` uses a Running
   seat's key. `auth apikey` only selects from the ordinary pool and cannot
   repair a team profile.

## References

- Create a profile:
  [`references/arkcli-profile-create.md`](references/arkcli-profile-create.md)
- Manage API keys:
  [`references/arkcli-profile-keys.md`](references/arkcli-profile-keys.md)
- Select a default resource:
  [`references/arkcli-profile-set-default.md`](references/arkcli-profile-set-default.md)
- Maintainer regression cases:
  [`references/evals.md`](references/evals.md)

Never change product, account, Region, or tenant as a fallback for a missing
profile or resource.
