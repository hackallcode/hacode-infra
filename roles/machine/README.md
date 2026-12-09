# hacode.infra.machine

Baseline host setup. Each component is a separate sub-task file and can be turned on/off individually with a boolean
toggle. Defaults are conservative: things that need explicit input (DNS server, Docker, Cockpit, NVIDIA, AI CLIs) are
off by default.

## Toggles

| Variable                      | Default | Component                                                                  |
|-------------------------------|---------|----------------------------------------------------------------------------|
| `machine_users_enabled`       | `true`  | create users from `machine_users`, install SSH keys, remove bootstrap user |
| `machine_ssh_enabled`         | `true`  | harden sshd via `sshd_config.d/00-hacode.conf`: disable root login, password auth, keepalives; drop `machine_ssh_dropins` fragments |
| `machine_system_enabled`      | `true`  | hostname + aliases in /etc/hosts, locale, motd, /usr/local/bin in PATH     |
| `machine_swap_enabled`        | `true`  | swap file at `/swapfile` (size configurable)                               |
| `machine_disks_enabled`       | `true`  | mount extra block devices listed in `machine_disks` via fstab (no-op when `machine_disks` is empty) |
| `machine_packages_enabled`    | `true`  | upgrade + install curated package set                                      |
| `machine_zsh_enabled`         | `false` | install oh-my-zsh and (optionally) copy theme/aliases                      |
| `machine_firewall_enabled`    | `true`  | firewalld default zone + services/ports + port forwarding + masquerade     |
| `machine_selinux_enabled`     | `true`  | set SELinux mode (default: permissive)                                     |
| `machine_raspberry_enabled`   | `true`  | Raspberry-only knobs; auto-skipped on non-RPi                              |
| `machine_journald_enabled`    | `true`  | persistent journald with size cap                                          |
| `machine_fail2ban_enabled`    | `true`  | install fail2ban with SSH jail                                             |
| `machine_dns_enabled`         | `false` | install + configure dnsmasq (firewall untouched)                           |
| `machine_dns_public`          | `false` | expose dnsmasq publicly with per-source-IP hashlimit (requires `machine_dns_enabled`) |
| `machine_netplan_enabled`     | `true`  | drop netplan configs from `machine_netplan_files` and `netplan apply` (no-op when the list is empty) |
| `machine_docker_enabled`      | `false` | install Docker via `hacode.infra.docker`                                   |
| `machine_cockpit_enabled`     | `false` | install Cockpit with optional custom certs                                 |
| `machine_nvidia_enabled`      | `false` | install NVIDIA CUDA + container toolkit (RHEL only)                        |
| `machine_tmux_enabled`        | `false` | build tmux `tmux_version` from source, drop `~/.tmux.conf` per user        |
| `machine_claude_code_enabled` | `false` | install `@anthropic-ai/claude-code` globally via npm (installs nodejs+npm) |
| `machine_codex_enabled`       | `false` | install `@openai/codex` globally via npm (installs nodejs+npm)             |
| `machine_scripts_enabled`     | `true`  | copy entries in `machine_scripts` into `/usr/local/bin` (no-op when empty); supports both plain files and Jinja templates per-entry |
| `machine_cron_enabled`        | `true`  | manage crontab entries listed in `machine_cron_jobs` (no-op when empty)    |
| `machine_systemd_dropins_enabled` | `true` | drop `/etc/systemd/system/<unit>.d/<name>.conf` overrides listed in `machine_systemd_dropins` (no-op when empty) |
| `machine_reboot_enabled`      | `true`  | reboot at the end if required                                              |
| `machine_bootstrap_reboot_enabled` | `true` | on first setup (`ansible_user` not reachable yet), reboot right after the package upgrade if required, ignoring `machine_reboot_enabled` (needs `machine_packages_enabled`) |

## Key variables

