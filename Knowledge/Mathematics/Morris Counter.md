# Morris Counter

## What is it?

A **probabilistic approximate counter** that counts large numbers in tiny storage. Robert Morris's idea: instead of storing the count `n`, store a small value `c` that encodes an *estimate* of `n`, and increment it **probabilistically** — the bigger `c` gets, the smaller the chance of incrementing on each event.

## Why is it needed?

Exact counts need log₂(n) bits. When you need millions of counters (e.g., access frequency per key in a cache), full-precision counts are wasteful — an approximate count within a factor of ~2 is good enough, and fits in a byte.

## How does it work?

Classic Morris: counter `c` estimates `n ≈ 2^c - 1`. On each event, increment `c` with probability `1/2^c`:

- `c=0` → always increments (prob 1): first event definitely bumps it.
- `c=3` → increments with prob 1/8: expected 8 events per bump.
- `c=255` → prob 1/2^255: effectively frozen.

So the counter grows **logarithmically** — an 8-bit `c` can represent counts up to ~2^255. Expected value stays close to the true count; error is within ~2x.

### Redis's LFU use

Redis tracks "how hot is this key?" for LFU eviction with an **8-bit Morris counter** per object:

- Each access increments it *probabilistically* — hot keys rise, but ever slower (log-like growth, capped at 255).
- A periodic **decay** lowers counters over time — a key hot yesterday but idle now slowly loses its count, so LFU reflects *recent* popularity, not all-time.
- Counter also stores last-decrement time to compute the decay.

Same trick as before: trade exactness for a byte per key across millions of keys.

## Important details

- The counter is a *random variable* — the estimate is right in expectation; individual counters can drift. Fine for eviction ranking, not for billing.
- Tuning knobs (probability curve, decay period) control the accuracy/memory trade-off.
- Cousin of other probabilistic structures: HyperLogLog (cardinality), Bloom filters (membership) — same "tiny memory, approximate answer" family.

## Related concepts

- [[Redis Objects and Encodings]] — where the per-object counter lives
- [[Radix Trie]] — Redis internals family

## Projects / Journeys

- [[Redis Internals]]

## Sources

- [[Redis Internals playlist]] — LFU eviction episode (Morris counter, 8-bit, log of frequency + decay time)

## Questions / Things to revisit

- Derive why increment-probability `1/2^c` gives unbiased log-scale estimate.
- HyperLogLog vs Morris — same trick at register scale?
