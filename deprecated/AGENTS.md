# Archived SimCity worker game

This folder preserves the earlier TypeScript worker simulation, Three.js renderer and React HUD. For the current game return to [the root guide](../AGENTS.md). Verify an archive request here in isolation. Never use the live game, its server or a player's save as an archive fixture.

## Choose the target

Read [the archive README](README.md) and the [port contract](../docs/plans/2026-09-11-ts-threejs-migration-plan.md) before port work. Check the relevant [worker reference](worker-reference.md) for package ownership, simulation order, deterministic fingerprints, traffic, snapshots, debugging and measurements. Keep `regional/` tests separate. For an explicitly requested live archive experiment use [simcity-live](.agents/skills/simcity-live/SKILL.md).

## Checks

Use the shared dependencies installed from the repository root. From `deprecated/`, run `bun run typecheck`, `bun run lint`, `bun run test` (Vitest) and `bun run e2e` for an archive stage, plus its plan-specific gates. Inspect the changed behavior in headless Chromium. Use an unused `E2E_PORT` and preserve other servers. `bun run bench` and `tools/metropolis-day.ts` cover performance and simulation time. Check the actual measurements before recording «Сделано / Отклонения / Замеры» in the relevant stage plan.

No desktop package or desktop scripts ship in this archive. Historic Electron commands are background only. The release must not expose `window.__sim`. Preserve the `SIMCITY_TEST_WINDOW=1` rule for agent launches in the active desktop project. Rust and Bevy remain history under `rust-final`. The previous Rust implementation is a reference for intentional port choices, not a new build target.

### Правила порта

- **Rust в дереве нет.** Фикстуры `packages/sim/test/fixtures/*.json`, данные тестового города `packages/sim/src/scenarios/testCity.json` (маршрутные пины — `packages/sim/test/fixtures/road-routes.json`) и `e2e/fixtures/debug-layout.json` заморожены; их генераторы `tools/rand-vectors` (Rust) и `tools/rust-layout.ts` (против живой Rust-игры) остались только в истории и не восстанавливаются.
- **bun и проверки только в Chromium** — проектное требование для этой Electron/Chromium-оболочки. Местное: десктоп-оболочка — Electron, тот же Chromium, поэтому отдельного прогона в Safari нет и у собранного приложения.
- WASM не предлагается до профиля с недостачей и не пишется без «да» пользователя на конкретный участок.
- В `packages/sim` ESLint запрещает `Math.random`, `Date`, `performance`, `window`, таймеры, float-функции `Math.*` (`sin`, `sqrt`, `pow`…), импорт `three`/`react`/`zustand`, `TODO`/`FIXME`, `unimplemented` и `any`: состояние сходится между движками JS.
- Портированный Rust-тест сохраняет имя в camelCase и ссылку на исходный файл в `rust-final`. Изменение ожидаемого значения пина — отдельный коммит с обоснованием и запись в `docs/oracle-deviations.md`.

## Conventions

- **Git**: сообщения коммитов — английский, Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`), коммит на модуль.
- Планы и спеки — по-русски, идентификаторы и пути английские.
- README hotkeys актуальны по коду — при изменении биндов синхронизировать `README.md`.
