# Poko Mod & Scripting (Mute)

Index note — the detail lives in [[Architecture/Mute Language & Compiler]].

- **Where:** `mute/` (compiler, VM, stdlib, tools, tests); runtime bytecode ships in `.pkB`.
- **Model:** statically typed, capability-secured, deterministic; `option`/`result`, `let`/`var`, `@state`, `@on`, `@every`, `@replicate`.
- **Determinism:** fixed-point sim, seeded RNG, no wall clock, IEEE-754 strict, FIFO async; 10,000-tick replay across x64/arm64.
- **Security:** package `allow:` ceilings, `requires(...)`, capability attenuation, typed traps `0x01`–`0x10`, limits (1M instr/tick, 64 MB heap, depth 64).
- **Moderator side:** Poko Mod never executes scripts; it reads projected state and replays ([[Architecture/Identity, Trust & Moderation]]).
- **Library economics:** 85/15 revenue share, capability audit + sandboxed run before publish, Ed25519 signature.
- **Tests:** `mute_lexer_*`, `mute_parser_*`, `mute_semantic_*`, `mute_ir_*`, `mute_bytecode_*`, `mute_g1_replay`, `mute_evaluator_reference`; fuzzers `fuzz_lexer`, `fuzz_bytecode` (clang-cl only).

## Related

- [[Architecture/Mute Language & Compiler]]
- [[Architecture/Economy, Ledger & Exchange]]
- [[Architecture/Studio UI Document System]]
