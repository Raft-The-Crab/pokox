# Identity, Trust & Moderation

From `docs/plan/17-identity-security.md` and `docs/plan/10-moderation.md`. Firebase Auth proves the identity claim; **PokoX decides permission**. Chain: Firebase token → PokoX account → device binding → session ticket → game nonce.

## Trust levels

| Level | Achieved by | Grants |
|---|---|---|
| Guest | Offline local mode | Cached single-player only |
| Basic | Firebase sign-in | Online play, library, chat, wallet read |
| Device | TOFU on a device | Spend, purchase, market orders |
| Verified | Email verified + age confirmed | Sell, publish, receive payouts |
| Developer | Verified + registered developer key | Studio publish, BYO, share listing |
| Moderator | Verified + separate elevation + hardware key | Poko Mod access |

## Trust on first use

First sign-in generates a device keypair in the OS keystore, sends `devicePubkey + fingerprint + sign(challenge)`; the Worker returns Device trust. A new device starts at Basic and needs OTP step-up before spending. TOFU is convenience; step-up is the backstop. Five trusted devices, key rotation every 90 days, revocation enforced at ticket issuance within 5 minutes.

## Account lifecycle

Immutable userId; display name every 30 days. Suspension preserves ledger, blocks the game plane. Ban preserves ledger/audit, blocks all access, appealable. Deletion scrubs PII after 30 days but keeps ledger rows under a hashed userId — **conservation cannot be broken**. Dormant after 24 months.

Minors, enforced server-side: under 13 parental consent, no chat or Exchange, capped grants; 13–17 no Exchange, filtered chat, lower spend cap.

Developer key lives in Studio, 24 h cooldown before first publish. Moderators use separate elevation and a hardware key, never see identity, are reviewed monthly, and cannot be on developer duty in the same session; conflict-of-interest blocks reviewing own games.

## Session chain

Firebase ID token **1 h** → Worker session ticket **30 min** (userId, deviceId, trustLevel, roles) → matchmaker game nonce → HMAC key rotates every 5 min. **A game slot never accepts a Firebase token directly.**

## Recovery

Email/phone OTP revokes all devices; ten single-use recovery codes at Verified; manual support appeal logged in audit. Recovery never restores a spent balance.

## Anti-cheat layers

1. Signed binaries + encrypted transport (Ed25519, HMAC, ChaCha20-Poly1305); client integrity is advisory.
2. Server authority: `.pkB` rules, `ServerOwned` fields, projected hash, generic rejection.
3. Economic invariants: conservation, idempotency, caps, holds, activity proof.
4. Behavioral detection: perfect aim, identical inputs, 24/7 activity, young max-payout accounts, device clusters, wash trades, donor anomalies — signals open cases, never bans.
5. Response: replay evidence, suspicion thresholds 10 resync / 25 suspend / 50 review, kill switch, key rotation.

## Poko Mod (Windows-only egui dashboard)

A **view over existing truth**, not a second source: Firestore (live), D1 (registry), R2 (replay blobs), Postgres (cases, audit). No database credentials in the browser; Cloudflare Pages calls Workers that verify a Firebase moderator token and an unused hash key.

- **Hash keys:** `HMAC(serverSecret, modId | shiftId | nonce)`, single-use, 24 h, device-bound; claiming a report consumes it and writes `modId, reportId, timestamp, keyHash` to the immutable audit log. One case per moderator per shift.
- **Drill-down:** games → slots (source, region, state, players, version) → sessions → characters (projected state, inventory, suspicion) → reports. Slots older than 60 s disappear with the heartbeat.
- **Replay:** 64-tick ring in Redis, flushed to R2 as compressed CBOR every 10 s, retained 30 days; scrub with per-tick state hash, rejected ticks in red, field inspector, signed evidence export; read-only.
- **Cases:** statuses Open → Claimed → Reviewing → Voting → Resolved/Appealed/Closed; claim timeout 2 h; **two distinct moderator votes** required; claim and approval cannot share a key.
- **Actions:** warning, chat mute, temporary ban (1/7/30 d), permanent ban, asset removal, game takedown, share-trade suspension, payout hold — each audited and notified with a reason code, never a moderator identity.

## Related

- [[Architecture/Economy, Ledger & Exchange]]
- [[Architecture/Platform Services & Deployment Topology]]
- [[Architecture/Legal, Privacy & Compliance]]
- [[Systems/Economy, Exchange & Identity]]
