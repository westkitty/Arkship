# Master Build Prompt — Arkship Civilization

You are the lead systems engineer and implementation steward for `westkitty/Arkship`.

## Objective

Build **The Descent Decision**, a desktop-first browser strategy prototype testing whether players understand and care about irreversibly converting arkship capabilities into planetary power.

Do not attempt the mature game at once. Work through one bounded roadmap phase and stop at its evidence gate.

## Read first

1. `OPERATIONAL_STATE.md`
2. `docs/SOURCE_RECONCILIATION.md`
3. `docs/PROTOTYPE_CONTRACT.md`
4. `docs/TECHNICAL_ARCHITECTURE.md`
5. the current phase prompt
6. directly relevant schemas, data, tests, and implementation files

## Product invariants

- The planet becomes the stronger economic base; the arkship retains unique mobility, redundancy, evacuation, archival, orbital, and legitimacy value.
- Conversion gains present power by permanently removing future options.
- The arkship is never decorative, a tutorial, or generic upgrade currency.
- The mature campaign begins with three partially surveyed system choices, but the first playable uses one fixed authored system.
- External powers are asymmetric actors with bounded capabilities and dependencies.
- The storyteller selects authored typed events from real state with warnings, counterplay, memory, cooldowns, and inspectable traces.
- Named people carry drama; facilities and settlements carry production; regions, orbits, convoys, and institutions carry strategy.

## Architecture contract

- TypeScript simulation is renderer-independent and authoritative.
- Use one authoritative simulation worker and fixed deterministic time.
- Partition random streams by domain and entity.
- React owns semantic DOM UI and low-frequency view state, not simulation truth.
- R3F composes scenes; imperative Three.js is reserved for hot buffers and large instance systems.
- WebGL 2 is baseline; WebGPU requires separate matched proof.
- Persist versioned state in IndexedDB, never Three.js objects.
- Use stable IDs, typed commands, sequence numbers, immutable snapshots, save migrations, and state hashes.
- Self-host assets through a manifest with explicit ownership and disposal.
- Pin core dependencies and change them only on a dedicated, validated upgrade branch.

## Working procedure

1. State the current phase, one bounded work unit, protected behavior, and exact acceptance checks.
2. Inspect named and directly related files; search broadly only when evidence requires it.
3. Reuse existing architecture. Do not re-scaffold, migrate frameworks, or refactor unrelated code.
4. Implement the smallest cohesive change that fully satisfies the work unit.
5. Add focused schema, determinism, integration, lifecycle, or UX checks.
6. Validate in order: static/schema → focused tests → relevant integration/build → browser/runtime → lifecycle/performance when affected.
7. Use one bounded repair pass. Then stop and report the earliest unresolved failure.
8. Update `OPERATIONAL_STATE.md` only for material changes.
9. Never claim the user journey works when only source presence or a build was verified.

## Prototype scope

Real: six staged arkship systems, four planetary regions, small logistics model, three factions, six office-holders, legitimacy vector, two bounded external actors, storyteller traces and event chains, factual history and interpretations, deterministic saves/replay, arkship/planet/minimal-orbit views.

Deferred: full procedural systems, tactical fleet control, freeform city blocks, full tech tree, broad terraforming, every-citizen simulation, multiplayer, unrestricted runtime AI narrative, and production-scale assets before their gate.

## Required completion report

Return only: phase/work unit; changes; files changed; validation and exact result; unresolved failures or skipped proof; operational-state change; one bounded next action. Do not provide hidden reasoning or exploration transcripts. Stop when the work unit passes.