```yaml
# Users
setup_user_name: "root"        # bootstrap user used for the first connection
root_password: ""              # optional root password rotation
machine_admin_group: "wheel"   # members get sudo via 90-<group>
machine_admin_nopasswd: true   # false -> password-prompted sudo for the admin group
machine_sudoers: []            # extra sudoers drop-ins (community.general.sudoers schema)
machine_users: []              # base user roster (see below)
machine_extra_users: []        # per-host append; final list = users + extras
machine_ssh_dropins: []        # /etc/ssh/sshd_config.d/<name>.conf fragments (see below)

# Password update policy. "on_create" (default for machine_users) seeds the
# inventory password once at user creation and leaves it alone on subsequent
# deploys, so an operator who changes their password on the host isn't reset.
# Set to "always" to enforce the inventory password every run.
machine_password_update: "on_create"
root_password_update: "always"  # root pre-exists, so on_create would never apply

# System
hostname: "{{ inventory_hostname }}"
machine_preserve_hostname: false  # true -> cloud-init keeps `hostname` on boot
hostname_aliases: []           # extra /etc/hosts aliases; auto-derived from `server_names`
# when that var is defined (shared with hacode.infra.certificate)
locale_lang: "en_US.UTF-8"
locale_ctype: "en_US.UTF-8"
machine_localbin_in_path: true # /etc/profile.d/localbin.sh

# Swap
swap_file_path: "/swapfile"
swap_file_size: "2G"

# Disks (only mounted when `machine_disks_enabled: true`; the role never
# formats the device). Each entry maps to `ansible.posix.mount` params.
machine_disks: []
# e.g.:
# machine_disks:
#   - {src: "UUID=<uuid>", path: "/var/lib/longhorn", fstype: "xfs", opts: "defaults,pquota"}
#   - {src: "/dev/nvme1n1p1", path: "/data",          fstype: "ext4"}

# Packages
machine_extra_packages: []

# Firewall (firewalld)
firewall_services: ["ssh", "dhcpv6-client"]
firewall_ports: []                 # ["80/tcp", "443/tcp"]
firewall_routes: []                # [{from_port, to_port, proto?: "tcp"|"udp", to_ip?, state?}]
firewall_masquerade: false
firewall_default_zone: "public"    # applied via --set-default-zone; `firewall_zone_interfaces` are bound to it
firewall_zone_interfaces: []       # interface NAMES to bind; empty = only the primary default-route interface
firewall_dns_rate_limit: "600/minute"  # per-source-IP cap (hashlimit) when machine_dns_public
firewall_dns_rate_burst: 60            # short-burst tolerance per source IP

# DNS (dnsmasq via NetworkManager)
machine_dns_public: false          # open `dns` in zone + hashlimit; off-by-default
dns_server_interfaces: []          # listen by interface NAME; falls back to listen-address by IP when empty
dns_server_custom_addresses: []    # [{domain: "host.example.com", ip: "10.0.0.1"}]
dns_server_custom_servers: []      # ["1.1.1.1"]  OR  [{domain: "x.tld", dns_ip: "10.0.0.1"}]
dns_server_fallback_upstreams: ["9.9.9.9", "8.8.8.8", "1.1.1.1"]  # written into the ethernet profiles when no device carries a resolver

# Netplan (dropped into /etc/netplan/, 0600, then `netplan apply`)
# Each entry: {name (required), content: "<yaml>" | template: "<path.j2>"}.
# Rewritten + applied only when the rendered config changes (tracked as a
# shadow copy under machine_netplan_state_dir), so runs stay idempotent even
# where `netplan apply` consumes the source file.
machine_netplan_files: []
machine_netplan_state_dir: "/var/lib/hacode/netplan"
#   - name: "95-modem.yaml"
#     content: |
#       network: {version: 2, ethernets: {modem: {...}}}

# Raspberry kernel cmdline (single line; params matched by key, appended if
# absent, never removed; a change flags a reboot). Pi-only.
machine_raspberry_cmdline_params: []   # ["nvme_core.default_ps_max_latency_us=0"]
machine_raspberry_cmdline_file: "/boot/firmware/cmdline.txt"

# SELinux
selinux_mode: "permissive"         # enforcing | permissive | disabled

# Cockpit
cockpit_cert_path: ""              # paths on controller; empty -> use Cockpit's self-signed
cockpit_ca_cert_path: ""
cockpit_key_path: ""

# Tmux (source build)
tmux_version: "3.5a"
# Template rendered into each user's ~/.tmux.conf. Default resolves to the
# bundled `roles/machine/templates/tmux.conf.j2` via Ansible's template
# search path; override (e.g. "{{ playbook_dir }}/templates/tmux.conf.j2")
# for a fully custom config without forking the collection.
machine_tmux_conf_template: "tmux.conf.j2"
# Whether the bundled template emits its default options. Flip to `false`
# to keep the delivery wiring but drop the role's opinions — the rendered
# ~/.tmux.conf then contains only `machine_tmux_extra_conf` (if set).
machine_tmux_use_defaults: true
# Raw extras appended to the bundled template — use when you only want to
# add lines instead of replacing the whole file.
machine_tmux_extra_conf: ""
# Users that get ~/.tmux.conf; default: every machine_users / machine_extra_users name.
machine_tmux_users: "{{ (machine_users + machine_extra_users) | map(attribute='name') | list }}"

# Scripts dropped onto the host. Each entry:
# {name (required), src?, dest?, mode?, owner?, group?, completion?, template?}.
# Default src is "{{ machine_scripts_src_dir }}/{{ name }}" (or
# "<name>.j2" when `template: true`); default dest is "/usr/local/bin"
# (PATH-wide for login shells via `machine_localbin_in_path`). Set
# `dest: "/usr/local/sbin"` for root-only helpers. `template: true`
# renders the source through Jinja before dropping it on the host —
# useful for scripts that need to embed inventory values (a hostname,
# a port, etc.). When `completion` is set the role evals its output
# (e.g. "kubectl completion bash", "ovpn init") on login: for bash via
# /etc/profile.d/<name>-completion.sh, and for zsh (when
# `machine_zsh_enabled`) via each user's
# ~/.oh-my-zsh/custom/<name>-completion.zsh so it loads after compinit.
machine_scripts_src_dir: "{{ playbook_dir }}/sources/scripts"
machine_scripts: []                # e.g. [{name: "ovpn", completion: "ovpn init"}]

# Crontab entries managed via `ansible.builtin.cron`. Each entry maps 1:1
# to the module params. Minimal schema:
#   - name: "rotate-stuff"         # required (cron-comment uniqueness key)
#     user: "root"                 # optional, default root
#     job: "/usr/local/bin/rotate" # required for state=present
#     minute: "*/5"                # any of minute/hour/day/month/weekday,
#                                  # default "*"
#     state: "present"             # "present" (default) | "absent"
#     disabled: false              # keep entry but prefix with `# `
#     env: false                   # write VAR=value into cron env block
machine_cron_jobs: []

