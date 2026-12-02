# Spec Index (docs/plan)

Canonical specs. When a vault note and a spec disagree, the spec wins; when the spec and the code disagree, report it rather than silently choosing one.

| # | File | Covers |
|---|---|---|
| 00 | `00-decision-log.md` | Every settled decision and the rejected options — check before reopening a debate |
| 01 | `01-roadmap-and-gates.md` | Nine phases and their exit gates; 2028 failure modes |
| 02 | `02-work-queue.md` | Ordered waves, dependency-checked IDs, 18 gates, scaffold progress |
| 03 | `03-architecture.md` | Platform topology, service assignments, free-tier limits |
| 04 | `04-mute.md` | Mute language, stdlib, compiler, ISA, memory, determinism, traps, limits |
| 05 | `05-pkb-validation.md` | `.pkB` validation contract, field bounds, `assert` rules |
| 06 | `06-network.md` | Datagrams, FEC, HMAC, fragmentation, transport selection, budgets |
| 07 | `07-matchmaker-and-servers.md` | Realms, slot states, allocation, queue, BYO/donated nodes |
| 08 | `08-publishing-and-versions.md` | Words, WordKeys, releases, ordering, updates, APK flow |
| 09 | `09-economy.md` | Ledger invariant, Pokoins, Exchange curve, caps, idempotency |
| 10 | `10-moderation.md` | Poko Mod contract, hash keys, cases, actions, audit |
| 11 | `11-engine.md` | Engine principles, tiers, performance budgets |
| 12 | `12-app-interface.md` | Rust (egui) + Kotlin boundary, FFI error codes, exports |
| 13 | `13-ui-maker.md` | UI document schema, layout, bindings, events, a11y, l10n |
| 14 | `14-client.md` | Client shell, lifecycle, install/update, Android target |
| 15 | `15-assets.md` | Import settings, runtime formats, packing, budgets |
| 16 | `16-localization-a11y.md` | Localization, RTL, a11y, focus, input accessibility, cues |
| 17 | `17-identity-security.md` | Trust levels, TOFU, sessions, recovery, anti-cheat |
| 18 | `18-contributors.md` | Community roles, rewards, donor rules, CLA/DCO |
| 19 | `19-economy-simulator.md` | Deterministic Studio economy simulator, scenarios |
| 20 | `20-legal-privacy.md` | Entity/docs, virtual currency, jurisdictions, data map, gates |
| 21 | `21-engine-core.md` | Foundation: CVars, config, time, logging, math |
| 22 | `22-engine-rhi.md` | RHI contract, types, queues, capabilities, backends |
| 23 | `23-engine-renderer.md` | Frame graph, materials, passes, tiers |
| 24 | `24-engine-physics.md` | Q16.16 sim physics, shapes, broadphase, solver, character |
| 25 | `25-engine-audio.md` | Mixer graph, voices, Opus, spatial, effects |
| 26 | `26-engine-animation.md` | Skeleton, clips, state machine, blend trees, skinning |
| 27 | `27-engine-scene.md` | ECS, transforms, prefabs, CBOR, migrations |
| 28 | `28-engine-diagnostics.md` | Profiler, validation, fault tests, budgets |
| 29 | `29-boyr6-character-adaptation.md` | **Historical, superseded** — Poko is the character now |
| 30 | `30-mute-v1-completion.md` | Mute v1 completion scope |
| 31 | `31-demo-milestone-dec22.md` | Friends & family demo critical path to 2026-12-22 |

Status of what actually landed lives in `docs/eng-progress.md`; the vault note [[Architecture/Work Queue, Gates & Status]] summarizes it.

## Related

- [[Architecture/Work Queue, Gates & Status]]
- [[Home]]
