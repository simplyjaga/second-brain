# Transactions and ACID

## What is it?

A **transaction** is a group of operations treated as one atomic unit — either all of it applies or none of it does. **ACID** is the set of guarantees a transactional database offers: Atomicity, Consistency, Isolation, Durability.

## Why is it needed?

Real operations span multiple writes (transfer money = debit + credit). Without transactions, a crash or concurrent access can leave the system half-updated or let users observe each other's uncommitted state.

## ACID properties

| Property | Guarantee | Intuition |
|---|---|---|
| **Atomicity** | All-or-nothing | Partial transactions roll back; never a half-applied state |
| **Consistency** | Valid state → valid state | Constraints/invariants hold before and after |
| **Isolation** | Concurrent transactions don't interfere | Depends on the *isolation level* — the tunable part |
| **Durability** | Committed = survives crashes | Backed by the [[Write-Ahead Log]] (redo on recovery) |

## Isolation levels

Isolation is the dial — stronger isolation = fewer concurrency anomalies, more locking/coordination cost. Levels, weakest → strongest:

### Read Uncommitted

- A transaction can read **uncommitted changes** from other transactions — a *dirty read*.
- Mostly exists as the conceptual bottom rung, but it's *fine when approximate answers are acceptable*: reading a post's **like/follower count** mid-update — off-by-a-few for a moment isn't the end of the world, and you skip all locking overhead.
- Not fine for: balances, inventory, anything feeding decisions or writes.

**Where is the level set?** Both layers:
- **DB default** — configured at the server/session level (e.g., Postgres default is Read Committed, MySQL InnoDB default is Repeatable Read).
- **Per-transaction override** — `SET TRANSACTION ISOLATION LEVEL ...` inside a txn (or `SET SESSION` for all txns on a connection). So a mostly-strict DB can still run one dirty-read-tolerant count query at Read Uncommitted.

### Anomalies to map levels against

| Anomaly | What it is |
|---|---|
| Dirty read | See uncommitted data from another txn |
| Non-repeatable read | Same row, two reads, different values |
| Phantom read | Same query, second run returns new rows |
| Write skew | Two txns read a set, write disjoint parts, invariant breaks |

## Important details

- Durability is where [[Write-Ahead Log|WAL]] plugs in: commit hits the log first, ack, pages flush later.
- Isolation is implemented via locking (pessimistic) or versioning/MVCC (optimistic-ish) — different DBs, different defaults.

## Related concepts

- [[Write-Ahead Log]] — the durability mechanism
- [[Log vs Snapshot]] — recovery patterns underneath

## Projects / Journeys

- [[Redis Internals]] — Redis transactions (MULTI/EXEC) are a different, weaker model worth contrasting

## Sources

- [Read Uncommitted Isolation Level](https://www.youtube.com/watch?v=AiPGbVjl3JY)

## Questions / Things to revisit

- How does Redis MULTI/EXEC compare — atomic but no isolation levels?
- MVCC mechanics — how Postgres implements Repeatable Read with snapshots.
