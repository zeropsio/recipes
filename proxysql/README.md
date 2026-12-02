# ProxySQL Recipe

<!-- #ZEROPS_EXTRACT_START:intro# -->
One-click deployment of [ProxySQL](https://proxysql.com/), the high-performance MySQL and PostgreSQL proxy,
on [Zerops](https://zerops.io), in front of Zerops managed [MariaDB](https://mariadb.org/) and
[PostgreSQL](https://www.postgresql.org/): connection pooling and multiplexing, query routing, caching and
statistics on the databases' own ports and credentials.
<!-- #ZEROPS_EXTRACT_END:intro# -->

⬇️ **Full recipe page and deploy with one-click**

[![Deploy on Zerops](https://github.com/zeropsio/recipe-shared-assets/blob/main/deploy-button/light/deploy-button.svg)](https://app.zerops.io/recipes/proxysql?environment=production)

![cover](https://github.com/zeropsio/recipe-shared-assets/blob/main/covers/svg/cover-proxysql.svg)

Offered in two basic environments:

- **Development** [[info]](/0%20—%20Development) — [[deploy with one click]](https://app.zerops.io/recipes/proxysql?environment=development)
- **Production** [[info]](/1%20—%20Production) — [[deploy with one click]](https://app.zerops.io/recipes/proxysql?environment=production)

## Knowledge Base

<!-- #ZEROPS_EXTRACT_START:knowledge-base# -->

### How ProxySQL runs on Zerops

ProxySQL 3.0 (Stable series) from ProxySQL's official apt repository runs on an Ubuntu runtime service
([proxysql-app](https://github.com/zerops-recipe-apps/proxysql-app)) and puts itself in front of every
managed database of the project it can serve:

| Database   | Zerops service types        | Protocol   | ProxySQL ports                             |
|------------|-----------------------------|------------|--------------------------------------------|
| MariaDB    | `mariadb:single`, `mariadb:ha` | MySQL   | `3306`                                     |
| PostgreSQL | `postgresql:single`, `postgresql:ha` | PostgreSQL | `5432` (primary), `5433` (read replicas) |

These are the Zerops managed databases ProxySQL supports as backends. The other managed services
(ClickHouse, Valkey, Elasticsearch, Typesense, Meilisearch, Qdrant, Kafka, NATS) are not supported
ProxySQL backends and are ignored.

- **Automatic discovery, no API token.** The recipe sets the project variable `envIsolation` to
  `service@proxysql`: every service then exposes its variables (prefixed with its hostname) to the `proxysql`
  service only. On each start, ProxySQL finds the MariaDB and PostgreSQL services among them, whatever their
  hostnames, and configures itself with their endpoints, users and passwords. Highly-available PostgreSQL
  services are recognized by their replica port. The runtime log lists what was found.
- **Routing by user.** Clients log in to ProxySQL with a database service's own user and password (the
  user of a MariaDB service is its hostname, of a PostgreSQL service `db`), and ProxySQL forwards the session
  to that service. Two services of the same protocol with the same user cannot be told apart by user: the
  first one by hostname gets the user, the others get their hostgroups but no user (noted in the log). This
  is the case for a second PostgreSQL service, whose default user is also `db`: create a differently named
  user in it and register it with `PROXYSQL_ADMIN_SQL` (see the maintenance guide of the app).
- **Discovery happens on start.** After adding or removing a database service, or rotating a database
  password, restart the `proxysql` service.
- **Stateless and horizontally scalable.** Every container renders the same configuration on start; no
  state is kept, so containers can be added, replaced and redeployed freely.
- **Backends are the managed service endpoints.** Failover inside the database clusters is handled by
  Zerops; ProxySQL reconnects through the same endpoint.

#### Adding ProxySQL to an existing project

Set the project variable `envIsolation` (**Project environment variables** in the GUI) to
`service@proxysql`, or add ` service@proxysql` to its current value, then import the service:

```yaml
# zeropsPreprocessor=on
services:
  - hostname: proxysql
    type: ubuntu@24.04
    buildFromGit: https://github.com/zerops-recipe-apps/proxysql-app
    vault:
      ADMIN_PASSWORD:
        value: <@generateRandomString(<32>)>
        sensitive: true
```

Database services with their own `envIsolation` value do not follow the project's one: add
`service@proxysql` to theirs, or ProxySQL will not see them. To keep a database away from ProxySQL, set
`-service@proxysql` on it.

### Connecting from other services

Point your application at the host `proxysql` instead of the database, with the databases' own users and
passwords. In your app's `zerops.yaml`, build the connection strings from the managed services' variables:

```yaml
run:
  envVariables:
    # MariaDB through ProxySQL
    MYSQL_URL: mysql://${mariadb_user}:${mariadb_password}@proxysql:3306/${mariadb_hostname}
    # PostgreSQL through ProxySQL: primary, and read replicas (HA) on 5433
    POSTGRES_URL: postgresql://${postgresql_user}:${postgresql_password}@proxysql:5432/${postgresql_dbName}
    POSTGRES_READ_URL: postgresql://${postgresql_user}:${postgresql_password}@proxysql:5433/${postgresql_dbName}
```

The `proxysql` service cannot publish ready-made connection strings itself: Zerops does not resolve
references inside another service's variables. TLS between the app and ProxySQL is optional.

ProxySQL authenticates clients itself. A database user you create later (`CREATE USER`, `CREATE ROLE ...
LOGIN`) must also be registered in ProxySQL with its password, see `PROXYSQL_ADMIN_SQL` in the
maintenance guide.

### Is my application compatible?

- **MariaDB (MySQL protocol)** is ProxySQL's mature module; applications generally work unchanged.
  Sessions that use temporary tables, user variables, `LOCK TABLES` or `GET_LOCK()` keep a dedicated backend
  connection, the others share pooled connections between transactions.
  On highly-available MariaDB (a Galera cluster whose Zerops proxies send reads to other nodes than
  writes), ProxySQL opens its backend connections with `wsrep_sync_wait=1`, so a SELECT always sees the
  session's earlier writes. Connected directly, about 4–5 % of such reads missed the row in our tests.
- **PostgreSQL** support is newer. Simple and extended queries, prepared statements, transactions and
  `COPY ... FROM STDIN` (simple protocol) work; `LISTEN`/`NOTIFY`, named portals (cursor-based fetching, e.g.
  JDBC `setFetchSize`), the extended protocol `Flush` message and mixed per-column result formats do not.
  Java clients that run into portal errors work with `preferQueryMode=simple`, Go's pgx with text result
  formats or the simple protocol. Keep those features on a direct connection to `postgresql:5432`, and test
  your application through ProxySQL before switching production traffic.

### Access from your machine

Connect with the [Zerops VPN](https://docs.zerops.io/references/networking/vpn) (`zcli vpn up <project-id>`)
and use `proxysql.zerops` as the host, for example:

```shell
mariadb -h proxysql.zerops -P 3306 -u mariadb -p
psql "host=proxysql.zerops port=5432 user=db dbname=db"
```

The ProxySQL admin interface is on port `6032` (MySQL protocol) and `6132` (PostgreSQL protocol), user
`radmin`, password in the `ADMIN_PASSWORD` variable of the `proxysql` service.

<!-- #ZEROPS_EXTRACT_END:knowledge-base# -->

---

For more database recipes see all [recipes](https://app.zerops.io/recipes) on Zerops.

Need help setting your project up? Join [Zerops Discord community](https://discord.gg/zeropsio).