# Systemd drop-in overrides. Each entry:
#   - unit: "bluetooth.service"    # required
#     name: "override"             # optional, default "override"
#     content: |                   # required (raw `.conf` body)
#       [Service]
#       Environment=…
#     state: "present"             # "present" (default) | "absent"
# Drops to /etc/systemd/system/<unit>.d/<name>.conf, reloads systemd,
# and restarts only the units whose drop-ins actually changed.
machine_systemd_dropins: []

# NVIDIA / CUDA
cuda_version: "12.5"
nvidia_container_toolkit_version: "1.17.8"

# Raspberry Pi config.txt block (rendered between BEGIN/END ANSIBLE-MANAGED
# markers at the bottom of /boot/firmware/config.txt; auto-skipped on
# non-Pi hosts).
machine_raspberry_config_template: "raspberry/config.txt.j2"
machine_raspberry_use_defaults: true   # false -> drop bundled opinions
machine_raspberry_extra_config: ""     # raw lines appended to the block

# Raspberry Pi OS Desktop LightDM autologin (no-op on Pi OS Lite / non-Pi).
# Set to a username to boot straight to a desktop session without a prompt.
raspberry_autologin_user: ""
```

## `machine_users` schema

`machine_users` and `machine_extra_users` are concatenated to produce the final user roster. Use `machine_users` at
the group level for the base list and `machine_extra_users` per-host to append (Ansible's default `replace` hash
behavior would otherwise force you to redeclare the whole list when extending). Each entry:

| Field                  | Required | Description                                                                                                      |
|------------------------|----------|------------------------------------------------------------------------------------------------------------------|
| `name`                 | yes      | login name                                                                                                       |
| `ssh_authorized_keys`  | no       | single key string, or several keys joined with `\n`. Acts as a complete dump of `~/.ssh/authorized_keys` — any key not in the list is removed. Omit (or empty) to leave the file untouched. |
| `password`             | no       | plaintext; hashed with sha512 + a per-host seed before being applied                                             |
| `password_update`      | no       | `"on_create"` (default, via `machine_password_update`) or `"always"`. Overrides the global setting per-user.     |
| `groups`               | no       | extra groups (membership is appended). Include `machine_admin_group` (default `wheel`) to grant sudo (password-less when `machine_admin_nopasswd: true`, default). |
| `shell`                | no       | login shell, e.g. `/usr/sbin/nologin` for a forwarding-only account. Omitted: an existing user keeps its shell, a new one gets the distro default. |

The `90-{{ machine_admin_group }}` sudoers entry is created by the role; you don't need a separate `sudoers:` step.
Distro-provided `90-cloud-init-users` and (when `machine_admin_group != "wheel"`) `90-wheel` are removed.

## sshd settings the role owns

`PermitRootLogin no`, `PasswordAuthentication no`, `ClientAliveInterval`, `ClientAliveCountMax`, `MaxSessions`
(`machine_ssh_max_sessions`) and `MaxStartups` (`machine_ssh_max_startups`) go to `sshd_config.d/00-hacode.conf`, and
the same keywords are commented out of `sshd_config` up to its first `Match` line. sshd keeps the first value it
reads, and the `Include` comes first, so the fragment sorting ahead of the rest is what decides: a hosting image's
`40-hosting.conf` or cloud-init's `50-cloud-init.conf` turning root or password logins back on no longer wins. `Match`
blocks in `sshd_config` are left as they are, so a per-user exception there still applies, as does a
`machine_ssh_dropins` fragment whose name sorts before `00-hacode`.

Sorting first is only a name, and an image could ship a fragment named ahead of it, so the role also checks what sshd
applies outside `Match` blocks (`sshd -T`) and stops the run when root or password logins are not off. A
`machine_ssh_dropins` entry named to sort before `00-hacode` is the one deliberate way to override the role's settings,
and skips that check.

## `machine_ssh_dropins` schema

Each entry becomes `/etc/ssh/sshd_config.d/<name>.conf` (root:root, `0644`), loaded through the
`Include /etc/ssh/sshd_config.d/*.conf` line (the role adds it at the top of `sshd_config` where the distro ships
none). `content` is written verbatim, so a hand-made fragment can be adopted without a diff. A fragment is checked with
`sshd -t` on its own before it is written and the whole config once more before sshd restarts. `00-hacode` is taken
by the role's own settings.

| Field     | Required                | Description                                 |
|-----------|-------------------------|---------------------------------------------|
| `name`    | yes                     | file basename without `.conf`               |
| `content` | yes, unless `absent`    | file body                                   |
| `state`   | no                      | `present` (default) or `absent`             |

A forwarding-only account: nologin shell, a key that may only open remote forwards on one address, and a `Match`
block that also turns off `-L` and the tty (`permitopen` in `authorized_keys` has no "none" form, so that part lives in
sshd config):

```yaml
machine_extra_users:
  - name: "laptop-tunnel"
    shell: "/usr/sbin/nologin"
    ssh_authorized_keys: >-
      restrict,port-forwarding,permitlisten="10.0.0.10:7722"
      ssh-ed25519 AAAA... root@laptop
machine_ssh_dropins:
  - name: "10-laptop-tunnel"
    content: |
      Match User laptop-tunnel
          AllowTcpForwarding remote
          PermitOpen none
          PermitTTY no
          X11Forwarding no
          AllowAgentForwarding no
machine_zsh_users: ["root"]    # keep oh-my-zsh / chsh off the nologin account
machine_tmux_users: []         # and ~/.tmux.conf
```

## Example

```yaml
- hosts: "vps"
  become: true
  # The role gathers the facts it needs itself, after it has found a user it
  # can log in as - see "Bootstrapping a fresh host" below.
  gather_facts: false
  roles:
    - role: "hacode.infra.machine"
      vars:
        machine_users:
          - name: "admin"
            ssh_authorized_keys: "ssh-ed25519 AAAA... you@laptop"
            groups: ["wheel"]
          - name: "deploy"
            ssh_authorized_keys: "ssh-ed25519 BBBB... ci@runner"
            groups: ["docker"]
        firewall_ports: ["80/tcp", "443/tcp"]
        machine_extra_packages: ["jq", "fd-find"]
        machine_zsh_enabled: true
        machine_zsh_files:
          - {from: "zshrc", to: ".zshrc"}
        machine_docker_enabled: true
        machine_tmux_enabled: true
```

## Bootstrapping a fresh host

On a fresh image the accounts in `machine_users` don't exist yet, so `ansible_user` can't log in. The role's first task
probes it and, when the host is unreachable that way, switches the rest of the run to `setup_user_name` (the image's
own account, `root` by default); once the real users exist, `users` switches back and removes a non-root setup user.

That only works if the role makes the first contact. Leave `gather_facts` off for the play: the implicit fact gathering
runs before any task, as `ansible_user`, and on a fresh host it drops the host as unreachable before the fallback can
run. The role gathers what it needs once it can connect.

## Tags

Each sub-task is tagged; you can re-run a single component:

```sh
ansible-playbook site.yml --tags "firewall"
ansible-playbook site.yml --tags "users,ssh"
```

Available tags: `always`, `root_user`, `users`, `setup_user_cleanup`, `ssh`, `locale`, `hostname`, `motd`,
`path`, `swap`, `disks`, `package`, `zsh`, `firewall`, `selinux`, `raspberry`, `journald`, `fail2ban`, `dns`,
`docker`, `cockpit`, `nvidia`, `tmux`, `tmux_conf`, `claude_code`, `codex`, `scripts`, `cron`,
`systemd_dropins`, `reboot`.

`tmux_conf` is a subtag that runs only the `~/.tmux.conf` rewrite — handy for pushing config tweaks
without re-checking / rebuilding tmux itself.

## Convenience entrypoint

`tasks_from: host` runs `users` → `ssh` → `system` in one call - handy when an inventory wants the combined identity
bootstrap without the rest of the role. Like the default entrypoint, it first probes `ansible_user` and falls back to
`setup_user_name` on a fresh host, then drops the managed repos before any package operation.

## Notes

- ZSH files (`hacode.zsh-theme`, `hacode.zsh`, `zshrc`, `aliases`, `exports`) are shipped in `files/zsh/` as a sample.
  Override or extend via `machine_zsh_files`. By default `machine_zsh_users` is `[root] + machine_users[*].name`
  `+ machine_extra_users[*].name`; the zsh step also `chsh`es every listed user, so leave nologin accounts out.
- Firewall interface bindings reconcile runtime and persistent zones independently. For interfaces managed
  by NetworkManager, the persistent zone belongs to the connection profile; other bindings use firewalld's
  permanent configuration. Secondary default-route interfaces keep their own zones unless explicitly
  included in `firewall_zone_interfaces`.
- The NVIDIA task currently supports RHEL 9/10 only. Debian/Ubuntu paths need a separate implementation.
- DKMS driver streams (including the default `latest-dkms`) build modules for the running kernel after
  installation, then load `nvidia`, `nvidia_uvm` and `nvidia_modeset` for GPU containers. Non-DKMS streams
  skip the build. If an older driver is already loaded, the role requests a reboot and defers module loading.
- The role detects Raspberry Pi OS automatically by the presence of `/etc/apt/sources.list.d/raspi.list`
  (pre-Bookworm one-line format) or `/etc/apt/sources.list.d/raspi.sources` (Bookworm+ DEB822 format).
- `tmux` is built from source pinned to `tmux_version`; the distro's package is skipped because it lags by years.
- `claude_code` / `codex` install nodejs + npm on first run (idempotent thereafter). On EL8/EL9 that starts by
  enabling the `nodejs:20` module stream, whose default is too old for the CLIs; EL10 dropped dnf modularity and
  ships a current `nodejs` package, so the stream step is skipped there.
