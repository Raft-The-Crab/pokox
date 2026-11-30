# Graphify & Navigation Rules

Project Poko maintains a full AST + semantic knowledge graph at `graphify-out/`.

## Rules
1. Run `graphify query "<question>"` **before** your first grep, search, or source-file read for any codebase question.
2. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts.
3. Use `graphify section "<heading>"` for Markdown headings instead of opening whole `.md` files.
4. Read `graphify-out/GRAPH_REPORT.md` only for broad architecture reviews.
5. After modifying code, run `graphify update .` (AST-only, zero API cost).

## Related
- [[Home]]
- [[Graphify/PokoX Knowledge Graph Summary]]
- [[Rules/PokoX Working Agreements]]
