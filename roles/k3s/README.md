# hacode.infra.k3s

Install k3s server and agent nodes; fetch and rewrite kubeconfig to the controller.

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `k3s_channel` | `stable` | release channel when `k3s_version` is empty |
| `k3s_version` | `""` | pin a specific version like `v1.32.0+k3s1`. Changes are picked up on re-run: the role compares the pinned version against `k3s --version` and re-invokes the installer (which does an in-place upgrade + service restart) when they differ |
| `k3s_token` | `""` | shared cluster token; must be set per inventory |
| `k3s_server_args` | `[]` | extra flags for `k3s server`. Changes here are picked up on re-run: the role compares the desired `ExecStart=` against `/etc/systemd/system/k3s.service` and reinstalls + restarts k3s when they drift |
| `k3s_agent_args` | `[]` | extra flags for `k3s agent`. Same drift detection as `k3s_server_args` — re-run reinstalls + restarts `k3s-agent` when the unit's `ExecStart=` doesn't match |
| `k3s_tls_san_extra` | `[]` | extra SANs on top of `ansible_host` |
| `k3s_resolv_conf` | `[]` | upstream nameservers for kubelet `--resolv-conf` (what CoreDNS forwards to). Set on nodes with a local stub resolver (systemd-resolved / NM dnsmasq → `127.0.0.1`), where k3s otherwise falls back to hardcoded `8.8.8.8` + an IPv6 resolver that dead-ends on IPv4-only hosts. Writes `k3s_resolv_conf_path` and adds `resolv-conf:` to `config.yaml`; a change restarts k3s. Empty → k3s default |
| `k3s_resolv_conf_path` | `/etc/rancher/k3s/resolv.conf` | where the curated resolv.conf is written when `k3s_resolv_conf` is set |
| `k3s_node_ip` | `{{ ansible_host }}` | kubelet `--node-ip` (+ apiserver `--advertise-address` on servers). Preflight probes local NICs and silently falls back to k3s auto-detect if the address isn't bound locally (cloud-droplet case: `ansible_host` is a floating / NAT'd public IP). Set to `""` to skip the probe |
| `k3s_node_name` | `{{ hostname \| default(inventory_hostname) }}` | name the node is registered under, used by the `cordon` / `uncordon` / `drain` / `reboot` / `delete` entrypoints; k3s registers by OS hostname unless `k3s_pin_node_name` is set |
| `k3s_pin_node_name` | `false` | register the node as `k3s_node_name` via `node-name:` in `/etc/rancher/k3s/config.yaml.d/90-node-name.yaml`, so it keeps that name when the OS hostname changes; labels and taints go to that name too. Read on the next k3s start, no restart from the role. `false` removes the file. See [Changing a node's OS hostname](#changing-a-nodes-os-hostname) |
| `k3s_drain_args` | `[--ignore-daemonsets, --delete-emptydir-data]` | flags for `kubectl drain`; without them drain refuses to evict DaemonSet pods and to discard `emptyDir` data |
| `k3s_drain_timeout` | `600s` | how long `kubectl drain` waits for the eviction |
| `k3s_reboot_timeout` | `600` | how long `ansible.builtin.reboot` waits for the node to come back after `systemctl reboot` in the `reboot` entrypoint (seconds) |
| `k3s_reboot_ready_timeout` | `600s` | how long the `reboot` entrypoint then waits for the node object to report Ready — kubelet re-registers, CNI comes up, first pod attempt succeeds (`kubectl wait --timeout=` duration string) |
| `k3s_control_plane_taint` | `""` | taint effect on servers as `node-role.kubernetes.io/control-plane=true:<effect>` (`NoSchedule` / `PreferNoSchedule` / `NoExecute`); empty = no taint. Applied via `kubectl taint` |
| `k3s_node_labels` | `{}` | dict of labels applied via `kubectl label` post-install (server applies its own; agent labels are applied from primary via `delegate_to`) |
| `k3s_node_taints` | `[]` | list of raw taint specs (`key=value:effect`) applied via `kubectl taint` post-install |
| `k3s_kubeconfig_local_dir` | `{{ hacode_kube_configs_dir }}` (defaults to `{{ hacode_output_dir }}/kube-configs`) | where to save kubeconfig on controller; shared with `hacode.infra.k8s_addons` so the addons role auto-discovers it |
| `k3s_kubeconfig_local_file` | `{{ hostname }}.yml` | kubeconfig filename |
| `k3s_cluster_name`, `k3s_user_name`, `k3s_context_name` | derived from `hostname` | names written into the saved kubeconfig |
| `k3s_namespace` | `""` | optional context namespace |
| `k3s_server_ports` | `[6443/tcp, 2379/tcp, 2380/tcp, 8472/udp, 10250/tcp]` | firewall ports |
| `k3s_agent_ports` | `[8472/udp, 10250/tcp]` | firewall ports |
| `k3s_cluster_cidr` | `10.42.0.0/16` | pod CIDR (k3s default); used for firewalld trust |
| `k3s_service_cidr` | `10.43.0.0/16` | service CIDR (k3s default); used for firewalld trust |
| `k3s_trusted_cidrs` | `[k3s_cluster_cidr, k3s_service_cidr]` | CIDRs added as `source` to firewalld `trusted` zone so pod traffic isn't dropped; empty to skip |
| `k3s_kernel_modules` | `[overlay, br_netfilter]` | modules loaded via `modprobe` and persisted in `k3s_modules_load_file` |
| `k3s_modules_load_file` | `/etc/modules-load.d/k3s.conf` | drop-in for systemd-modules-load |
| `k3s_sysctls` | `{net.ipv4.ip_forward:1, net.bridge.bridge-nf-call-iptables:1, net.bridge.bridge-nf-call-ip6tables:1}` | sysctls applied via `ansible.posix.sysctl`; empty to skip |
| `k3s_xfs_prjquota_enabled` | `true` | on XFS roots, add `rootflags=pquota` via `grubby` (RHEL) / `update-grub` (Debian) and reboot if needed, so kubelet's `LocalStorageCapacityIsolation` and Longhorn replicas have `prjquota` available. No-op on non-xfs roots and docker containers. The reboot is gated by `machine_reboot_enabled` (from `hacode.infra.machine`, default true) — set that to `false` to skip the reboot and force a manual one |

## Taking a node in and out

Beyond the install, the role has five entrypoints for moving workloads off a
node and back — a machine that is being replaced, rebooted for maintenance, or
retired:

```yaml
- hosts: "k3s_node_being_maintained"
  become: true
  gather_facts: false
  tasks:
    - ansible.builtin.import_role:
        name: "hacode.infra.k3s"
        tasks_from: "reboot"    # or cordon / uncordon / drain / delete
```

- `cordon` closes the node to the scheduler.
- `uncordon` opens it again.
- `drain` cordons and then evicts (respects PDBs; times out per
  `k3s_drain_timeout`).
- `reboot` drains, reboots the host, waits for the node object to report
  Ready, and uncordons — the canonical maintenance-reboot flow.
- `delete` removes the node object from the cluster; use it after a node has
  been reprovisioned or retired so the ghost entry doesn't linger.

The kubectl commands are delegated to the cluster's primary server, so all
five work against an agent as well as against a server. Play-level
`become: true` is required (kubeconfig is `0600` root:root on the primary),
same as for the install play.

### Notes on labels and taints

k3s already labels server nodes as `node-role.kubernetes.io/control-plane=true`
on its own (via the embedded cloud-controller-manager) — the role doesn't
duplicate that. Labels and taints go through `k3s kubectl` after node
registration rather than through `kubelet --node-labels` / `--node-taint`
because kubelet refuses to self-assign labels/taints in the `kubernetes.io` /
`k8s.io` namespaces (it would crash-loop the service). Apply non-restricted
labels via kubectl too, for consistency.

## Changing a node's OS hostname

k3s registers a node under its OS hostname, so after a rename the next k3s
start would register a second node and leave the old one `NotReady`. To keep
the node object:

1. Set `k3s_node_name` for the host to its name in `kubectl get nodes` and
   enable `k3s_pin_node_name`.
2. Run the k3s play for that host with `--tags node-name`; it writes the
   drop-in and leaves k3s running.
3. Change `hostname` and apply it with the `machine` role. Keep
   `k3s_node_name` as it is: its default follows `hostname`.

## Example

```yaml
- hosts: "k3s_servers"
  become: true
  roles:
    - role: "hacode.infra.k3s"
      vars:
        k3s_token: "{{ vault_k3s_token }}"
```

For HA, run on multiple servers with the same `k3s_token`; the role uses `--cluster-init` on the first node and
`--server https://<first>:6443` on the rest.
