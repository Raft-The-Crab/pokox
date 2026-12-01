# Networking, Matchmaker & Wire Protocol

Index note — details in [[Architecture/Networking & Wire Protocol]] and [[Architecture/Matchmaker, Slots & Donated Servers]].

- **Datagram:** ≤ 1,200 B, nonce/seq/ackBits, HMAC-SHA256 truncated to 8 B; FEC group 4, 64-packet resend, fragment reassembly 500 ms.
- **Tick:** 20 Hz adaptive to 10 Hz under thermal stress; client jitter buffer 2–3 ticks, extrapolation ≤ 100 ms.
- **Authority:** server-owned validated state; client predicts and reconciles; `.pkB` runs identically both sides.
- **Slots:** one table for platform + donated/BYO; states `Cold/Waking/Ready/Full/Draining/Dead`; wake 30 s, drain 5 min; 30 s HMAC ticket.
- **Platform cap:** 20 CCU per platform slot only; donated capacity adds on top; global CCU uncapped.
- **Transport:** UDP+FEC primary; QUIC/uWS fallback for web/restricted networks.
- **Ticket chain:** Firebase token → session ticket (30 min) → matchmaker nonce → slot HMAC key (5 min rotation).

## Related

- [[Architecture/Networking & Wire Protocol]]
- [[Architecture/Matchmaker, Slots & Donated Servers]]
- [[Architecture/Platform Services & Deployment Topology]]
