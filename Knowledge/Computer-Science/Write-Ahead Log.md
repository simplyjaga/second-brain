# Write-Ahead Log (WAL)

## What is it?

A durability pattern where every change is **first appended to an ordered log on disk**, and only then does the system acknowledge it. The actual data pages get written lazily, in the background. The classic instance of the "log" side of [[Log vs Snapshot]].

## Why is it needed?

Direct page writes are slow (random I/O) and a crash mid-write leaves torn state. An append-only log is sequential (fast) and gives a replayable record: after a crash, the engine replays the log to redo committed changes that never made it to disk pages.

## How does it work?

Write path for a client change:

1. Append the change to the WAL and flush it to disk (`fsync`).
2. Report **success to the client** — the change is now durable even though no data page was touched.
3. The DB engine **asynchronously** flushes the dirty page to the data files later (checkpoint).

### The buffer pool: where reads and writes live

> [!note] My understanding
> Think of the buffer pool as **one shared shelf of pages**. Reads and writes both put pages on it. The only difference is a label on each page: *clean* means it matches disk, *dirty* means it's been changed and still needs writing. Nothing is split into a "read shelf" and a "write shelf."
>
> A read always checks the buffer pool first. If the page is there — whether clean or dirty — the engine uses that copy, so it sees the latest committed change. If the page isn't in the pool, the engine loads it from disk. That load is safe because the engine never reads a stale disk page while a newer version is still only in memory: a dirty page stays in the pool until it's flushed, and it can't be evicted without being written first. So a client can't end up with an old value.

The "no stale read" guarantee comes from the eviction rule: **a dirty page cannot leave the pool without being written to disk first.** Until the flush happens, the pool copy is the freshest version and it's what everyone reads.

## Log integrity: checksums and sequence numbers

- **CRC checksums per record** — each WAL record carries a checksum. During crash recovery, replay stops at the first corrupted/torn record, so a partially-written tail never gets applied.
- **Log Sequence Number (LSN)** — a record's position is literally its **byte offset** in the log file. Monotonic, dense, cheap: pages remember the LSN of their last change so recovery knows exactly where to start replaying (the redo point).

## Important details

- Sequential appends vs random page writes is *the* core win — same reason Redis chose AOF-style logging over frequent snapshots.
- Durability knob exists everywhere: Postgres `synchronous_commit`, Redis `appendfsync` — trade fsync frequency for throughput.
- WAL grows forever → checkpoints advance the "safe to truncate" point; old segments get recycled/archived.

## Related concepts

- [[Log vs Snapshot]] — WAL is the canonical log instance
- [[Redis Persistence]] — Redis's AOF is the same idea (rewrite = log compaction)

## Projects / Journeys

## Sources

- [How does the database guarantee reliability using write-ahead logging?](https://www.youtube.com/watch?v=wI4hKwl1Cn4)

## Questions / Things to revisit

- How do checkpoints decide the truncation point — interplay with long-running transactions holding back LSN?
