# Economy, Exchange & Identity

Index note — details in [[Architecture/Economy, Ledger & Exchange]] and [[Architecture/Identity, Trust & Moderation]].

- **Invariant:** every Pokoin is in an account or the void; balanced ledger pairs; balances derived; conservation checked.
- **Flows:** asset sale 85 % dev / 15 % tax pool; share sale 85 % seller / 15 % void; dividends from the tax pool; play payouts untaxed.
- **Supply:** 100,000,000 fixed; `1,500 × R` weekly; 5,000/day payout; 7-day hold; 1,000 tx/user/day.
- **Exchange:** 10,000 shares/game, dev 20 % locked 180 days, bonding curve `P(s)=2(1+s/4000)²`, position cap 5 %, 18+ pending counsel.
- **Trust:** Guest → Basic → Device (TOFU) → Verified → Developer → Moderator; step-up OTP for spend; five trusted devices.
- **Moderation:** Poko Mod is a view over Firestore/D1/R2/Postgres; single-use HMAC hash keys; two distinct moderator votes to act.
- **Rule:** economic anomalies open cases, never automatic bans.

## Related

- [[Architecture/Economy, Ledger & Exchange]]
- [[Architecture/Identity, Trust & Moderation]]
- [[Architecture/Legal, Privacy & Compliance]]
