# ProxySQL — Development Environment
This is a development environment for [ProxySQL (info + deploy)](https://app.zerops.io/recipes/proxysql?environment=development) recipe on [Zerops](https://zerops.io).

<!-- #ZEROPS_EXTRACT_START:intro# -->
**Development** environment runs one low-resource ProxySQL container in front of single-container managed
MariaDB and PostgreSQL services. Suitable for development, staging, and for testing an application's
compatibility with ProxySQL before production.
<!-- #ZEROPS_EXTRACT_END:intro# -->

# Takeover and Maintenance Guide

<!-- #ZEROPS_EXTRACT_START:maintenance-guide# -->

## Services

- `proxysql` — ProxySQL 3.0 on Ubuntu, one container. Listens on `3306` (MariaDB), `5432` and `5433`
  (PostgreSQL primary; both go to the primary, as a single-node service has no read replicas) and
  `6032`/`6132` (admin).
- `mariadb` — managed MariaDB 10.6, single container.
- `postgresql` — managed PostgreSQL 18, single container, `oltp-staging` profile.

ProxySQL discovers the database services on every start: the project variable `envIsolation`
(`service@proxysql`) lets the `proxysql` service, and no other, see all services' variables. Add another
MariaDB or PostgreSQL service, or rotate a database password, and restart `proxysql` to pick it up; the
runtime log lists the services found. If you set `envIsolation` on a database service itself, include
`service@proxysql` in it.

Applications connect to `proxysql` with the databases' own users, e.g.
`postgresql://${postgresql_user}:${postgresql_password}@proxysql:5432/${postgresql_dbName}` in their
`zerops.yaml` (see the recipe's knowledge base). A restart or deploy of `proxysql` closes open client
connections; clients reconnect.

## Connection limits

ProxySQL caps the server connections it opens per backend: `MYSQL_BACKEND_MAX_CONNECTIONS` (default 50) and
`PGSQL_BACKEND_MAX_CONNECTIONS` (default 10). Clients beyond that wait for a free connection (up to 10 s)
instead of failing on the database's `max_connections`. MariaDB allows 100 connections. PostgreSQL's
`max_connections` follows its RAM (50 per GiB, between 20 and 500; 50 in our test deployment of this
environment), of which up to 7 are reserved for superusers and Zerops itself, see
[connection limits](https://docs.zerops.io/postgresql/how-to/connect#connection-limits). Check the current
value with `SHOW max_connections` and keep the ProxySQL limits below it, leaving room for other clients. To
change a limit, add it as a secret variable of the `proxysql` service and restart the service.

## Configuration and customization

The configuration is generated on every start from the environment (see
[proxysql-app](https://github.com/zerops-recipe-apps/proxysql-app)), so changes made on the admin interface
are lost on restart. Durable query rules, additional users and variables go into the `PROXYSQL_ADMIN_SQL`
secret variable of the `proxysql` service, admin SQL statements executed after each start:

```sql
INSERT INTO pgsql_users (username, password, default_hostgroup) VALUES ('reporting', '<password>', 20);
LOAD PGSQL USERS TO RUNTIME;
```

Hostgroups with the two services of this environment: `10` MariaDB, `20` PostgreSQL primary, `21`
PostgreSQL read replicas (here the primary as well). More services get further numbers in hostname order,
see the runtime log.

## Monitoring

In the `proxysql` service's terminal:

```shell
MYSQL_PWD="$ADMIN_PASSWORD" mariadb -h 127.0.0.1 -P 6032 -u admin -e '
  SELECT hostgroup, srv_host, srv_port, status, ConnUsed, ConnFree, Queries FROM stats_mysql_connection_pool;
  SELECT hostgroup, srv_host, srv_port, status, ConnUsed, ConnFree, Queries FROM stats_pgsql_connection_pool;'
```

`stats_mysql_query_digest` and `stats_pgsql_query_digest` list the queries that passed through, with
counts and timings.

## Upgrading ProxySQL

The version is pinned by `proxysql=3.0.13` in `run.prepareCommands` of
[proxysql-app's zerops.yaml](https://github.com/zerops-recipe-apps/proxysql-app/blob/main/zerops.yaml).
Fork the repository, change the version (see [ProxySQL releases](https://github.com/sysown/proxysql/releases);
the apt repository serves the 3.0.x series), and deploy it to the `proxysql` service with `zcli push` or by
connecting the service to your fork. No data migration is involved, the configuration is rebuilt on start.

## Moving to production

The Production environment uses highly-available databases and several ProxySQL containers. Move the data
with `mariadb-dump`/`pg_dump` (see the Zerops guides for
[MariaDB](https://docs.zerops.io/mariadb/how-to/export-import-data) and
[PostgreSQL](https://docs.zerops.io/postgresql/how-to/manage)) and copy `PROXYSQL_ADMIN_SQL`, if you set it.

<!-- #ZEROPS_EXTRACT_END:maintenance-guide# -->
