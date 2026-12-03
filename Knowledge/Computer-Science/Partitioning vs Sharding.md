# Partitioning vs Sharding

## What is it?

Two ways to split one logical table's data — the same core idea (map key → location), differing only in **where the data lives and who does the routing**:

- **Partitioning** — child tables inside *one* database/server. The engine routes.
- **Sharding** — chunks of the table spread across *different* servers. Something outside the DB routes.

## Why is it needed?

- **Partitioning** doesn't add capacity — it helps *storage and maintenance*: smaller indexes per partition, cheap drop/detach of old ranges, planner skips unneeded partitions.
- **Sharding** is the step that actually adds capacity — more machines, more data, more throughput.

## How does it work?

### Partitioning (one Postgres server)

```sql
CREATE TABLE users (
  user_id bigint NOT NULL,
  name text,
  email text,
  PRIMARY KEY (user_id)
) PARTITION BY RANGE (user_id);

CREATE TABLE users_1_10  PARTITION OF users FOR VALUES FROM (1)  TO (11);
CREATE TABLE users_11_20 PARTITION OF users FOR VALUES FROM (11) TO (21);
CREATE TABLE users_21_30 PARTITION OF users FOR VALUES FROM (21) TO (31);
```

App does `SELECT * FROM users WHERE user_id = 15` — Postgres sees 15 falls in `11 to 20` and reads only `users_11_20`. The app never names a partition; the parent `users` is the one name it uses.

### Sharding (many servers)

The same `users` table split by user_id range — but each range lives on a *different* Postgres server. No single instance can route to another machine, so the mapping key→server happens in your **application**, a **proxy**, or a tool like **Vitess**/**Citus**.

### The routing insight (the real distinction)

Both are "key → location" — the difference is the **layer**:

| | Partitioning | Sharding |
|---|---|---|
| Data lives | One server, child tables | Many servers |
| Router | The DB engine itself | App / proxy / Vitess / Citus |
| App awareness | None — queries parent table | Must pick the right server |
| Capacity gain | No | Yes |

### Where scaling types fit

Scaling has two directions — **vertical** (bigger machine) and **horizontal** (more machines):

- **Sharding is always horizontal** — by definition it puts data on multiple servers.
- **Partitioning is direction-neutral** — it's the *mechanism* of splitting. On one machine it complements vertical scaling (maintenance gains only). Spread across machines, partitioning *becomes* sharding — distributed DBs use the words interchangeably.

### Two flavors of sharding

- **Vertical sharding** — split by *columns or by table/function*: users on one server, orders on another (logical grouping). Sometimes called functional partitioning.
- **Horizontal sharding** — split by *rows* along a shard key (user_id range or hash). The common usage.

### Cross-shard joins are expensive

A join that was local on one server now needs data from two — network round-trips, data shuffling, or application-side joins. Consequences:

- **Shard-key choice is the design decision** — pick the key so your common queries stay single-shard.
- Workarounds: denormalize, duplicate small reference tables to every shard, or broadcast joins at the proxy layer.

### Alternative: separate schemas

`shard1.users`, `shard2.users` as independent tables — valid design, but the app must choose the schema itself: routing moves into application code, which declarative partitioning avoids.

## Important details

- Partition pruning: the planner skips partitions outside the query's range — big scan savings.
- Detach/drop an old partition = instant archival vs slow `DELETE`.
- Sharding's hard parts aren't the split — they're resharding, cross-shard queries/joins, and distributed transactions.

## Related concepts

- [[Database Tables Are Just Files]] — each partition is its own storage under the hood
- [[Vertical Sharding in Practice]] — routing config, binlog replication, cutover mechanics

## Projects / Journeys

## Sources

- [Database Sharding and Partitioning](https://www.youtube.com/watch?v=wXvljefXyEo)
- Chat discussion on routing layers and schema-based alternatives

## Questions / Things to revisit

- Consistent hashing for shard assignment — how resharding minimizes data movement.
