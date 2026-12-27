# Notes — linux-jumpbox-baseline

## How it works

This repo is one self-contained Ansible playbook that brings a fresh Ubuntu 24.04 server to a repeatable jump-box baseline:

1. `ansible.cfg` sets readable defaults so commands stay short.
2. `inventory.example.ini` shows the host layout with a placeholder IP; real `inventory.ini` stays out of Git.
3. `group_vars/all.yml` holds the few values you might change (`ops_user`, `ops_ssh_pubkey`, `configure_ufw`, and `jumpbox_packages`).
4. `playbook.yml` checks that an SSH public key was passed, creates the `ops` user with sudo access, writes its `authorized_keys` file, deploys a validated SSH hardening drop-in config, installs triage tools and `unattended-upgrades`, configures `ufw` when enabled, and reloads SSH via a handler only when the config changed.

Because every task uses `ansible.builtin` modules, the playbook works out of the box with plain `ansible-core` and needs no Galaxy collections.

## Change log

- Initial Slice 1 scaffold: `ansible.cfg`, `inventory.example.ini`, `group_vars/all.yml`, `playbook.yml`, and `.gitignore`.
- Slice 2: added `.github/workflows/lint.yml`, `README.md`, and `NOTES.md`.

## Issues & fixes

- **Task order for `ufw` check:** Initially the playbook ran `ufw status verbose` before installing `ufw`. Moved the `apt` install task directly above the status check so minimal images do not fail before checking firewall state.
- **No `ansible.posix` dependency:** Used `ansible.builtin.file` and `ansible.builtin.copy` to write `authorized_keys` instead of `ansible.posix.authorized_key`, keeping the repo self-contained with zero extra collection installs.
- **Truncated SSH key on plain `-e` flag:** Passing `-e "ops_ssh_pubkey=$(cat ...)"` caused Ansible's key=value parser to split on spaces and write only `ssh-ed25519` into `authorized_keys`. Switched documented examples to JSON extra-vars and tightened the `pre_tasks` assertion to require at least two whitespace-separated parts (`type` and `key`).

## Improvements

- Added a `pre_tasks` assertion for `ops_ssh_pubkey` so the playbook fails loudly before disabling password logins if someone forgets to pass a key.
- Added `validate: /usr/sbin/sshd -t -f %s` on the SSH drop-in config so broken syntax is caught before SSH ever reloads.
