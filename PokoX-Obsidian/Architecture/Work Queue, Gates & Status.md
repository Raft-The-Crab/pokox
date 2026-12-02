# Work Queue, Gates & Status

`docs/plan/02-work-queue.md` is canonical: ordered waves with dependency-checked task IDs, and 18 hard gates (G1–G18). A gate that fails stops work; it is never waived. `docs/eng-progress.md` records what actually landed and how it was verified.

## Wave order

| Wave | Scope | Gate |
|---|---|---|
| 1 | Engine seed + deterministic core (ENG, MUT) | G1, G2 — stop if hashes differ |
| 2 | Trust primitives (NET, BAK, IDN) | G3–G5 — stop if invalid state accepted |
| 3 | Authoring (SHL, AST, STU, PUB) | G6, G7 — stop if bindings or textures fail |
| 4 | Delivery (CLI, LOC, VER) | G8, G9 — stop if cache or offline unsafe |
| 5 | Economy and play (ECO, BAK matchmaker) | G10, G11 — stop if conservation or CCU broken |
| 6 | Safety and versions (PUB, MOD, VER, IDN security) | G12, G13 — stop if gates bypassed or audit altered |
| 7 | Platforms and extras (EXC, LOC, ENG AAA, COM) | G14, G15 — stop if ledgers or fallback fail |
| 8 | Slices and launch (game content) | G16, G17 — launch only if both pass |
| 9 | Production readiness and adversarial hardening (PENT) | G18 — no production launch while any PENT row is open |

## Where the Studio UI work sits

- Wave 3 (authoring): STU-01…STU-10. **All ten landed** (2026-11-30/12-01).
- Wave 4 (delivery): LOC-01…LOC-08. LOC-01…LOC-04, 06, 07 landed; LOC-05, 08, 11 implemented 2026-12-01. LOC-09/LOC-10 adapters remain.
- Wave 7: LOC-11 (audio cues) sits with the “extras” rows; implemented 2026-12-01.
- Gate G6/G7 depends on STU-05 and AST-02: bindings pass, but AST-02 (texture import) and AST-05 (fonts) are not finished, so the gate is not closed.

## Definition of done

1. The acceptance sentence for the row is demonstrably true (test or smoke), not just compiled.
2. `ctest` covering the change is green; the four known Windows temp-dir failures are excluded only by naming them.
3. `docs/eng-progress.md` gets a dated entry with the command and result.
4. `graphify update .` runs so the graph matches the tree.
5. `git commit -- <paths>` only — never `git add -A`/`git commit -a`.

## Current snapshot

- 195 ctest cases in `build-msvc`; 191 pass; the same four fail before and after any change (`pokox_cube_golden_encoder`, `pokox_desktop_evidence_tests`, `version_integration`, `golden_harness`) — Python `TemporaryDirectory` cleanup against read-only/locked files on Windows.
- Uncommitted work is normal in this repo; the tree carries the UI modules and docs. `graphify-out/` is rebuilt whole and its diff is expected to be large.

## Related

- [[Workflows/Session Handoff]]
- [[Architecture/Studio UI Document System]]
- [[Rules/Testing & Verification Rules]]
