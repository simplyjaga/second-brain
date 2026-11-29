# Redis Objects and Encodings

## What is it?

Every value Redis stores is wrapped in a **Redis object** (`robj` in the C source) that records two separate things:

- **Type**: the data structure the client works with: string, list, hash, set or sorted set (zset). It decides which commands are allowed on the key.
- **Encoding**: how Redis actually lays that value out in memory right now. One type can have several encodings, and Redis picks one on its own.

The core idea in one line: **many commands point to one type, and each type has several possible encodings that Redis chooses based on the value and its size.**

~~~text
   commands                 type              encodings (chosen by Redis)
SET  GET  INCR  APPEND ──>  string  ──>  int │ embstr │ raw
LPUSH RPUSH LPOP LSET  ──>  list    ──>  listpack │ quicklist
HSET HGET HINCRBY      ──>  hash    ──>  listpack │ hashtable
SADD SREM SISMEMBER    ──>  set     ──>  intset │ listpack │ hashtable
ZADD ZINCRBY ZRANGE    ──>  zset    ──>  listpack │ skiplist
~~~

## Why is it needed?

Separating the two lets Redis optimize storage without ever changing what clients see.

| | Type | Encoding |
|---|---|---|
| Question it answers | Which commands are allowed on this key? | How is it laid out in memory right now? |
| Who sees it | the client (`TYPE k`, `WRONGTYPE` errors) | only the server (`OBJECT ENCODING k` for debugging) |
| Can it change on its own? | no. A string stays a string | yes, Redis switches it as the data changes |
| Goal | a stable, predictable API | memory and speed |

It's the interface-vs-implementation idea: the type is the contract, the encoding is a private detail.

## How does it work?

### The type comes from the command family

Redis doesn't record which command created a key. It records the data type that command creates:

| Command that creates the key | Type |
|---|---|
| `SET` | string |
| `LPUSH` / `RPUSH` | list |
| `HSET` | hash |
| `SADD` | set |
| `ZADD` | sorted set |

Naming trap: the **`SET` command creates a string**. The **set type** is created by `SADD`.

Every command checks the type first. Using a command on the wrong type gives `WRONGTYPE`, e.g. `INCR` on a list.

### Strings: the encoding comes from the value

`SET` stores every value as a string: ints, longs, floats and text alike. Redis then picks the encoding by looking at the value:

| `SET k ...` | Type | Encoding |
|---|---|---|
| `12` | string | `int` (fits in a signed 64-bit long) |
| `3.14` | string | `embstr`. There is no float encoding |
| `hello` | string | `embstr` (short string) |
| a string over 44 bytes | string | `raw` |

Only integers get a special numeric form. `INCRBYFLOAT` works by parsing the float string, doing the math, and storing the result as a string again.

### Collections: the encoding comes mostly from the size

| Type | Small | After it grows past a threshold |
|---|---|---|
| hash | `listpack` (compact flat array) | `hashtable` (over ~128 fields or a long value) |
| set | `intset` (all small integers) | `hashtable` |
| zset | `listpack` | `skiplist` + dict |

Small collections use compact arrays that save memory and fit in CPU cache. Large ones switch to structures with fast lookups. Thresholds are configurable (e.g. `hash-max-listpack-entries`).

Encodings change over time, usually in one direction. A hash starts as a `listpack` and becomes a `hashtable` once it grows. `APPEND` turns an `int` string into `raw`. Redis generally doesn't convert back when data shrinks, which avoids flip-flopping between encodings.

### `INCR` step by step

1. Is the type string? If not → `WRONGTYPE`.
2. Can the value be read as an integer? The `int` encoding is the fast path, but a `raw`/`embstr` value that parses as an integer also works.
3. Add 1, then store the result with the `int` encoding.

~~~text
SET k 1        → int encoding
APPEND k 2     → "12", now raw encoding
INCR k         → 13   (still works: the value parses as an integer)
SET k abc
INCR k         → ERR value is not an integer or out of range
~~~

