# Mute Language & Compiler

Mute is the sandboxed game scripting language: statically typed, capability-secured, deterministic, compiled to SSA IR then bytecode inside `.pkB`. Spec: `docs/plan/04-mute.md`; implementation: `mute/` (`include/`, `src/`, `tools/`, `tests/`, `third_party/`).

## Language at a glance

- **Types.** Scalars `bool`, `i8…i64`, `u8…u64`, `f32`, `f64`, `string`; composites `array<T>`, `map<K,V>` (ordered B-tree, never a hash map), tuple, `struct`, `enum`, `option<T>`, `result<T,E>`; engine `vec2/3/4`, `mat4`, `quat`, `entity`, `asset<T>`, `ui.Node`, `body`; special `Unit`, `Never`, capability tokens (`Net`, `Physics`, `Storage`, `Ui`).
- **Absence and errors.** `option<T>` = `some(x)`/`none`; `result<T,E>` = `ok`/`err` with `?` propagation. `let` immutable, `var` mutable. No `nil`, no subtyping except `never <: T`, no implicit numeric conversion, generic parameters invariant.
- **Syntax.** `package "com.poko.hub" version "SecretV1?"`, `allow: net, ui, storage, asset`, `import "pkg://poko/ui@WobblyMango"`. `if`, `for..in`, `while`, `loop`, `match` with patterns, `guard`, `break`, `continue`, `return`; no `goto`. `async`/`await`/`spawn`/channels with FIFO cooperative scheduling.
- **Decorators.** `@state` (replicated/serialized), `@on(Event)`, `@every(seconds)`, `@replicate(value, Target.Others)`.
- **Example.**
  ```mute
  struct Item { id: u32, name: string, price: u32 }
  enum ShopError { Insufficient, SoldOut, InvalidId }
  @state var balance: u32 = 1500
  @on(BuyPressed) fn buy(id: u32) -> result<Unit, ShopError> {
    let item = market.lookup(id).ok_or(InvalidId)?
    guard balance >= item.price else { return err(Insufficient) }
    balance -= item.price
    return ok(())
  }
  ```

## Standard library

`math` (deterministic sin/cos/sqrt/floor/round/clamp/lerp/powf, vector/matrix/quat, seeded xorshift128+ RNG), `net` (replicate/broadcast/request/Channel/Target), `ui` (node/bind/toast/animate/list), `asset` (load/prefetch/release/metadata), `physics` (raycast/overlap/body/impulses — routed by field policy), `time` (**tick/dt/simNow; no wall clock in sim code**), `crypto` (fixed sha256/hmac/sign/verify), `log`, `storage` (namespaced `gameId:playerId:key`), `collections`.

## Compiler

Passes: **lex/parse → name & capability resolution → type & determinism checks → SSA IR lowering → optimization → bytecode + debug info → `.pkB` → verify.** Optimizations must preserve IEEE-754 and the state hash. Tests: `mute_lexer_*`, `mute_parser_*`, `mute_semantic_*`, `mute_ir_*`, `mute_bytecode_*`, `mute_g1_replay`, `mute_evaluator_reference`.

- **SSA IR:** `IrInstr`; verification after lowering; hostcall IDs resolve to `HostcallDef`; `SemanticErrorCode` covers type/capability violations with source spans.
- **Determinism lint:** rejects float literals in sim physics, wall-clock use, and any nondeterministic construct in validated code.

## Runtime

- **Registers:** 64-bit cells; aggregates are heap objects referenced by 64-bit handles; `r0` is read-only zero.
- **Memory:** bump-allocated tick arena reset in O(1); anything reachable from `@state` at tick end is promoted to ref-counted heap; cycles impossible by type rule; entity handle `{index, generation}` in one `u64`, stale generation traps `0x08`.
- **Determinism contract:** no wall clock/environment/addresses in state; explicit seeded RNG; strict IEEE-754 round-to-nearest-even, no FMA contraction, no fast-math, SSE2 baseline; fixed minimax transcendental polynomials (never libm); FIFO async; `@state` serialized in declaration order and hashed xxHash64 seed 0; CI replays a 10,000-tick log on Android arm64, Windows x64 and Linux x64 — one mismatch blocks release.

## Capabilities and traps

`Net, Physics, Storage, Ui, Asset, Crypto, Log, Time, Replicate, Spawn`. Package `allow:` is the ceiling; functions can narrow with `requires(...)`; `with(net.limit(10))` attenuates. Capability tokens cannot be stored in `@state`, sent over the network or serialized into `.pkB`; importing a broader package than allowed is a compile error.

Traps: `0x01` budget, `0x02` depth, `0x03` heap, `0x04` bounds, `0x05` divide-zero, `0x06` conversion, `0x07` unwrap, `0x08` stale handle, `0x09` opcode, `0x0A` hostcall id, `0x0B` signature, `0x0C` capability, `0x0D` state hash, `0x0E` replicate target, `0x0F` cancellation, `0x10` arena.

## Limits

1M instructions/tick, 64 MB heap/script, 256 MB/game, depth 64, 256 registers/frame, 1,000 scripts/game, 50 dependencies, 1,000 hostcalls/tick.

## Packages

`mute.toml` (name, semver-by-word, description, author, license, `muteVersion`, capabilities, deps, repo) and `mute.lock` (exact words + CIDs). One version per package per build. Publishing: manifest validation → capability audit → determinism lint → opcode budget → sandboxed 1,000-tick run → human review for sensitive capabilities → Ed25519 signature → registry. **85/15 revenue share through the ledger.**

## Related

- [[Systems/Poko Mod & Scripting (Mute)]]
- [[Architecture/Engine Overview & Module Graph]]
- [[Architecture/Studio UI Document System]]
- [[Architecture/Economy, Ledger & Exchange]]
