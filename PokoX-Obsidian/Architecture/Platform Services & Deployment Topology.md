# Platform Services & Deployment Topology

From `docs/plan/03-architecture.md`. Rule: **one source of truth per fact**; anything in Redis can be rebuilt.

## Topology

```
Clients -> Cloudflare Workers -> Platform backend/authority (HF Space)
                                  -> D1 / Aiven Postgres / R2 / Valkey
Slot allocation -> Edgegap platform slots + donated/BYO pool
Game plane -> direct UDP / QUIC / uWS fallback to the slot
```

Workers do token checks, rate limits, static routing and `.pkx` redirects; **they never carry per-tick traffic**. Game traffic goes directly to a slot (Edgegap or donated hardware).

## Service assignments

| Store | Holds | Never holds |
|---|---|---|
| Aiven PostgreSQL (1 GB) | users, games, asset metadata, ledger, shares, cases, audit | binary assets, game state |
| Cloudflare D1 (5 GB) | edge config, version maps, slot registry, CCU counters, release manifests | ledger, balances |
| R2 (10 GB, zero egress) | `.pkx` chunks, `.pk` backups, replay rings, installer mirror | hot transactional data |
| Valkey/Redis (1 GB) | rate limits, presence, queues, wake locks, session cache | balances, shares, inventory |
| Firestore | mod live-view, player presence pointers | economy state |
| Cloudinary | storefront image/video transforms | raw `.pkx` |
| Qdrant (1 GB) | Mute Library semantic search, asset similarity | authoritative data |

## Free-tier limits that shape the design

- **Hugging Face CPU Basic** (2 vCPU / 16 GB / **50 GB non-persistent** disk) hosts the platform backend/authority only; Spaces sleep when idle (48 h), mitigated by wake lock + cron. New accounts get no free Docker Spaces. This is why the in-memory session state is disposable.
- **Cloudflare Workers** 100k requests/day (pre-launch ceiling); R2 10 GB with zero egress; D1 5 GB.
- **Firebase Spark** 1 GB Firestore, ~50k reads/~20k writes/day, no card.
- **Edgegap free tier** for on-demand game-session containers, scale to zero.
- **Durable Objects (free)** for lobbies/presence/chat, SQLite backend only.
- **GitHub Releases**: 1,000 assets/release, < 2 GiB each, no total/bandwidth cap; REST 60/h unauthenticated — **clients never call it** (they go through R2/Pages).
- **Axiom** 500 GB ingest/mo for observability; **Sentry** for client crashes.

## Consequence for code

- The backend never holds engine state; the authority slot does.
- Balances only in Postgres; redis/cache layers are reconstructible.
- Release manifests in D1 are the pointer; bytes in R2 are immutable CID chunks.
- If platform capacity is unavailable, the player sees a queue or a donated/BYO slot — never an error (see [[Architecture/Matchmaker, Slots & Donated Servers]]).

## Related

- [[Architecture/Networking & Wire Protocol]]
- [[Architecture/Publishing & Word Versions]]
- [[Architecture/Economy, Ledger & Exchange]]
