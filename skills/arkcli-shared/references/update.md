# Version checks and explicit upgrades

This reference only answers whether the installed BytePlus Ark CLI is current
and applies an upgrade that the user explicitly requested. It does not access a
business account, so do not run `auth status` first.

The reading and writing of `update.mode`, its default, and automatic production
gates belong to
[`../../arkcli-config/SKILL.md`](../../arkcli-config/SKILL.md). Never infer
active automatic consent from a discovered release or postinstall enrollment.
The config Skill owns fresh-install pending evidence, registry-latest
reconciliation, exact-receipt rotation, and persistent version pins.

Every Agent invocation in this reference must retain the
`ARKCLI_CALLER_TYPE=ai_agent` metadata below. Besides attribution, it ensures an
AI Skill never consumes human enrollment grace, activates exact consent, or
schedules automatic work. Do not remove caller metadata to imitate a human
command.

## Check only

Read the zero-network local cache first:

```bash
ARKCLI_NO_UPDATE_NOTIFIER=1 \
ARKCLI_CALLER_TYPE=ai_agent \
ARKCLI_CALLER_NAME=<agent-id> \
ARKCLI_SKILL_NAME=arkcli-shared \
arkcli --format json update --check
```

Interpret `status`, not only the compatibility field `update_available`:

| `status` | Meaning | Agent action |
|---|---|---|
| `unknown` | No valid cache exists for this distribution | Report unknown; use `--refresh` only when a live answer is needed |
| `up_to_date` | Cache or registry confirms current is not older than latest | Report up to date and include `source` |
| `update_available` | `latest` is strictly newer than `current` | Report the version delta; do not update automatically |

`source` is `none`, `cache`, or `registry`; `checked_at` records the cache or
query time. Refresh only when the user needs a live answer:

```bash
ARKCLI_NO_UPDATE_NOTIFIER=1 \
ARKCLI_CALLER_TYPE=ai_agent \
ARKCLI_CALLER_NAME=<agent-id> \
ARKCLI_SKILL_NAME=arkcli-shared \
arkcli --format json update --check --refresh
```

`--refresh` queries the npm registry embedded in the current binary. Preserve
registry failures. Never present stale cache data as a live result, and never
interpret `status=unknown` as no update or up to date.

## Explicit upgrade

Enter the write flow only when the user explicitly asks to upgrade in the
current turn. Check first, show `current -> latest` and the distribution, then
obtain confirmation. Add `--yes` to a non-interactive invocation only after
that confirmation:

```bash
ARKCLI_NO_UPDATE_NOTIFIER=1 \
ARKCLI_CALLER_TYPE=ai_agent \
ARKCLI_CALLER_NAME=<agent-id> \
ARKCLI_SKILL_NAME=arkcli-shared \
arkcli update --yes
```

Explicit `arkcli update` and `arkcli update --check` remain available in every
mode. `disabled` stops only silent installation. `disabled` still allows implicit checks and version notices.

After a background automatic patch update commits and releases its update locks,
the newly installed binary silently runs bare `+connect` once. The matching
BytePlus CDN Skills have already been staged with that version, so this reads
the local snapshot without `--refresh`. Output goes to `update-apply.log`.
If Agent Skill sync fails, the CLI update remains committed; inspect the log
and retry with `arkcli +connect`.

For a persistent version pin, do not only downgrade with npm. Instruct the user
to persist `arkcli config set update.mode disabled` before installing an exact
version. A reinstall never reuses the old exact receipt: current latest
preserves the mode and reissues consent for existing `automatic`, while
non-latest persists `disabled`. Installing `@latest` does not turn `disabled`
back into `automatic`; recover by installing latest and then explicitly setting
automatic.

`update` launches npm and is classified as `opaque_external_execution`; it
does not support `--dry-run`. Do not invent Client Preview or bypass the
product command with a raw API. Use the version delta and explicit confirmation
as the safety boundary.

Report success only when npm finishes, the package under the same npm global
root equals `latest`, and the npm-managed target executable's `--version` also
equals `latest`. Never report success after a command or verification failure.

## Failure and platform routing

- Missing npm: relay the CLI's manual command; do not install Node or npm.
- npm prefix, Node, or NVM mismatch: stop and ask the user to activate the Node
  environment that installed this Ark CLI. Never update a different PATH
  prefix.
- Non-npm running binary: explain that the current copy is unaffected. A
  verified npm package still does not mean that copy changed.
- On Windows, the immediate explicit-update result is only scheduled. Report
  completion only after a new `arkcli --version` shows the target or
  `update-apply.log` records `installed and verified`.
- Preserve the previous installation, logs, and `.arkcli-update-*` recovery
  directories after a Windows failure. Never describe failure as partial
  success.
- On macOS and Linux, explicit update retains manual npm-upgrade semantics. Do
  not describe the automatic atomic-cutover path as part of the explicit
  command.

Do not simulate automatic updates with cron, a system service, or an Agent
scheduled task. Never interrupt a normal business command or change its exit
code because an update exists.


## Installation and default entry

The last successful installation selects the default command, including product/source switching and explicit downgrades. For BytePlus, use `~/.local/share/arkcli-npm/byteplus` as the npm prefix and the explicit npmjs registry. After npm succeeds, invoke the new package's `scripts/run.js` with `_install-entry --source npm --shell bash|zsh`, capture stdout, and evaluate it in the same parent-shell installation command. This explicit step also works with `--ignore-scripts`. On PowerShell, use its actual `$PROFILE` and the prefix-local `node_modules/@byteplus/ark-cli/scripts/run.js`.

The managed entry lives in `.arkcli-managed` under the user bin directory, outside npm's registered bin file. It delegates to the owned npm shim or native recovery entry. Old uninstall and background update must not change the selected default. Preserve user aliases/functions; report any remaining shadowing. Record installation status, actual bare-command path, version, and compiled product separately. An agent subprocess cannot change the user's already-open parent terminal.

Native Shell supports `--activate-shell bash|zsh|sh`; stdout contains only the installed CLI's activation fragment and installation logs go to stderr. The parent shell applies it within the same command. Original bare npm/curl commands retain their installation capability but do not promise immediate cross-install selection. `_install-entry` is hidden local maintenance and does not support Client Preview; never add `--dry-run`.
