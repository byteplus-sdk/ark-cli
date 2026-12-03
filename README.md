# BytePlus Ark CLI

BytePlus Ark CLI provides command-line access and Agent Skills for BytePlus Ark. This repository contains the public English Skills distributed with the CLI and the documentation required to use them from supported AI coding agents.

## Install

This Zsh command installs the package, verifies its entry, and activates it in
the current terminal. For Bash, replace `--activate-shell zsh` with `--activate-shell bash`.
Product-specific prefixes prevent collisions with other Ark CLI products:

```shell
{
  _arkcli_script=$(curl -fsS 'https://sf16-sg.tiktokcdn.com/obj/eden-sg/psjryh/ljhwZthlaukjlkulzlp/prod/install.sh') &&
  _arkcli_activation=$(printf '%s\n' "$_arkcli_script" | sh -s -- \
    --activate-shell zsh --install-npm @byteplus/ark-cli@latest) &&
  eval "$_arkcli_activation"
}
```

In PowerShell:

```powershell
& {
  $saved = $env:ARKCLI_INSTALL_NPM
  try {
    $env:ARKCLI_INSTALL_NPM = '@byteplus/ark-cli@latest'
    Invoke-Expression ((Invoke-WebRequest -UseBasicParsing 'https://sf16-sg.tiktokcdn.com/obj/eden-sg/psjryh/ljhwZthlaukjlkulzlp/prod/install.ps1').Content)
  } finally { $env:ARKCLI_INSTALL_NPM = $saved }
}
```

Specify an exact older version to downgrade, including packages that predate entry activation. A verified temporary current helper activates historical targets; new packages activate directly with lifecycle scripts disabled. The installer removes temporary helpers and leaves running helper/exp processes until they exit. Use ARKCLI_NPM_PREFIX and ARKCLI_NPM_REGISTRY to select a prefix and registry.

The managed entry selects the real product binary for the current terminal's
next `arkcli` command and new terminals that load their profiles. User-defined
aliases and functions remain under user control. Plain `npm install -g ...`
retains its installation behavior; the complete command above handles
activation in the calling terminal after mixed installations.

To skip Skills downloads and automatic installation for this npm install:

```shell
ARKCLI_SKIP_SKILLS=1 npm install -g @byteplus/ark-cli@latest
```

The same environment variable works across all products and internal/public npm packages. Only the exact value `1` enables it; all other values preserve the default behavior. CLI binary download, verification, installation, and initialization still run. Skills already included in the npm package remain part of that package. The setting is not persisted and does not remove existing Skills; you can still run `arkcli +connect` manually later. Do not substitute `ARKCLI_SKIP_POSTINSTALL=1`, which skips the entire hook, including binary downloads.

After installing the CLI, authenticate and install the bundled Skills into the supported local agents:

```shell
arkcli auth login
arkcli auth status
arkcli +connect
```

BytePlus CLI state is stored separately under `~/.arkcli-bp`.

## Skills

The [`skills/`](./skills) directory contains one capability-oriented Skill per Ark CLI domain. Each Skill uses the standard `SKILL.md` and `references/` layout and is written in English for BytePlus users.

The public Skill tree is derived from the Ark CLI source repository at a fixed commit. Product support is audited independently for BytePlus; the presence of a Skill documents the command surface and does not override the support status recorded by the product capability audit.

## Community

Scan the QR code to join the Ark CLI Lark user group for installation help, troubleshooting, bug reports, and usage discussions.

Do not share API keys, access keys, tokens, or other credentials in the group. For reproducible bugs, please also open a GitHub issue so the fix can be tracked.

<img src="./assets/lark-user-group.png" width="360" alt="Ark CLI Lark user group QR code" />

## Security

Do not disclose security issues through a public GitHub issue or the user group. Report them through the official BytePlus support channel.

## Links

- npm: <https://www.npmjs.com/package/@byteplus/ark-cli>
- GitHub Releases: <https://github.com/byteplus-sdk/ark-cli/releases>
- Bundled Skills: <https://github.com/byteplus-sdk/ark-cli/tree/main/skills>

## License

The public Skills and documentation are licensed under the [Apache License 2.0](./LICENSE).
