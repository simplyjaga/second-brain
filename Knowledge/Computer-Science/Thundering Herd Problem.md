# Thundering Herd Problem

## What is it?

When many clients/workers get released or triggered **at the same moment** and all hit a shared resource simultaneously — overwhelming it. Classic cases: thousands of clients retrying a down API at once, or many processes waking for the same lock/event.

## Why is it needed?

(The failure mode) A resource recovers — or a cache expires, or a lock frees — and the waiting "herd" stampedes it in sync, causing another collapse. Retries without thought turn a small outage into a self-inflicted DDoS.

## How does it work? / How to handle it

- **Backoff** — wait progressively longer between retries (exponential backoff: 1s, 2s, 4s…).
- **Jitter** — randomize the wait so the herd desynchronizes; without it, all clients retry on the same schedule and stampede again.
- **Retry budgets / caps** — limit total retries and give up cleanly (circuit breakers) instead of hammering forever.
- **Request coalescing** — for cache stampedes: let *one* request recompute the value while others wait or serve stale (cache stampede/dogpile protection).

## Important details

- Exponential backoff alone isn't enough — synchronized schedules still collide; jitter is the key ingredient.
- Same pattern everywhere: API retries, cache expiry, lock release, leader election, thundering herd on `accept()`.

## Related concepts

- [[Processes Threads and Cores]] — schedulers wake the herd; the same stampede idea at OS level

## Projects / Journeys

## Sources

- [Thundering Herd Problem and How not to do API retries — Arpit Bhayani](https://www.youtube.com/watch?v=8sTuCPh3s0s)

## Questions / Things to revisit

- Circuit breakers vs retry budgets — when to stop retrying entirely.
