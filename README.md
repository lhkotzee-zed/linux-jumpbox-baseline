# linux-jumpbox-baseline

One clean Ansible playbook that turns a fresh Ubuntu 24.04 server into a hardened operations jump box.

## Why this exists

Every time you stand up a new Linux jump host or bastion VM, it is easy to skip a step or configure two servers slightly differently. Most beginner Ansible examples install Nginx and serve a "Hello World" page. This repo skips the web server and sets up the baseline an ops engineer actually needs on day one:

- Creates a dedicated non-root admin user (`ops`) with `sudo` access and installs your SSH public key.
- Locks down SSH with a validated drop-in config (`/etc/ssh/sshd_config.d/00-jumpbox-hardening.conf`) that disables root login and password authentication, validated before applying so you do not lock yourself out.
- Enables automatic unattended security patches (`unattended-upgrades`).
- Configures `ufw` to deny incoming traffic by default and allow SSH only (toggleable via `configure_ufw`).
- Installs everyday triage tools (`curl`, `jq`, `dnsutils`, `net-tools`, `tmux`).

Everything uses `ansible.builtin` modules only, so you do not need to install extra Galaxy collections.

## How to use it on a fresh Ubuntu VM

1. Copy the example inventory and put in your real server IP:

```bash
cp inventory.example.ini inventory.ini
```

2. Run a dry-run preview first to see what would change (note the JSON quoting so Ansible does not split the SSH public key on spaces):

```bash
ansible-playbook -i inventory.ini playbook.yml --check --diff -e "{\"ops_ssh_pubkey\":\"$(cat ~/.ssh/id_ed25519.pub)\"}"
```

3. Apply the baseline once the preview looks right:

```bash
ansible-playbook -i inventory.ini playbook.yml -e "{\"ops_ssh_pubkey\":\"$(cat ~/.ssh/id_ed25519.pub)\"}"
```

4. Run it a second time to verify idempotency — it should report `changed=0`.

### Testing inside a container

When testing inside a non-privileged Docker container where `ufw` cannot manage host firewall rules, turn off firewall changes on the command line:

```bash
ansible-playbook -i inventory.ini playbook.yml -e "configure_ufw=false" -e "{\"ops_ssh_pubkey\":\"$(cat ~/.ssh/id_ed25519.pub)\"}"
```

## Sample output (second run / idempotency check)

```text
PLAY RECAP *********************************************************************
jumpbox-test               : ok=9    changed=0    unreachable=0    failed=0    skipped=5    rescued=0    ignored=0
```

## Files

- `ansible.cfg` — clean defaults (YAML output, sudo enabled, retry files off).
- `inventory.example.ini` — placeholder inventory using an RFC 5737 example IP.
- `group_vars/all.yml` — user name, SSH key placeholder, firewall toggle, and package list.
- `playbook.yml` — the single playbook with all five hardening steps and one SSH reload handler.
- `.github/workflows/lint.yml` — syntax check and `ansible-lint` on push and pull request.

## Honest limitations

- Assumes your initial login user already has `sudo` access on Ubuntu 24.04.
- Uses a single drop-in file for SSH hardening rather than rewriting `/etc/ssh/sshd_config` or managing custom SSH ports.
- `ufw` is skipped when running inside non-privileged containers (`configure_ufw=false`).
- Does not configure fail2ban, MFA/PAM, VPN access, or centralized log shipping.
- Not designed as a multi-environment Ansible roles layout — it is intentionally one readable playbook for small fleets and individual jump boxes.
