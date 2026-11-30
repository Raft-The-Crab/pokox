# Feature & Engine Development

1. Query `graphify query "<topic>"` first (see [[Rules/Graphify & Navigation Rules]]).
2. Read only the relevant files and `PokoX-Obsidian` notes.
3. Load the matching skill from `.mlai/skills/` (`modern-cpp`, `game-engine-dev`, `brainstorming`, `writing-plans`).
4. Build in your NMake tree (`cmake -S . -B .tmp-build/poko -G "NMake Makefiles"`).
5. Verify with tests (`test-driven-development`, `verification-before-completion`).
6. Run `graphify update .` and update [[Workflows/Session Handoff]].

## Related
- [[Home]]
- [[Rules/PokoX Working Agreements]]
- [[Build & Tooling/CMake, MSVC & NMake Builds]]
