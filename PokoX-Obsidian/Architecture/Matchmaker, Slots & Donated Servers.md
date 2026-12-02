# Matchmaker, Slots & Donated Servers

From `docs/plan/07-matchmaker-and-servers.md`. Vocabulary: **game** (published `.pkx` with an owner), **realm** (one game's live environment), **slot** (one validator instance, up to 20 players), **session** (one match in a slot), **BYO** (developer server), **donated node** (community hardware).

## Two server sources, one table

Platform slots on Edgegap and donated/BYO slots appear in one slot table, differing by `source`. **20 CCU is the platform-slot cap only**; donated nodes add capacity on top; global CCU is uncapped.

## Slot states

`Cold → Waking → Ready → Full → Draining → Dead`.

- Wake timeout **90 s** (Edgegap's 60 s boot plus margin); drain **5 min**. `Waking` is the honest “wait for platform capacity” state.
- If wake fails twice, the slot goes `Dead` and the player is offered donated/BYO capacity or a queued retry.

## Allocation

1. Authenticate; verify entitlement via Firebase token at the Worker.
2. Rank candidates: `score = latencyWeight*rtt + loadPenalty*playerCount − affinityBonus`; party affinity applied.
3. Filter Full, Dead, Draining and version-mismatched slots.
4. Best `Ready` donated/BYO slot if opted in → best `Ready` platform slot → wake nearest `Cold` → queue.
5. Issue a **30-second HMAC ticket** (sessionId, slotId, nonce, version).
6. Client connects directly to the slot endpoint with the chosen transport.

## Queue

Valkey sorted sets per realm, scored by enqueue time with party-size boosts; deterministic FIFO; position and ETA from slot drain rate; entries expire after 5 minutes; a capacity wake or departure pulls the next entry.

## BYO / donated registration

Server POSTs a signed `register` message: gameId, version, endpoint, region, transport (tcp default or udp), maxPlayers, developerSig, nonce. Worker verifies against the developer pubkey, challenges the endpoint for reachability, writes a `Ready` slot with a **60 s heartbeat TTL**; missed heartbeat → `Dead`.

Donated hardware constraints:
- Runs only the **signed validator image**, hash-checked at boot.
- Scoped token: read own game's `.pkB`, write session events only.
- Never receives registry keys, ledger credentials, Firebase admin or moderation data.
- Session state in memory only, encrypted in transit, no disk writes of player data.
- 24 h withdrawal notice; sessions drain; no penalty.
- Staged 72 h before production (trusted contributors only for first 30 days); max ten nodes per donor entity; geo-tagged, capacity-capped.

## Related

- [[Architecture/Networking & Wire Protocol]]
- [[Architecture/Platform Services & Deployment Topology]]
- [[Systems/Networking, Matchmaker & Wire Protocol]]
