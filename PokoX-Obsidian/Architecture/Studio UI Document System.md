# Studio UI Document System

The maker's UI pipeline: a designer edits a `.ui.json` document in Studio, the document compiles to a `PKUI` binary blob, and the runtime loads that blob without parsing JSON. Localization, accessibility, focus navigation and theming sit on top of the same document tree. Code lives in `studio/shared/ui_document/` (library `poko_studio_ui_document`), one header/source/test trio per module.

## Contract

- **One document, one tree.** A `.ui.json` document declares nodes with ids; ids are unique across the document; every consumer walks the tree in pre-order and reports errors with the document path (`<node>.layout.constraints[i]`, `<node>.bind.field`, …).
- **Fail closed, never partial.** A parser, layout, binding, event, binary, theme or catalog error returns no result — never a half-applied tree. Errors carry node id, field/index and a typed code.
- **Studio compiles, runtime only loads.** `.ui.json` is a maker format; shipping builds read the `PKUI` blob. No JSON parsing on the runtime path.
- **State is preserved across hot reload.** A rejected patch leaves the old root, state bindings and revision untouched; applying a patch is copy-then-move.
- **Platform text is data.** Locale, plural category and accessibility labels resolve at runtime from catalogs and the a11y tree, not from hard-coded strings in the document.

## Module map (STU-01…STU-10)

| Row | Header | What it does | Test |
|---|---|---|---|
| STU-01 | `ui_document.hpp` | 28 node types (`Panel`…`ToastArea`), typed properties: layout (anchor, fixed/percent/fill, offset, constraints), style (theme, bevel, insets, nine-slice), text/bind/events. Duplicate ids, unknown types, invalid size/anchor/style/events fail; unknown keys warn. | `pokox_ui_document_test` |
| STU-02 | `ui_layout.hpp` | Constraint solver → absolute boxes per viewport: parent padding + child margin, nine anchors (`Stretch` pins all edges), fixed/percent/fill + offset, min/max clamps (min wins over conflicting max, clamps win over fill), absolute-edge relations applied in dependency order with subtree re-solve. Malformed/unknown/circular relations fail. Exact 2×/4× scaling. | `pokox_ui_layout_test` |
| STU-03 | `ui_canvas.hpp` | Canvas with rulers, 9-slice editing, selection and guides. | `pokox_ui_canvas_test` |
| STU-04 | `ui_editor.hpp` | Tree, inspector, undo/redo: LIFO history (default capacity 4096), push clears redo tail, 1,000 edits undo exactly, locked nodes reject edits, nesting capped at 32. | `pokox_ui_editor_test` |
| STU-05 | `ui_binding.hpp` | Resolves `bind`/`listSource` to Mute state field indices; `visible` identifiers scanned with keyword skipping; unknown symbol → `missing_symbol` (once per expression); two-way bind to server-owned field → `server_owned_write`. Renaming the Mute field breaks resolution. | `pokox_ui_binding_test` |
| STU-06 | `ui_events.hpp` | Collects `fn` declarations (line/column of the `fn` token) and resolves `events[].handler` to a function index; `missing_handler`, `empty_handler`; click → declaration line. | `pokox_ui_events_test` |
| STU-07 | `ui_preview.hpp` | Live preview with device presets: phone portrait and 1280×720 landscape at 1×, Android and 720p targets. | `pokox_ui_preview_test` |
| STU-08 | `ui_hot_reload.hpp` | Patch stream; 100 patches preserve `@state`; rejected revision leaves previous root/state/revision; apply is copy-then-move (atomic). | `pokox_ui_hot_reload_test` |
| STU-09 | `ui_binary.hpp` | `PKUI` blob writer/loader — magic, version, string table, node tree; no text parse on load. Truncation, out-of-range string index and trailing bytes each return a distinct `BinaryError`. | `pokox_ui_binary_test` |
| STU-10 | `ui_theme.hpp` | Theme token system with Classic and Flat skins; token aliases resolve to a concrete color, missing token and malformed reference are typed errors, alias cycles rejected with `depth_limit`/`malformed_reference` naming the chain; colors parse as hex. | `pokox_ui_theme_test` |

## Localization and accessibility (LOC-01…LOC-11)

