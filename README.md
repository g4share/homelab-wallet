# Homelab Wallet

## Contents

- [About](#about)
  - [Where secrets are stored](#where-secrets-are-stored)
  - [How it works](#how-it-works)
- [Deploy with Ansible](#deploy-with-ansible)
  - [Clone the repository](#1-clone-the-repository-on-the-mac)
  - [Install Ansible](#2-install-ansible-on-the-mac)
  - [Set the target in inventory](#3-set-the-target-in-inventoryyml)
  - [Check site variables](#4-check-the-variables-in-siteyml)
  - [Create the host configuration](#5-create-the-host-configuration-file)
  - [Create the container access group](#6-create-the-container-access-group-once)
  - [Run the deployment](#7-run-the-deployment)
  - [Check the service](#8-check-the-service-on-the-target-machine)

## About

Homelab Wallet is a command-line application that retrieves selected values from Bitwarden Password Manager Secure Notes and writes them to files or standard output.

It is intended for services that need secrets at runtime. Store the source values in Bitwarden, describe which values to select in the app configuration, and let Homelab Wallet materialize them where the service can read them instead of hard-coding them in application or deployment files.

### Where secrets are stored

The Bitwarden Password Manager vault is the source of truth: the original secrets stay in your online vault, and Homelab Wallet does not delete or change them. The app reads the selected values when it runs and writes copies to the configured output destinations. Those copies are local to the machine running the app; use an appropriate destination, such as a RAM-backed directory, if they should not persist on disk. Vault access remains protected by your Bitwarden account and credentials.

### How it works

1. The app invokes the [Bitwarden CLI (`bw`)](https://bitwarden.com/help/cli/) to sync and read the vault.
2. It finds the Secure Note named in the configuration and parses the JSON in that note's **Notes** field.
3. It applies the configured JSONPath query. A query must return exactly one value.
4. It writes the result to a file or to standard output.

Custom-field references in resolved JSON values use `${FIELD_NAME}`. Use `$${...}` when the literal text `${...}` should be preserved.

## Deploy with Ansible

In this guide, the Mac is the control machine: it is where you clone the repository and run Ansible. The host selected in inventory is the target machine: Ansible connects to it and installs Homelab Wallet there. By default, Ansible downloads the published release from GitHub and verifies its checksum. Go is not needed for this deployment mode.

### 1. Clone the repository on the Mac

    git clone https://github.com/g4share/homelab-wallet.git
    cd homelab-wallet

If you already have a checkout, go to its directory and run git pull.

### 2. Install Ansible on the Mac

    brew install ansible
    ansible --version

Ansible runs on the Mac and connects to the target machine over SSH. Do not install Ansible, Go, Git, or an Ansible agent on the target. The target needs Python for Ansible's remote modules; the playbook installs the Homelab Wallet binary, Bitwarden CLI, configuration, and service files there.

### 3. Set the target in inventory.yml

Edit [deploy/ansible/inventory.yml](deploy/ansible/inventory.yml). The current target machine entry is:

| Inventory key | Current value | Purpose |
| --- | --- | --- |
| Host alias | `rpi4` | Name Ansible uses for this target in the inventory. |
| `ansible_host` | `10.0.0.14` | Target machine's IP address or hostname. |
| `ansible_user` | `gmunteanu` | SSH account Ansible uses to connect to the target. |
| `bitwarden_cli_asset` | `bw-bit-linux-arm64-2026.11.0` | Native Bitwarden CLI release asset for the target's OS and architecture. |

For another target, change these values and create the matching host configuration file in the next step.
In the Compose file, the secret name and mount path must match the container's environment. The [beszel-agent.yml](deploy/compose-example/beszel-agent.yml) example stores persistent data in `/var/lib/beszel-agent` and mounts secret files separately under `/run/secrets`.

### 4. Check the variables in site.yml

The defaults in [deploy/ansible/site.yml](deploy/ansible/site.yml) are:

| Variable | Default | Purpose |
| --- | --- | --- |
| bitwarden_group | bitwarden | Service group. |
| bitwarden_user | bitwarden | Restricted service account. |
| bitwarden_home | /var/lib/bitwarden | Install and working directory on the target machine. |
| bitwarden_shell | /usr/sbin/nologin | Disables interactive login for the service account. |
| bitwarden_home_mode | 0750 | Service home directory permissions. |
| homelab_wallet_release_tag | latest | GitHub release to install; use a tag to pin a version. |
| homelab_wallet_target_os | linux | Release archive operating system. |
| homelab_wallet_target_arch | arm64 | Release archive architecture. |
| homelab_wallet_build_from_source | false | false downloads the GitHub release. Set true to compile the app on the control machine and deploy that build. |
| homelab_wallet_build_dir | deploy/ansible/.build | Build output directory, used only when homelab_wallet_build_from_source is true. No build runs with the default false setting. |
| force_credentials | false | Set true to replace existing encrypted credentials. |

For the normal GitHub deployment, leave latest and false as the release tag and source-build setting. Ansible gets the release metadata, downloads the Linux ARM64 archive and SHA256SUMS, verifies the checksum, and installs the binary on the target machine. It downloads the native Bitwarden CLI separately using bitwarden_cli_asset.

### 5. Create the host configuration file

Create or update deploy/ansible/roles/homelab_wallet/files/config-<ansible_host>.json in the checkout. For the inventory above, name it config-10.0.0.14.json.

Ansible copies this file to /var/lib/bitwarden/config.json on the target machine and restricts its permissions. Do not create the destination file manually. Use the Bitwarden server region where your account was created. This example uses EU; the EU and US accounts and vaults are separate.

    {
      "bitwarden": {
        "cli_path": "./bw",
        "server_url": "https://vault.bitwarden.eu",
        "client_id": "file://${CREDENTIALS_DIRECTORY}/bw-client-id",
        "client_secret": "file://${CREDENTIALS_DIRECTORY}/bw-client-secret",
        "master_password": "file://${CREDENTIALS_DIRECTORY}/bw-master-password"
      },
      "secrets": [
        {
          "note": "beszel-agent",
          "query": "$.items[?@.type == \"BESZEL_AGENT_KEY\"].value",
          "output": "file:///dev/shm/homelab-wallet/secrets/beszel/BESZEL_AGENT_KEY?group=dock-beszel-agent&mode=0240&dir_mode=0710"
        }
      ]
    }

Do not put credential values in this JSON, inventory, or site.yml. On first deployment, Ansible prompts for the Bitwarden API client ID, client secret, and master password, encrypts them with systemd-creds, and stores them under /etc/credstore.encrypted. systemd provides the decrypted credential files to the app at runtime through CREDENTIALS_DIRECTORY.

### 6. Create container access users and groups once

Create a separate non-login host user and group for each container that needs secret access. The helper reserves IDs 5000–5999. For containers configured with a specific runtime UID:GID, use the matching IDs. The [beszel-agent.yml](deploy/compose-example/beszel-agent.yml) example uses `5000:5000`.

The [home-stack-dns.yml](deploy/compose-example/home-stack-dns.yml) example keeps Pi-hole's default container user and adds GID 5001 as a supplementary group with `group_add`. Create the matching host account and group as well. This lets Pi-hole read its password file without changing the image's runtime user.

For another container, choose an unused ID, create its host user and group with the helper, add the numeric GID to the container's Compose `group_add`, and add the group name to that host's `homelab_wallet_supplementary_groups` in the inventory. Set the output URI's `group`, `mode`, and `dir_mode` options to grant the container group read access.

Run these commands from the Mac:

    scp deploy/ansible/add-container-user.sh gmunteanu@10.0.0.14:~/add-container-user.sh
    ssh -t gmunteanu@10.0.0.14 'sudo bash ~/add-container-user.sh dock-beszel-agent 5000'
    ssh -t gmunteanu@10.0.0.14 'sudo bash ~/add-container-user.sh dock-pihole 5001'

The host output configuration grants each group read access only to its own secret files. Ansible renders the [homelab-wallet.service.j2](deploy/ansible/roles/homelab_wallet/templates/homelab-wallet.service.j2) unit with the supplementary groups configured for each host, so the Go app can set file ownership. Pi-hole's password file uses mode `0240` and directory mode `0710`: the `bitwarden` owner can update the file, `dock-pihole` can read it, and unrelated users have no access. The Ansible playbook does not deploy these container examples automatically.

The target machine must be reachable over SSH, allow sudo, have Python and internet access, and run systemd 250 or newer. The current target has no usable TPM. Without TPM binding, someone with access to the system disk may obtain both the systemd host key and encrypted credentials. The running root account can read credentials supplied to the service.

### 7. Run the deployment

From the repository root on the control machine (Mac):

    ansible-playbook -i deploy/ansible/inventory.yml --ask-pass --ask-become-pass deploy/ansible/site.yml

The playbook targets every host in the inventory by default. To deploy to only one host, add `--limit` with its inventory name. For example, to deploy only to RPi5:

    ansible-playbook -i deploy/ansible/inventory.yml --limit rpi5 --ask-pass --ask-become-pass deploy/ansible/site.yml

Ansible asks for the SSH and sudo passwords. It prompts for each Bitwarden credential only if its encrypted file is missing. To replace the encrypted credentials, add -e force_credentials=true:

    ansible-playbook -i deploy/ansible/inventory.yml --ask-pass --ask-become-pass -e force_credentials=true deploy/ansible/site.yml

To pin a GitHub release, set homelab_wallet_release_tag:

    ansible-playbook -i deploy/ansible/inventory.yml --ask-pass --ask-become-pass -e homelab_wallet_release_tag=v0.1.0 deploy/ansible/site.yml

### 8. Check the service on the target machine

    sudo systemctl status homelab-wallet.service
    sudo journalctl -u homelab-wallet.service -b --no-pager
