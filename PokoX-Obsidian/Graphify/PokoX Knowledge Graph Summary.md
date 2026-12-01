# PokoX Knowledge Graph Summary

`graphify-out/` holds an AST-level knowledge graph of the repo: `graph.json`, `GRAPH_REPORT.md` (god nodes, communities), `graph.html`, caches and the manifest. `PokoX-Obsidian/` is the human knowledge base; the graph is the machine map.

Last recorded report: **36,577 nodes · 63,620 edges · 3,047 communities** (90 % extracted, 10 % inferred).

## Rules

1. Before the first grep/source read for a codebase question, run `graphify query "<question>"`.
2. `graphify path "<A>" "<B>"` for relationships; `graphify explain "<concept>"` for focused concepts; `graphify section "<heading>"` to print a Markdown section without opening the file.
3. Read `GRAPH_REPORT.md` only for broad architecture review or when the scoped queries are not enough.
4. After modifying code, run `graphify update .` (AST-only, no API cost).
5. A committed `graph.json` is rewritten whole on every rebuild — a large diff is expected, not churn.

## Current hubs (from the report)

- Engine core (`cvar.cpp`, `config_file_test.cpp`), renderer (`FrameGraph`, `OrbitCamera`, `RenderError`), Mute (`IrInstr`, `SemanticErrorCode`, `HostcallDef`).
- Studio UI document (`Node`, `LayoutEngine`, `A11yTree`, `FocusRing`, `Theme`), server (`authority`, `matchmaker`), backend storage.
- Tests are first-class nodes; a module without a test target shows up as an isolated community — useful signal.

## What the graph is not

- It does not know runtime behaviour, build flags or Windows quirks; use the vault for those.
- It is regenerated from the working tree; uncommitted work appears after `graphify update .`.

## Related

- [[Rules/Graphify & Navigation Rules]]
- [[Architecture/Engine Overview & Module Graph]]
- [[Home]]
