# Vertical Sharding in Practice

## What is it?

The mechanics of actually doing [[Partitioning vs Sharding|vertical sharding]] — moving a table like `T2` from DB1 to DB2 while a live app keeps running. Video notes from Arpit Bhayani's walkthrough.

## The approach (video flow)

1. **Route by config** — shards share table names (`T2` exists on both); app servers read "which shard owns T2" from shared config.
2. **Replicate** — a replicator tails DB1's binlog and applies changes to DB2 after an initial snapshot.
3. **Cut over** — update the config so app servers route to DB2; fence writes on DB1.

## Notes from the video

**Routing config — ZooKeeper vs queues/pub-sub**

- ZooKeeper is a *coordination/metadata store*, not a queue — stores the T2→shard mapping and uses **watches** to push updates to all connected app servers (no polling).
- Plain work queue fails: one consumer per message → only one app server learns the new route.
- Pub/Sub works if every app-server instance has its own subscription (own consumer group / channel) so updates broadcast.
- Caveats: fetch latest config on startup/reconnect; version the config so out-of-order events can't overwrite newer state.

**Replication — WAL vs binlog**

- [[Write-Ahead Log|WAL]] = crash-recovery/durability log; **binlog** = MySQL's server-layer change log for replication, CDC, point-in-time recovery.
- MySQL (InnoDB) has both: internal redo log (WAL) + server-level binlog. Postgres uses one WAL for both.

**What's in the binlog (`binlog_format`)**

| Format | Contents | Notes |
|---|---|---|
| `ROW` | Actual row changes (before/after) | Preferred — deterministic |
| `STATEMENT` | SQL statements | Drifts with `NOW()`, `RAND()`, `UUID()` |
| `MIXED` | Statement default, row for unsafe | Compromise |

Replicator rules: track exact binlog position after the snapshot, schema must match on DB2, applied writes **idempotent** for retries.

**Cutover — the rename trick**

- Same table name on both shards → app queries don't change.
- Rename `T2` → `T2_BAK` on DB1 = atomic **write fence**: laggard app servers get "table not found" instead of silently writing to the stale copy. Brief error window traded for consistency; `T2_BAK` stays as rollback.

**High-write tables — zero-downtime pattern**

1. Dual-writes (or CDC mirroring) to DB2 without stopping traffic.
2. Backfill history in small PK batches with conflict-safe upserts (`INSERT IGNORE` / `ON DUPLICATE KEY UPDATE`); verify counts/checksums.
3. Shift reads → verify → move write authority once lag ≈ 0.

Alternatives: move smaller tables first, horizontal-shard the one massive table, or buffer write spikes ahead of the DB.

## Things I pondered

> [!question] Why does a competing work queue fail for config broadcast?
> One consumer per message → only one app server gets the new route.

> [!question] WAL vs binlog — same thing?
> No: WAL is durability/crash recovery; binlog is replication/CDC. MySQL has both, Postgres one.

> [!question] Why rename the old table instead of just updating config?
> Atomic write fence + keeps `T2_BAK` as a rollback copy.

> [!question] Does the app need different table names per shard?
> No — same name on both shards; config says which server owns it.

## Related concepts

- [[Partitioning vs Sharding]]
- [[Write-Ahead Log]]

## Projects / Journeys

## Sources

- [How to Implement Vertical Sharding — Arpit Bhayani](https://www.youtube.com/watch?v=9iAJjtvBwyI)

## Questions / Things to revisit

- ZooKeeper watches vs etcd/consul — same pattern across coordination stores?
