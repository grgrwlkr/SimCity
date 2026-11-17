# Active code map

Paths below describe the current game source structure; verify the owning code when changing behavior. The pinned prototype and delivery contract remain in AGENTS.md.

- `packages/app/index.html` and its entry script: the unified main game and its internal menu at `/`.
- `packages/app/src/game/`: the root shell, player-authored region document/editor, native-world compiler, save catalogue and supported legacy import. `city/runtime.ts` runs the same original game at root and reference entries. `region/` retains pure geography, topology, civic views and legacy validation/storage; replaced controllers and renderers are archived separately in `deprecated/regional/`.
- `packages/app/city/index.html` and `packages/app/src/city/`: the reference city prototype and shared assets. `runtime.ts` owns the shared camera and controls; `main.ts` is the reference bootstrap; `model.ts` creates the scene; `generator.ts` creates seeded layouts.
- `primitives.ts`, `assetKits.ts`, `assetParts.ts`, `buildingModules.ts`: shared geometry, palette and modular assets. The scene uses Y-up and `WebGLRenderer`.
- `trafficRoutes.ts`, `trafficFlow.ts`, `harbor.ts`, `harborView.ts`: lane traffic, cargo transfers, ships, cranes and trucks.
- `construction.ts`, `constructionSite.ts`: bottom-up building reveal, animated cranes and temporary fenced sites. Completed buildings retain their original geometry.
- `packages/app/src/city/life/`: the single active native worker simulation, residents, families, parking, snapshots and their views. Shared protocol types live in `protocol.ts` and `types.ts`.
- `packages/desktop/`: the Electron shell, packaging and local save-file infrastructure. The old simulation is not started by the current app.
- `packages/app/test/`, `packages/desktop/test/`, `e2e/`: active checks. Archive checks run separately from `deprecated/`.
