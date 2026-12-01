# Feature & Engine Development

The loop for any queue row or engine feature.

## 1. Pick a row

- Read `docs/plan/02-work-queue.md`: the row's acceptance sentence and dependencies decide whether it is unblocked.
- Read the owning spec (`docs/plan/NN-*.md`) and the current status in `docs/eng-progress.md`.
- If the row touches an existing module, read its header contract and test first.

## 2. Write the contract

Header doc comment states what the module guarantees: inputs, error codes, limits, atomicity. Tests assert the contract, not the code.

## 3. Implement as a module trio

```
studio/shared/ui_document/
  include/poko/studio/ui_<name>.hpp
  src/ui_<name>.cpp
  tests/unit/ui_<name>_test.cpp
```

- Namespace `poko::studio`; value types; typed error codes; no partial results.
- UI modules link only `poko_studio_ui_document` (which brings `poko_json` and foundation).
- Register `pokox_ui_<name>_test` in `CMakeLists.txt` under `BUILD_TESTING` with `add_test(... COMMAND pokox_ui_<name>_test)` and a 15 s timeout.

## 4. Build and test

```
cmake --build build-msvc -j 12 --target pokox_ui_<name>_test
ctest --test-dir build-msvc -R pokox_ui_<name> --output-on-failure
ctest --test-dir build-msvc -j12 --output-on-failure      # full suite
```

Ninja may fail to spawn `cl`; fall back to direct `cl /std:c++20 /EHsc /W4 ...` (see [[Build & Tooling/CMake, MSVC & NMake Builds]]).

## 5. Close the loop

- Update `docs/eng-progress.md` with a dated entry.
- `graphify update .`
- Commit only the owned paths: `git commit -- <paths> -m "..."`.
- Report the exact test counts and any pre-existing failures.

## Working with helpers

- One coder per file set; never two editing the same file. Reviewers are read-only.
- The lead registers targets, builds, runs the suite and integrates findings; helper reports are input, not proof.
- Parallel reviews are useful on: contract vs implementation, error paths, integer/UTF-8 edges, test gaps.

## Related

- [[Architecture/Work Queue, Gates & Status]]
- [[Rules/Testing & Verification Rules]]
- [[Workflows/UI Authoring & Localization]]
