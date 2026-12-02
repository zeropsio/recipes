# ProxySQL — Production Environment
This is a production environment for [ProxySQL (info + deploy)](https://app.zerops.io/recipes/proxysql?environment=production) recipe on [Zerops](https://zerops.io).

<!-- #ZEROPS_EXTRACT_START:intro# -->
**Production** environment runs ProxySQL on two to four stateless containers with dedicated CPU in front of
highly-available managed MariaDB and PostgreSQL clusters, with PostgreSQL reads routable to the replicas
through a separate port. Deploys start the new ProxySQL containers before they stop the old ones.
<!-- #ZEROPS_EXTRACT_END:intro# -->

# Takeover and Maintenance Guide

<!-- #ZEROPS_EXTRACT_START:maintenance-guide# -->

## Services

- `proxysql` — ProxySQL 3.0 on Ubuntu, 2–4 containers with dedicated CPU, scaled horizontally by Zerops. The
  hostname `proxysql` resolves to all running containers. Listens on `3306` (MariaDB), `5432` (PostgreSQL
  primary), `5433` (PostgreSQL read replicas) and `6032`/`6132` (admin).
- `mariadb` — managed MariaDB 10.6 cluster (Galera, three nodes) behind Zerops' database proxies.
- `postgresql` — managed PostgreSQL 18 cluster, primary and two synchronous standbys, `oltp-production`
  profile.

ProxySQL discovers the database services on every start: the project variable `envIsolation`
(`service@proxysql`) lets the `proxysql` service, and no other, see all services' variables. Add another
MariaDB or PostgreSQL service, or rotate a database password, and restart `proxysql` to pick it up; the
runtime log lists the services found. If you set `envIsolation` on a database service itself, include
`service@proxysql` in it.

Applications connect to `proxysql` with the databases' own users, e.g.
`postgresql://${postgresql_user}:${postgresql_password}@proxysql:5432/${postgresql_dbName}` in their
`zerops.yaml`, and `...@proxysql:5433/...` for reads that may go to the replicas.

## Failover and redeploys

- **Database failover** is handled by Zerops inside each cluster; the service endpoints keep pointing at
  working nodes. Statements running on a failed node return errors, and ProxySQL opens new backend
  connections through the endpoint. Applications should retry failed transactions, as they would without a
  proxy.
- **ProxySQL deploys** start new containers, switch traffic to them once their configuration is applied, and
  then stop the old ones. Client connections open on an old container are closed at that moment: in our
  test with continuous traffic, each long-lived client connection failed exactly once and reconnected
  immediately. Use connection pools that reconnect (most do by default).
- **PostgreSQL read replicas.** Port `5433` balances across the replicas. They apply the primary's changes
  shortly after commit, so a read right after a write may not see it yet; send such reads to `5432`.
- **MariaDB reads.** The Galera cluster's proxies send reads to other nodes than writes. Without ProxySQL,
  a SELECT right after an INSERT in the same session can miss the row (in our tests 4–5 % of the time).
  ProxySQL opens its MariaDB connections with `wsrep_sync_wait=1`, which makes reads wait until their node
  has applied all earlier commits, at a small latency cost. Set the secret variable `MYSQL_INIT_CONNECT` to
  an empty value to turn it off.

## Connection limits

Every ProxySQL container keeps its own pool and opens at most `MYSQL_BACKEND_MAX_CONNECTIONS` server
connections to MariaDB and `PGSQL_BACKEND_MAX_CONNECTIONS` to each PostgreSQL endpoint (secret variables of
the `proxysql` service: 20 and 40 here). The databases therefore see up to 4 containers × the limit:

| Database   | `max_connections`                                             | ProxySQL at most |
|------------|---------------------------------------------------------------|------------------|
| MariaDB    | 100                                                           | 4 × 20 = 80      |
| PostgreSQL | 50 per GiB of RAM, between 20 and 500 (200 at the profile's starting size), up to 7 reserved | 4 × 40 = 160 per node |

Keep the totals below the databases' limits minus what other clients need, see
[PostgreSQL connection limits](https://docs.zerops.io/postgresql/how-to/connect#connection-limits). If you
raise `maxContainers` of `proxysql`, lower the per-container limits; if you raise PostgreSQL's minimum RAM,
you can raise `PGSQL_BACKEND_MAX_CONNECTIONS`. Restart `proxysql` after changing them. Clients beyond the
limit wait for a free server connection (up to 10 s) instead of being rejected by the database.

## Configuration and customization

The configuration is generated on every start from the environment (see
[proxysql-app](https://github.com/zerops-recipe-apps/proxysql-app)), identically on every container, so
changes made on one container's admin interface stay on that container until it restarts. Durable query
rules, additional users and variables go into the `PROXYSQL_ADMIN_SQL` secret variable of the `proxysql`
service, admin SQL statements executed after each start:

```sql
-- A reporting user (created in PostgreSQL first) whose queries go to the read replicas
INSERT INTO pgsql_users (username, password, default_hostgroup) VALUES ('reporting', '<password>', 21);
LOAD PGSQL USERS TO RUNTIME;
```

Hostgroups with the two services of this environment: `10` MariaDB, `20` PostgreSQL primary, `21`
PostgreSQL read replicas; more services get further numbers in hostname order, see the runtime log. A
failing statement stops the start, so a broken `PROXYSQL_ADMIN_SQL` fails the deploy with the error in the
runtime log instead of serving traffic with a partial configuration.

## Monitoring

Each container has its own statistics. In a `proxysql` container's terminal:

```shell
MYSQL_PWD="$ADMIN_PASSWORD" mariadb -h 127.0.0.1 -P 6032 -u admin -e '
  SELECT hostgroup, srv_host, srv_port, status, ConnUsed, ConnFree, Queries FROM stats_mysql_connection_pool;
  SELECT hostgroup, srv_host, srv_port, status, ConnUsed, ConnFree, Queries FROM stats_pgsql_connection_pool;'
```

`stats_mysql_query_digest` and `stats_pgsql_query_digest` list the queries that passed through, with
counts and timings. Monitoring tools can use the read-only user `rstats` (same password) on port `6032` of
each container.

## Upgrading ProxySQL

The version is pinned by `proxysql=3.0.13` in `run.prepareCommands` of
[proxysql-app's zerops.yaml](https://github.com/zerops-recipe-apps/proxysql-app/blob/main/zerops.yaml).
Fork the repository, change the version (see [ProxySQL releases](https://github.com/sysown/proxysql/releases);
the apt repository serves the 3.0.x series), and deploy it to the `proxysql` service with `zcli push` or by
connecting the service to your fork. No data migration is involved, the configuration is rebuilt on start.

<!-- #ZEROPS_EXTRACT_END:maintenance-guide# -->
