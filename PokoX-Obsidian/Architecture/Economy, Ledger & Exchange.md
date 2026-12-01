# Economy, Ledger & Exchange

From `docs/plan/09-economy.md`. Single currency: **Pokoins** (integer, no decimals, never purchased with money, never cashed out).

## The invariant

> Every Pokoin is in an account or in the void, and every movement is a **balanced pair of ledger rows**.

- Balances are **derived**; a materialized balance is a cache rebuildable from the ledger.
- Accounts are typed: player, developer, treasury/system, escrow, void.
- A transaction never touches one row — a debit and credit are written in one Postgres transaction with an idempotency key.
- Conservation is checked in tests and by a periodic audit; a mismatch is a G10 stop-ship failure.

## Money flows

| Flow | Split |
|---|---|
| Asset sale | developer 85 % / platform 15 % (tax pool) |
| Share sale | seller 85 % / void 15 % |
| Share purchase | player → escrow → seller |
| Dividend | game's 15 % tax pool → shareholders pro-rata, **never play payouts** |
| Play payout | whole to the developer (community payouts separate) |

Play payouts are not taxed by the asset-sale pool (FIX F1): the 15 % pool exists only for asset sales and share trades.

## Supply and anti-abuse rules

- Fixed supply 100,000,000; `1,500 × R` weekly issuance.
- 5,000 Pokoins payout per day; 7-day hold before withdrawal/spend; 1,000 transactions/user/day.
- `R` recomputed Mondays; a 30-second proof-of-activity challenge.
- Economy is **closed** inside PokoX: no deposits, no withdrawals, no external cash-out (see [[Architecture/Legal, Privacy & Compliance]]).

## Exchange (virtual shares)

- 10,000 shares per game; developer keeps 20 % locked 180 days.
- Bonding curve: `P(s) = 2 × (1 + s/4000)²` Pokoins; v1 only (no order book, no leverage, no shorting).
- Perks by holding: 10 badge, 100 cosmetic, 500 title, 1,000 shareholder server, 2,500 quarterly vote.
- Position cap 5 % per game, 20 games, 10,000 Pokoins per game; 18+ gated pending counsel.
- Share ledger mirrors Pokoins: `share_entries(tx_id, game_id, account, delta, price, idem_key)`; escrow and credit happen in one transaction; **the client never reports share counts**.

## Idempotency and detection

Every write carries an idempotency key; retries are safe. Detectors: identical input hashes across accounts, young accounts at max payout, shared device fingerprints, 5-sigma balance velocity, self-trading, wash trades. **Each signal opens a case in Poko Mod — never an automatic ban.**

## API surface

`GET /wallet/:userId`, `/wallet/:userId/export`, `/economy/r`, `/market/positions/:userId`, `POST /market/order`, `GET /ledger/verify/:txId`. Reads cached 60 s at the edge; writes go through a Worker to Postgres with idempotency.

## Related

- [[Architecture/Identity, Trust & Moderation]]
- [[Architecture/Platform Services & Deployment Topology]]
- [[Systems/Economy, Exchange & Identity]]
