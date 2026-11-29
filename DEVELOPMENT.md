# Development

This guide covers running and building Homelab Wallet from a local checkout. For deployment instructions, see [`README.md`](README.md#deploy-with-ansible).

## Prerequisites

- macOS with Apple Silicon or Intel, or another supported Go development environment
- Git, to clone the repository
- Go at the version required by [`go.mod`](go.mod)
- A Bitwarden Password Manager account
- Bitwarden's standalone native CLI executable, `bw`

### Install Go on macOS

If Homebrew is already installed, open Terminal and run:

```sh
brew install go
```

Check that Go is available and print its installed version:

```sh
go version
```

Compare the installed Go version with the `go` version near the top of [`go.mod`](go.mod). If Homebrew's current Go is older than the version required by this project, install a suitable Go release using the [official Go downloads](https://go.dev/dl/) and follow its macOS installation instructions.

If Homebrew is not installed, follow the [official Homebrew installation instructions](https://brew.sh/), then run `brew install go`.

### Install Bitwarden's native CLI

On an Apple Silicon Mac, run the repository's installer from the project root, using a matching asset from the [Bitwarden CLI releases](https://github.com/bitwarden/clients/releases):

```sh
./install_bw.sh -a bw-bit-macos-arm64-2026.11.1
```

The asset name includes the product build (`bit`), operating system (`macos`), architecture (`arm64`), and release version (`2026.11.1`). The script downloads and extracts the asset into the project directory, replacing an existing `bw`. For Intel Macs, select the matching macOS x64 asset instead. The app uses `bw` from `PATH` by default; `cli_path` can also specify its path.

## Configure Bitwarden

Create a Bitwarden **Secure Note**. Put the JSON payload in its **Notes** field. This payload format is defined by Homelab Wallet. For example:

```json
{
  "name": "beszel-agent",
  "items": [
    {
      "type": "BESZEL_AGENT_KEY",
      "value": "${BESZEL_AGENT_KEY}"
    },
    {
      "schema": "rpi4",
      "type": "BESZEL_AGENT_TOKEN",
      "value": "${BESZEL_AGENT_TOKEN-RPI4}"
    },
    {
      "schema": "rpi5",
      "type": "BESZEL_AGENT_TOKEN",
      "value": "${BESZEL_AGENT_TOKEN-RPI5}"
    }
  ]
}
```

Add custom fields to the same Secure Note. Name each field exactly as its placeholder and enter the corresponding secret as the field value. Choose **Hidden** for sensitive values so Bitwarden masks them in its interface; Homelab Wallet can still read them through the CLI after the vault is unlocked. See [Bitwarden's custom fields guide](https://bitwarden.com/help/custom-fields/).

![Bitwarden custom fields with the secret values hidden](docs/images/bitwarden-custom-fields.png#gh-light-mode-only)
![Bitwarden custom fields with the secret values hidden](docs/images/bitwarden-custom-fields-dark.png#gh-dark-mode-only)

Custom-field reference behavior:

- References are resolved only against custom fields on the same Secure Note.
- Field names are matched exactly and are case-sensitive.
- Text and Hidden fields resolve to strings.
- Checkbox/Boolean fields resolve to JSON `true` or `false`.
- Linked fields are not supported.
- Write `$${...}` when the literal text `${...}` should remain unchanged.
- `schema` and `type` can distinguish entries, such as the `rpi4` and `rpi5` tokens.
- The JSON `name` labels the payload. The app's configured `note` must match the Secure Note's Bitwarden title.

## Configure a local run

By default, the app reads `config.json` from the current working directory. The `-config` flag selects another file. Create a local configuration with the shape below and set `note` to the exact Bitwarden Secure Note title.

```json
{
  "bitwarden": {
    "cli_path": "bw",
    "server_url": "https://vault.bitwarden.eu",
    "client_id": "file:///path/to/client-id",
    "client_secret": "file:///path/to/client-secret",
    "master_password": "file:///path/to/master-password"
  },
  "secrets": [
    {
      "note": "beszel-agent",
      "query": "$.items[?@.type == \"BESZEL_AGENT_TOKEN\" && @.schema == \"rpi4\"].value",
      "output": "file:///run/homelab-wallet/secrets/BESZEL_AGENT_TOKEN"
    }
  ]
}
```

This example uses the [Bitwarden EU cloud](https://vault.bitwarden.eu). Bitwarden EU (`vault.bitwarden.eu`) and US (`vault.bitwarden.com`) accounts and vaults are separate: credentials and vault contents from one region are not shared with the other. Use the server URL for the region where your account was created. See Bitwarden's [server region guide](https://bitwarden.com/help/choose-my-server/).

Configuration details:

- `cli_path` may be `bw` when the executable is available through `PATH`; it may also be an executable path.
- `client_id`, `client_secret`, and `master_password` accept literal strings or `file://` references. Use local files to avoid putting development credentials directly into JSON.
- If the CLI is unauthenticated, the app uses `client_id` and `client_secret` to log in. Alternatively, sign in with `bw login` first. The API key credentials are not needed for an already signed-in CLI session.
- When run in a terminal, an empty `master_password` lets the Bitwarden CLI prompt during unlock. This interactive mode is unsuitable for a systemd service. See the [Bitwarden CLI unlock instructions](https://bitwarden.com/help/cli/#unlock).
- Each `secrets` entry contains a JSONPath query over the Secure Note's **Notes** JSON and an output destination.
- Use `file://<path>` to write a file or `stdout` to print the selected value. File outputs support `group`, `mode`, and `dir_mode` query options. For example:

  ```text
  file:///dev/shm/homelab-wallet/secrets/beszel/BESZEL_AGENT_TOKEN?group=dock-beszel-agent&mode=0240&dir_mode=0710
  ```

  `group` sets the file and parent-directory group. `mode` sets the file permissions and defaults to `0600`. `dir_mode` sets parent-directory permissions and defaults to `0700`. Permission values use octal notation.
- Local configuration may contain credentials. Keep it private and do not commit real credentials.

The app reads the configured Bitwarden credentials as plaintext while it runs. In production, systemd credentials can encrypt those credentials at rest and provide decrypted files to the service at runtime through `CREDENTIALS_DIRECTORY`. Values selected from Bitwarden are written as plaintext to their configured outputs. A production deployment can use `/dev/shm` for memory-backed output files.

## Run locally

From the project root, run the app using `config.json`:

```sh
go run ./cmd/homelab-wallet
```

Select a different config or log level with flags:

```sh
go run ./cmd/homelab-wallet -config /path/to/config.json -log-level debug
```

Supported levels are `debug`, `info`, `warn`, and `error`. The default is `info`. `HOMELAB_WALLET_LOG_LEVEL` sets the default level when `-log-level` is omitted.

Build a local executable:

```sh
go build -trimpath -o homelab-wallet ./cmd/homelab-wallet
```

## Deploy with Ansible using a local build

### Install Ansible on macOS

With Homebrew installed, install Ansible on your Mac:

```sh
brew install ansible
```

Confirm the installation:

```sh
ansible --version
```

See the [Homebrew Ansible formula](https://formulae.brew.sh/formula/ansible) and [Ansible installation guide](https://docs.ansible.com/projects/ansible/latest/installation_guide/) for details.

Ansible runs on your Mac and connects to the Raspberry Pi over SSH. Nothing needs to be installed manually on the Pi to set up Ansible: do not install Ansible, Go, Git, or an Ansible agent there. Ansible uses Python already present on the target for its remote modules. The playbook installs the Homelab Wallet application and Bitwarden CLI.

### Deploy using a local source build

Ansible normally installs the published application release. To have Ansible compile the app on your Mac and install the resulting Linux ARM64 binary on the Raspberry Pi, install Go and Git on the Mac, then run from the project root:

```sh
ansible-playbook -i deploy/ansible/inventory.yml --ask-pass --ask-become-pass -e homelab_wallet_build_from_source=true deploy/ansible/site.yml
```

This setting changes only how Ansible obtains the Homelab Wallet binary; the rest of the deployment still runs as described in [`README.md`](README.md#deploy-with-ansible).
