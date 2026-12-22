# Город у воды

_Last updated: 2026-12-22 +0300_

## Current project

Read `README.md` first and `CODESTYLE.md` before code changes. Target desktop Electron and Chromium. Use [.codex/active-code-map.md](.codex/active-code-map.md) for active modules, assets and tests. Keep the current game separate from the [archived worker game](deprecated/AGENTS.md). Never make its scenario menu the main entry point.

Define the requested player-visible behavior and verify it in the main game at `/`. The menu, save selection, region tools and city are internal screens of one application. Only diagnostics, tests and reference prototypes may use separate entry points. Keep the source layout independent of the URL structure.

## Prototype parity

The approved procedural city at `/city/?seed=689856` in `e5c87830485f954f710c489d8837efa6b39031fc` is the foundation for player-created regions and multiple cities. Follow the [pinned reference](docs/reference/waterfront/README.md). Change that reference only on an explicit user decision. Never regenerate fixtures to hide a regression.

- Fit parcels to the complete original assemblies. Preserve scale, geometry, proportions, materials, lighting, shadows, plots and surroundings. Never shrink, squash, simplify or remove parts to fit an invented parcel.
- Preserve private, curb and underground parking, real access and ownership. No generic front parking pads.
- Reuse renderers and behavior policies. Keep extraction behavior and geometry unchanged. Use topology adapters. Preserve production, deliveries and purchases in the single regional economy and connect the original port and railway to it.
- For restoration, compare rendered day and night views and behavior with that reference. New-region tests alone cannot prove parity. Diagnose differences, correct the implementation and repeat the same comparison. Missing capabilities remain unfinished.

## Stage delivery

The user requires each completed implementation stage to be visible in the primary game. Follow `docs/superpowers/plans/2026-10-04-prototype-first-region-implementation.md`, especially its stage-delivery section. Develop unaccepted changes in isolation; after the relevant checks pass, publish the completed checkpoint to the main branch and stable primary game URL (currently `http://localhost:5197/`). Do not substitute an old or separate preview for this delivery. This stage-by-stage update is already authorized; do not ask for the same permission again.

Before an update, pause and save the affected active world in its current format, verify persistence, and preserve the original before migration. Do not lose live progress, overwrite unrelated work, or restart the whole desktop app/browser. Verify the published game, report the stage and available features with its URL, and identify any remaining save compatibility limits. A stage is not complete until its checked result is delivered to the primary game.

## Commands and verification

Use Bun. `bun run test` runs Vitest. `bun test` is a different runner. `bun run check` includes formatting, strict typing, the worker, typed ESLint, unit tests and the simulation week. Use `bun run e2e` in Chromium with a separate `E2E_PORT`, optional local `E2E_GPU=1`, and `bun run build` for the production bundle. `bun run dev` starts the game. Keep the primary server independent of temporary tests.

Build `bun run desktop:build` and `bun run desktop:build:test` from the same commit before `bun run desktop:e2e`. Use `SIMCITY_TEST_WINDOW=1` for every agent Electron launch and close only the task's test instance. Keep release debugging restrictions and fuses. Inspect only a disposable test build.

Inspect affected views and successive motion frames. For a moving resident, vehicle or ship, compare the same seed, camera and simulation speed over a matched interval. Check the path through turns and stops. A still verifies placement only. Report the observed interval and any gaps. Keep controls, visible hints and README in sync. Left drag pans, right drag rotates, wheel zooms and a short left click selects a resident, vehicle or building.

## Archived systems and conventions

The separate `deprecated/` scope owns archived checks. Preserve its frozen fixtures. Rust and Bevy are historical under `rust-final`. Use English identifiers, comments and Conventional Commits scoped to a coherent module or integration step. Plans and design prose are Russian.

<!-- shared-instruction-standard:start -->
## Shared agent instructions

`AGENTS.md` and its nested guides own project rules. `CLAUDE.md` only imports `@AGENTS.md`. Keep project skills in `.agents/skills/`. Client folders may contain only operational adapters, with no duplicate rules or skills. Read the relevant shared references, including those under `.codex/`. Use actual client capabilities. A guide grants no additional authority.
<!-- shared-instruction-standard:end -->

Historical notes in `.codex/legacy-memory-index.md` are leads only. Use current project rules first and recheck changing facts.
