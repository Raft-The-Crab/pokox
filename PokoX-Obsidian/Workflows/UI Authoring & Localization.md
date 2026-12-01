# UI Authoring & Localization

The maker workflow for screens, from document to shipping blob.

## Author

1. Open the `.ui.json` document in Studio; the node tree is the single source of truth (28 node types, unique ids).
2. Layout with anchors/insets/constraints — the solver produces absolute boxes; preview at phone portrait and 1280×720 landscape (STU-07 presets).
3. Bind text/visibility/list sources to Mute `@state` symbols; two-way binds to server-owned fields are rejected.
4. Wire events to `fn` handlers; a missing handler is an error, not a silent no-op.
5. Theme via tokens (Classic/Flat skins); aliases resolve to a concrete color, cycles are rejected.
6. Undo/redo is LIFO with 4,096 entries; locked nodes refuse edits; nesting caps at 32.

## Localize

1. Run extraction (LOC-02) over markup, `.ui.json` values and `t(...)` literals; keys land in catalogs.
2. Compile catalogs (LOC-01): plural forms per CLDR category, placeholders validated across locales, one typed error per entry with key and line.
3. Runtime resolution (LOC-03): exact locale → primary language → base; `via` reports the hop; coverage is reportable; `en-US` is accepted as `en`.
4. RTL (LOC-04): mirrored boxes stay in the viewport; start/end swap; text alignment mirrors.
5. Fonts (LOC-05): game font → platform font → system font, depth 3; missing glyph is visible tofu plus `missing glyph U+XXXX`; subset CJK for the platform font.
6. Accessibility (LOC-06/07): roles per node type, labels/values, actions; focus ring over the a11y pre-order, D-pad/arrow nearest-boundary movement.
7. Input and senses (LOC-08/11): 256 remappable actions, reduced-motion clamp, color-blind palettes with 4.5:1 text contrast, font scale 100–200 %, optional audio cues.

## Runtime path

`.ui.json` → validate → compile → **PKUI** blob → runtime loads (no JSON parsing). Hot reload applies patches atomically; a rejected patch leaves root, state and revision untouched. Preview artifacts (PNG/HTML) are for review only and never ship.

## Verify

```
ctest --test-dir build-msvc -j12 -R "pokox_ui_" --output-on-failure
```

Coverage: schema, layout, canvas, editor, bindings, events, preview, hot reload, binary, theme, strings, extract, l10n, rtl, a11y, focus, input settings, cues, font fallback.

## Known gaps

- Binary loader recursion depth cap missing.
- LOC-09/LOC-10 platform adapters (Narrator/TalkBack) not implemented — no screen-reader smoke yet.
- AST-05 font assets not started, so LOC-05 is model-only in shipping builds.
- The design direction for Studio UI is token-driven (Classic/Flat); keep new screens on tokens, not one-off colors.

## Related

- [[Architecture/Studio UI Document System]]
- [[Architecture/Mute Language & Compiler]]
- [[Architecture/Work Queue, Gates & Status]]
