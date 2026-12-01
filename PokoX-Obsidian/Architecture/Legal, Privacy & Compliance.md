# Legal, Privacy & Compliance

From `docs/plan/20-legal-privacy.md`. **Not legal advice** — an engineering checklist; counsel must review before launch, especially the Exchange.

## Entity and documents

A registered entity is required even at $0 revenue: ToS party, DMCA agent, privacy contact. Documents: Terms of Service, Privacy Policy, Community Guidelines, Developer Agreement, Marketplace and Exchange Terms, EULA, DMCA Policy, Moderator Code of Conduct, Children's Privacy Notice, Virtual Currency and Refund Terms. LEG-01 tracks drafted vs “needs counsel”.

## Virtual-currency rules (highest risk)

| Rule | Reason |
|---|---|
| Pokoins have no cash value; cannot be bought or sold for money | avoids money-transmission/securities exposure |
| Non-transferable outside PokoX | no secondary market |
| Ledger authoritative; erased balances are not restored | matches the design |
| No refunds except as published | aligns with takedown rules |
| Developer Pokoins are the developer's tax responsibility | no employment relationship |
| Shares are virtual support units, not securities | no buy-in/cash-out/return promise |

Never write “invest”; write “support a game”. Exchange is **18+ gated pending counsel**, dividends are Pokoins redeemable only inside PokoX.

## Jurisdictions

GDPR/UK GDPR (lawful basis, DSR, 72 h breach notice, DPAs, SCCs); CCPA/CPRA (notice, opt-out, deletion, no sale); COPPA (under-13 parental consent, no profiling); PIPL (separate consent, region-pinned PRC data, documented transfers); DMCA (registered agent, counter-notice, repeat-infringer policy, takedown flow in publishing).

## Data map

| Data | Store | Retention | Rights |
|---|---|---|---|
| Identity, email, phone | Firebase + Postgres | life + 30 d | access, correct, delete |
| Ledger entries | Postgres | permanent, pseudonymized on deletion | export; no erasure (conservation) |
| Device fingerprints | Postgres | 90 d after revocation | delete on request |
| Replay rings | R2 | 30 d | delete unless case evidence |
| Cases and audit | Postgres | permanent | appeal, redact PII |
| Chat | Postgres/Firestore | 30 d | delete on request |
| Telemetry | minimal, local to Sentry | 90 d | opt-in, no ad profiling |
| `.pk` mirrors | GitHub | account life | delete on request |

Deletion scrubs PII but keeps ledger rows under a hashed userId — the policy must say so plainly.

## Privacy by design already in the architecture

Keystore-only tokens; no wall clock in sim; replay rings exclude inventory/economy fields; moderator identity hidden; no ad tracking; minimal telemetry; server-side age gates. Each is a documented control in the privacy policy.

## Operational tasks

DPIA before launch; vendor DPA checklist; incident runbook with a 72 h clock; DMCA agent registration; guideline versioning with a public changelog; transparency-report template; counsel review of Exchange terms.

## Donors and contributors

Donor agreement (18 clauses: voluntary, scope, access limits, withdrawal, liability, no influence). Contributor CLA keeps copyright with the contributor and grants a perpetual royalty-free licence; DCO sign-off; no employment relationship.

## Pre-launch gates

LEG-01 drafts exist; LEG-02 every DPA has a status; LEG-03 data map published; LEG-04 DMCA agent registered; LEG-05 incident runbook/contacts; LEG-06 backup restore drill; LEG-07 security.txt and disclosure page. Counsel review is required before donors, Exchange or the privacy policy ship.

## Related

- [[Architecture/Economy, Ledger & Exchange]]
- [[Architecture/Identity, Trust & Moderation]]
- [[Architecture/Publishing & Word Versions]]
