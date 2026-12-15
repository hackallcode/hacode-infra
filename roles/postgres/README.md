# hacode.infra.postgres

Run Postgres in Docker compose: a single server, or with `postgres_members` a member of a
[Patroni](https://patroni.readthedocs.io) cluster that elects its primary in etcd. Docker has to be installed first
(`hacode.infra.docker`); a cluster needs etcd (`hacode.infra.etcd`).

All members of a cluster run the same image and the built-in `C.UTF-8` locale, so a replica on a host with another
C library keeps valid text indexes.

## Tasks

- `main` (default): start the server or join the cluster, then create users, databases and extensions on the primary.
  A changed config is reloaded; settings that need a restart restart the server. Run members one at a time
  (`serial: 1`): the first one becomes the primary of a new cluster, the next ones copy it.
- `backup`: dump each database on the primary as `<YYYYMMDDTHHMMSSZ>_<postgres_name>_<db>.dump` (`pg_dump -Fc`) and pull
  it to `postgres_backup_local_dir`.
- `schema`: run the SQL file of each database that names one and has no tables yet, as the database's owner.
- `restore`: load the latest dump of each database; refuses a database that already has tables.
- `switchover`: make `postgres_switchover_to` the primary, a `postgres_patroni_nofailover` member too. Without a
  living primary it promotes the target. Run it on the target at least.

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `postgres_name` | from `inventory_hostname` | compose project, container and directory under `/opt` |
| `postgres_image` | `postgres:18` | Debian-based image with a major version in its tag |
| `postgres_port` | `5432` | port on the host |
| `postgres_local_addresses` | `127.0.0.1`, `172.17.0.1` | addresses to listen on besides `postgres_address`; a cluster member always adds `127.0.0.1` |
| `postgres_superuser_password` | `""` (required) | password of `postgres` |
| `postgres_client_cidrs` | localhost and docker networks | networks whose clients log in with a password; `127.0.0.1/32` is always added |
| `postgres_parameters` | `{}` | server settings |
| `postgres_limits` | `{}` | compose limits: `mem_limit`, `cpus`, `cpu_shares`, ... |
| `postgres_users` | `[]` | `[{name, password}]`; letters and digits are safe in passwords, quotes and backslashes are not |
| `postgres_databases` | `[]` | `[{name, owner, extensions: [], schema}]`; `schema` is a SQL file on the controller |
| `postgres_members` | `[]` | `[{name, address}]`, the same on every member; `[]` for a single server |
| `postgres_member` / `postgres_address` | `inventory_hostname` / `""` | this member and the address others reach it at |
| `postgres_cluster_name` | `postgres_name` | Patroni scope |
| `postgres_patroni_version` / `postgres_patroni_port` | `4.1.6` / `8008` | Patroni and its REST API, `/metrics` included |
| `postgres_patroni_password` / `postgres_replication_password` | `""` (required in a cluster) | REST calls that change the cluster; replication |
| `postgres_etcd_hosts` | `[]` | `["host:port"]` |
| `postgres_etcd_tls` | the `etcd` role's member certificate | client certificate for etcd on this host: `{ca, cert, key}` |
| `postgres_patroni_nofailover` | `false` | this member becomes the primary by `switchover` only; set on every member but one it turns automatic failover off |
| `postgres_patroni_dcs` | `{}` | deep-merged over the cluster-wide Patroni settings |
| `postgres_switchover_to` | `""` | `switchover`: the new primary |
| `postgres_database` | `""` | limit `backup` / `restore` to one database |
| `postgres_backup_local_dir` / `postgres_backup_remote_dir` | `<hacode_backups_dir>/postgres` / `<hacode_backups_remote_dir>/postgres` | dumps on the controller and their scratch dir on the server |

## Changing the superuser or replication password

The role sets these two passwords in the database on the first start only; later it changes just the Patroni config.
Change the password on the primary first, then the variable, and run the role on every member:

```shell
docker exec -it -u postgres <postgres_name> psql -p <postgres_port> -c '\password replicator'
```

Until the role has run, a replica that loses its connection cannot come back, so do both in one go. The superuser is
`postgres`; on a single server the port inside the container is `5432`.

## Example

```yaml
- hosts: "postgres"
  become: true
  serial: 1
  roles:
    - role: "hacode.infra.postgres"
      vars:
        postgres_address: "{{ tailscale_ips[0] }}"
        postgres_members:
          - {name: "db-1", address: "100.64.0.11"}
          - {name: "db-2", address: "100.64.0.12"}
        postgres_etcd_hosts: ["100.64.0.11:2379", "100.64.0.12:2379", "100.64.0.13:2379"]
        postgres_superuser_password: "{{ vault_postgres_superuser_password }}"
        postgres_replication_password: "{{ vault_postgres_replication_password }}"
        postgres_patroni_password: "{{ vault_postgres_patroni_password }}"
        postgres_users: [{name: "app", password: "{{ vault_app_db_password }}"}]
        postgres_databases: [{name: "app", owner: "app", extensions: ["citext"]}]
```

Clients list every member and take the primary: `host=db-1,db-2 target_session_attrs=read-write`.
