# DNS Resolution

## What is it?

How a hostname like `google.com` becomes an IP address. A hierarchical lookup where each level answers only the part it owns.

## The flow

```
[User / Browser]
      │
      ├─(1) Check local cache (Browser / OS / Router) ──► Found? Connect to IP!
      │
      ├─(2) Not cached: Query Recursive DNS Resolver (ISP / 8.8.8.8 / 1.1.1.1)
      │           │
      │           ├─(3) Ask Root Name Server ──────► "Try .com TLD server"
      │           │
      │           ├─(4) Ask TLD Name Server (.com) ► "Try example.com's NS"
      │           │
      │           └─(5) Ask Authoritative NS ──────► "IP is 93.184.216.34"
      │
      ├─(6) Cache IP & return to Browser
      │
      └─(7) Browser sends HTTP/HTTPS request to 93.184.216.34
```

## Who does what

- **Recursive resolver** — your lookup agent; does the whole walk and caches. Your ISP's DNS, your router (which forwards upstream), or public `1.1.1.1` / `8.8.8.8`.
- **Root nameserver** — points to the right TLD server ("try the `.com` TLD").
- **TLD nameserver** — stores info for all domains sharing an extension (`.com`, `.org`, `.in`). Doesn't know website IPs — only knows **which authoritative nameservers own each domain** under its extension.
- **Authoritative nameserver** — owns the domain's zone, returns the final IP.

## Subdomains — same walk, maybe one extra hop

- **`maps.google.com`** — identical flow. The authoritative NS for `google.com` simply returns the IP for the `maps` record. Subdomain ≠ different walk.
- **`one.two.google.com`** — depends on whether `two.google.com` is a *delegated zone*:
  - If not delegated: `google.com`'s authoritative NS answers directly — same flow.
  - If delegated (NS records exist for `two.google.com`): the authoritative NS replies "ask *those* servers" — one more referral hop, then `two.google.com`'s own NS answers for `one`.

So the hierarchy isn't strictly 3 levels — the walk keeps delegating as deep as the zone structure goes.

## The 13 roots + anycast

13 root nameserver **IPs** (`a`–`m`, run by Verisign, USC, Cogent, NASA…) — but not 13 physical servers. Each IP is **anycast**: hundreds of servers worldwide announce the same IP; routing sends your query to a near instance. One IP, many machines.

## Things I pondered

> [!question] Resolver vs root nameserver — same thing?
> No. Resolver = *your* lookup agent that walks the hierarchy. Root NS = one *stop inside* that walk — only answers "where is the TLD?", not the final IP. `8.8.8.8` is a resolver; it queries the `a`–`m` roots.

> [!question] ISP nameserver vs authoritative nameserver?
> ISP nameserver = recursive resolver (asks + caches on your behalf). Authoritative NS = owns the zone — the actual source of truth for that domain.

## Important details

- Caching everywhere (browser, OS, router, resolver) is why most lookups never reach the root.
- **TTL** controls freshness vs load.
- A domain's NS records (`ns1.example.com`, `ns2.example.com`) are the delegation pointer — registered via the registrar, published by the TLD.

## Related concepts

- [[Protocol]] — DNS is a protocol (UDP 53, mostly)

## Projects / Journeys

## Sources

- [How DNS really works and how it scales infinitely?](https://www.youtube.com/watch?v=g_gKI2HCElk)

## Questions / Things to revisit

- Anycast in depth — BGP, why it suits connectionless DNS (future separate note).