Each type has its own increment commands rather than one shared `INCR`: `INCR`/`INCRBY`/`INCRBYFLOAT` for strings, `HINCRBY` for a hash field, `ZINCRBY` for a sorted-set score. Lists and sets have none.

## Important details

> [!question] My understanding, in my own words
> Multiple commands can point to a single storage type, and for that type Redis decides the encoding based on the value. `SET` stores everything as a string and records the type and an encoding; `INCR` checks the type, parses the value as an integer, updates it, and `GET` always returns the string form.

> [!question] Why doesn't Redis just take 12 as an int and return it as an int?
> Five reasons:
> 1. **One value, many readings.** The same `"12"` works with `INCR` (as an integer), `APPEND` (as text), `GETRANGE` (as bytes) and `SETBIT` (as bits). The command decides how to interpret the bytes, so one rule ("it's bytes") covers every command.
> 2. **Encodings change.** After `APPEND k abc`, an int-encoded `12` becomes raw `"12abc"`. If `GET` exposed the encoding's type, the same key would return an int one moment and a string the next. Hiding it keeps the contract stable.
> 3. **Languages disagree on what an int is.** Python ints are unbounded, Go uses `int64`, and a JavaScript `number` is exact only up to $2^{53}$. A string never loses precision.
> 4. **The memory win still happens.** The `int` encoding keeps the number inside the object's pointer field with no extra allocation, and Redis shares one object each for the integers 0–9999.
> 5. **A minimal protocol.** [[RESP]]2 has one binary-safe bulk string for data, which is trivial to implement in any language.
>
> RESP3 (Redis 6) added typed *replies* (doubles, booleans, maps), but stored values are still strings.

> [!question] So in my application I can't store an int — Redis gives back `'12'`?
> Yes. `GET` always returns a string (bytes in many clients), and the application converts it. The schema lives in the application's data model ("age is an int"), not in Redis:
>
> ~~~python
> r.set("user:1:age", 12)        # client sends "12"
> int(r.get("user:1:age"))       # → 12, converted by the app
> ~~~
>
> Common patterns: one string per field plus `int()`, a hash with a conversion per field, a JSON blob (`json.loads` restores types), the RedisJSON module, or an ORM like `redis-om`. The exception is **integer replies**: `INCR` returns a real integer (`:11` in RESP), while `GET` on the same key returns `'11'`.

- Object header: the type and encoding are 4-bit bit fields packed into one byte, next to LRU/LFU information, a reference count and a pointer to the data. The episode summary describes the struct as 12 bytes and saving ~40% per object; a 64-bit Redis build has a 16-byte `robj` (4 + 4 + 8), so the figure may describe a different layout.
- The LRU field in the same header is what approximated LRU eviction later reads.
- "One type, many encodings" is also what makes Redis extensible: new structures (like Bloom filters) can be added without changing the client-facing model.

## Related concepts

- [[RESP]] — why values arrive and leave as strings: RESP2 carries data only as bulk strings
- [[Radix Trie]] — another case of Redis picking a compact internal structure (rax)

## Projects / Journeys

- [[Redis Internals]] — applied in Kuyil, which currently keeps msgpack types visible instead of hiding them behind an encoding (see the Kuyil repo's NOTES.md)

## Sources

- [[Redis Internals playlist]] — episode "Object, Encodings, and Implementing INCR" (part 14 of 26): https://www.youtube.com/watch?v=Dl9h6sQAFfk
- Episode summaries: daily.dev post and Arpit Bhayani's LinkedIn announcement. These notes were written from those summaries plus Redis's documented behavior, not from the video transcript.

## Questions / Things to revisit

- Watch the episode and check the 12-byte vs 16-byte `robj` size claim.
- Exact thresholds for `embstr` (44 bytes) and the collection encodings in the Redis version the series uses.
- Shared integers 0–9999: how they interact with `maxmemory` LRU/LFU eviction.