| Row | Header | What it does | Test |
|---|---|---|---|
| LOC-01 | `ui_strings.hpp` | Catalog compiler: plural forms and placeholder validation across locales, six typed `CatalogError` codes with key and line, at most one error per entry. | `pokox_ui_strings_test` |
| LOC-02 | `ui_extract.hpp` | Extraction of `@key` from markup, `.ui.json` values and Mute `t(...)` literals; interpolation-aware scanner; unterminated string/comment errors; UTF-8 column numbers. | `pokox_ui_extract_test` |
| LOC-03 | `ui_l10n.hpp` | Runtime resolver: exact locale → primary language → base (`via` reports the hop), coverage report, duplicate-tag and argument errors, `en-US` accepted as `en`. | `pokox_ui_l10n_test` |
| LOC-04 | `ui_rtl.hpp` | RTL layout mode: mirrored boxes stay inside the viewport, start/end edges swap, text alignment mirrors. | `pokox_ui_rtl_test` |
| LOC-05 | `ui_font_fallback.hpp` | Chain game font → platform font → system font, depth 3; missing glyph returns visible tofu with `missing glyph U+XXXX` and a warning; subset planning for CJK. **Dependency AST-05 (font asset pipeline) is not implemented yet; the chain model is in place.** | `pokox_ui_font_fallback_test` |
| LOC-06 | `ui_a11y.hpp` | Accessibility tree generation: role per node type, interactive roles for menu/carousel, label/value fallback, allowed actions per role, hidden semantics. | `pokox_ui_a11y_test` |
| LOC-07 | `ui_focus.hpp` | Focus ring over the a11y pre-order; arrow/D-pad `move` with nearest-boundary fallback; edge-triggered pad `step`; full traversal. | `pokox_ui_focus_test` |
| LOC-08 | `ui_input_settings.hpp` | 256 remappable actions (keyboard/gamepad/touch), two bindings per action, duplicate-binding rejection, reduced-motion clamp, color-blind palettes with WCAG contrast helpers, font scale 100–200 %, JSON persistence round-trip. | `pokox_ui_input_settings_test` |
| LOC-09 | — | Windows UI Automation adapter — **not implemented**; Narrator smoke not run. | — |
| LOC-10 | — | Android `AccessibilityNodeInfo` adapter — **not implemented**; TalkBack smoke not run (needs SHL-17). | — |
| LOC-11 | `ui_cues.hpp` | Optional audio cues for focus/success/error/warning; per-cue interval (default 50 ms), per-cue mute, gain clamp 0–100. | `pokox_ui_cues_test` |

## Design tokens (the two shipped skins)

| Token | Classic (light) | Flat (dark) |
|---|---|---|
| `color.window` | `#ECE9D8` | `#1E2024` |
| `color.panel` | `#F6F3EA` | `#262A30` |
| `color.text` | `#121214` | `#F0F2F5` |
| `color.text.disabled` | `#9A978C` | `#7C828D` |
| `color.bevel.light` / `dark` | `#FFFFFF` / `#808078` | `#5A606C` / `#111316` |
| `color.accent` | `#316AC5` | `#4C8EF5` |
| `color.accent.text` | `#FFFFFF` | `#0B0F14` |
| `color.focus` | `{color.accent}` | `{color.accent}` |
| `stroke.bevel` | `1` | `1` |
| `space.s/m/l` | `4dp` / `8dp` / `16dp` | `4dp` / `8dp` / `16dp` |
| `radius.panel` | `0dp` | `6dp` |
| `font.ui` / `small` | `Segoe UI 9` / `Segoe UI 8` | same |

Both skins use the same token names and the same 4/8 px spacing scale; only values differ. New screens must reference these tokens (or add a token to both skins), never inline a color.

## Limits and invariants

- JSON reader (`poko/foundation/json`): nesting depth ≤ 64, no raw control bytes, lone surrogates, non-finite numbers or trailing bytes.
- Editor nesting cap 32; undo history default 4096 entries.
- **Layout solver:** rejects trees deeper than 32 (`depth_limit`) or larger than 5,000 nodes (`node_limit`) before walking them, so a deep/wide patch cannot overflow the stack.
- A11y tree limit: 5,000 nodes per screen (plan value) — generation must stay within it.
- Catalog: 50,000 strings, locale fallback depth 3, no fallback to a key name.
- **Binary loader (`PKUI`):** nesting depth ≤ 32 (`depth_limit`), empty ids (`empty_id`) and duplicate ids (`duplicate_id`) rejected, and decoded string bytes are capped at **8 × blob size** (`string_budget`) so repeated references to one table entry cannot amplify memory.
- **Theme aliases:** reference chain depth 32 and expanded output ≤ 1 MiB (`expansion_limit`), so a fan-out chain cannot explode exponentially.
- Font fallback depth 3; missing glyphs are visible tofu plus a warning, never silent substitution.
- A two-way binding to a `ServerOwned` field is a compile error — the server is the only writer.
- Runtime reads `PKUI` only; `.ui.json` never ships.

## Known gaps

- LOC-09/LOC-10 adapters and their Narrator/TalkBack smokes are open gate items (G8/G9 wave).
- LOC-05 is model-complete but waits on AST-05 for real font assets.
- Reviewer findings from 2026-12-01 not yet fixed: extraction scanner desync on multi-line interpolation inside `t("…")`, placeholder validation not checked *across* locales, CLDR plural rules beyond one/other missing, and 50,000-string catalog cap not enforced. These are the next LOC follow-ups.
- `/W4 /WX` is used by the direct `cl` builds but is not enforced by the CMake target or CI; the 19 UI sources compile clean at `/W4`.

## Related

- [[Architecture/Studio, Client, Server & Backend]]
- [[Workflows/UI Authoring & Localization]]
- [[Architecture/Work Queue, Gates & Status]]
- [[Rules/Testing & Verification Rules]]
