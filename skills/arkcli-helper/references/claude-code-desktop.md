# Claude Code Desktop

CLI `configured` requires ArkCLI ownership: built-in configuration stores `managed_by=arkcli` and a connection fingerprint in the existing `helper/claude-model-picker.json` sidecar and checks it against current settings. A URL, key, model, timeout or preference alone is not ownership. Older settings without a fingerprint remain usable but are not automatically adopted; an explicit configure writes the marker. Unrelated preferences do not invalidate ownership, while changed connection fields do. Desktop checks its native receipt, connection and selected entry; app consumption remains unverified.

Use `claude-code --claude-profile desktop` for the Code tab in Claude Desktop. This sets Desktop's app-wide third-party inference configuration and can also affect its other inference features.
Claude Code is one catalog product. Select `--claude-profile cli|desktop|all`; configure/status default to CLI. The wizard asks for the client after selecting Claude Code. With `all`, both clients consume the same resolved profile, key, default model, and full ModelList in one file and managed-service transaction.

```bash
arkcli helper configure claude-code --claude-profile desktop --profile <coding-plan-profile> --model <direct-model-name>
arkcli helper configure claude-code --claude-profile desktop --profile <platform-profile> --endpoint <ep-id>
arkcli helper status claude-code --claude-profile desktop --format json
arkcli helper reset claude-code --claude-profile desktop
```

Existing BytePlus profile and text Endpoint eligibility checks apply to profile mode. Custom endpoint parameters and `helper params` are supported without login. A custom Desktop connection preserves the supplied URL, credentials, and model IDs directly and does not start the local ArkCLI gateway. No Helper command supports `--dry-run`.
The wizard writes native Desktop configuration and finishes without configuring MCP, Skills, hooks, or add-ons.

On macOS, ArkCLI writes a product-specific UUID entry under `~/Library/Application Support/Claude-3p/configLibrary/`, registers it in `_meta.json`, sets `appliedId`, and merges `deploymentMode=3p` into both `Claude/claude_desktop_config.json` and `Claude-3p/claude_desktop_config.json`. Other entries, MCPs and preferences are retained. Windows uses `%APPDATA%/Claude` and `%LOCALAPPDATA%/Claude-3p`; Linux uses the user config directory. `CLAUDE_USER_DATA_DIR` selects a custom app data directory.
The entry's `.arkcli.json` receipt records `managed_by=arkcli`, a connection fingerprint and before/applied snapshots. Receipts can contain restoration credentials: all configuration files use `0600` and must not be printed or shared. The private `~/.arkcli-bp/helper/claude-code-desktop/` artifact remains for migration and gateway lifecycle management. Native files contain the local gateway token on macOS and Windows; upstream credentials stay in `gateway/gateway.json`. CLI settings and shell startup files are unchanged.

`inferenceModels` contains the full model list, selected model first. macOS and Windows use stable `claude-arkcli-<hash>` gateway routes and real names in `labelOverride`; the gateway translates requests and response model fields. No model capabilities are invented. Linux requires a gateway with Desktop-compatible routes for non-Claude models.

Restart Desktop after configuration. If a sign-in page appears, choose the saved Gateway configuration on this device. No developer menu, manual Import or Apply is required. Device policies can override local configuration.

Configure returns `status=configured`, `runtime_verified=false`. The existing `preparation` envelope reports `status=configured`, `prepared=true`, `activation_known=false`, `model` and `models`. This proves a native file write, not app loading or successful inference. Status requires a matching native receipt, connection, applied selection and deployment mode; unrelated preferences do not invalidate ownership. List/status retain separate client states under one Claude Code product. `--claude-profile all` configure returns `configured`. Installation may remain unknown.
Legacy preparation-only files retain `pending_activation`; configure again to migrate. Connector accepts both formats but shows native configuration as saved, with a restart hint and no import path.

Reset requires explicit `--claude-profile cli|desktop|all`. Desktop returns `status=reset`, restores the selected native profile and original selection from the v0 snapshot, preserves unrelated library entries, and removes preparation and the ArkCLI gateway. Later edits to the managed profile are overwritten by its pre-configuration baseline; do not promise that those edits survive snapshot restoration. A credential-free cleared receipt prevents repeat reset from deleting user changes. Previously manually imported independent entries are not adopted. Invalid files or receipts fail without blind overwrites; file/service failures roll back. Restart Desktop after reset. Reconfiguration writes updated keys/models directly; no re-import is needed.

On macOS configure installs a per-user launchd LaunchAgent, and on Windows a per-user Task Scheduler task; both wait for local health before returning. The service survives terminal exit and restarts after a crash or at user login. Its port, local token, and model routes remain stable. A managed executable copy makes it independent of the original CLI installation path. Reconfiguration updates the copy; a failed update restores the previous files and previously running service. The all-client transaction covers both files and service state.

`preparation.gateway` reports managed, supervisor, label, address, running, pid, and the last upstream HTTP status. Health checks contact only loopback and do not validate upstream credentials. In-flight requests fail when the process dies; users retry in Desktop. The gateway never replays requests or follows upstream redirects. It listens only on IPv4 loopback, authenticates a separate local token, exposes only model/message/token-count/health operations, and never forwards client cookies or credentials to the upstream. An occupied port fails configuration without killing another process.

Official gateway support targets Claude. The adapter solves route validation and forwarding, while actual model capabilities and complete Desktop sessions still require runtime verification.


After configuration, both the command and wizard print the exact reset command and its client scope. Non-interactive JSON also includes `reset_hint`; for `all`, the hint explains both clients and the single-client alternatives.

Sources: [configuration format](https://claude.com/docs/third-party/claude-desktop/configuration-format), [import flow](https://claude.com/docs/third-party/claude-desktop/in-app-configuration), [model list](https://claude.com/docs/third-party/claude-desktop/configuration#inferencemodels), [Code settings](https://claude.com/docs/third-party/claude-desktop/code#always-applied).

## Configuration profile contract

Use `--claude-profile cli|desktop` to select the target for configure, params, status and reset. `--profile` still selects the ArkCLI credential profile. `all` explicitly selects both Claude configurations; reset always requires an explicit target. JSON reports `config_scope: "profile"` and `profile_name`, with `profiles` for aggregate results. The old hidden `--client` flag and `client`/`clients` output fields remain compatibility aliases; conflicting flags fail before any write. Existing native files and ownership records are reused, so configurations written by earlier versions can still be inspected and reset. Custom configuration uses `custom-config.profiles.cli`/`.desktop`; the old `clients` envelope is accepted alone but cannot be combined with `profiles`.

The canonical configuration target is `target: {harness, scope, profile}` in configure/status/reset output. Use `target.profile` to identify the native configuration; `--profile` still selects the ArkCLI credential profile.
