# Networking & Wire Protocol

From `docs/plan/06-network.md`; implementation in `server/net/` and `client/*/net`.

## Datagram contract

- **Max 1,200 bytes per datagram**, fitting IPv6's 1,280-byte minimum MTU.
- Header: nonce, sequence, ackBits, channel; payload; **HMAC-SHA256 truncated to 8 bytes** over header+payload. HMAC is integrity, not encryption; nonce/seq/ackBits reject replays and out-of-window packets.
- Channels: gameplay (UDP unreliable + XOR-FEC + 64-packet resend window, latest wins), reliable ordered (control/chat), and bulk transfer. FEC group 4: parity is `pkt1 ^ … ^ pktK`; one loss per group is recoverable, two are not; parity packets carry HMAC and corrupt ones are dropped before state.
- Snapshot split: large snapshots split at field boundaries with `fragId`, `fragIndex`, `fragCount`; reassembly timeout 500 ms.
- Client jitter buffer 2–3 ticks, interpolation between snapshots, extrapolation ≤ 100 ms, snap to authoritative state on rejection; buffer adapts to measured jitter.

## Transport selection

| Situation | Transport |
|---|---|
| Desktop, UDP reachable | raw UDP + FEC |
| Web / restricted networks | QUIC or uWS fallback |
| Slot hosting | direct UDP/QUIC to slot |

## Budgets and limits

1,200 B/datagram, 9,600 bits payload, 30 packets/s/client, 64 kbps/client, FEC group 4, resend 64, fragment count 8, replay window 64. Adaptive tick rate 20 Hz normal, 10 Hz under thermal stress. Area-of-interest: authority sends only nearby entities.

## Authority rules

- The authority owns validated state; clients predict locally and reconcile by snapshot/rejection.
- `.pkB` rules run identically on both sides; `ServerOwned` fields are rejected as two-way UI binds and never written by clients.
- Tickets: matchmaker issues a 30 s HMAC ticket (sessionId, slotId, nonce, version); the slot verifies it before accepting a connection.
- Replication targets: `Target.Others` broadcasts to everyone but the sender; `@replicate` in Mute is the only way gameplay state crosses the wire.

## Related

- [[Architecture/Matchmaker, Slots & Donated Servers]]
- [[Architecture/Platform Services & Deployment Topology]]
- [[Systems/Networking, Matchmaker & Wire Protocol]]
- [[Architecture/Mute Language & Compiler]]
