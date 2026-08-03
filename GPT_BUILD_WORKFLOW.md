# GPT-First Build Workflow

## Repository-first continuity

Use GPT as project orchestrator and implementation assistant, but keep the repository—not chat memory—as the source of authority and continuation.

## One-time setup

1. Connect `westkitty/Arkship` to a ChatGPT Project.
2. Use `MASTER_BUILD_PROMPT.md` as the persistent build contract.
3. Keep `OPERATIONAL_STATE.md` and the prototype contract available in every implementation session.
4. Use one branch and pull request per bounded work unit.
5. Never ask one chat or coding agent to implement several roadmap phases.

## Standard session

1. Name the phase and exact task.
2. Read the master prompt and operational state.
3. Inspect named and directly related files.
4. Implement one cohesive change.
5. Run focused validation and one repair pass at most.
6. Review the diff before merge.
7. Record material decisions, verified behavior, known failures, and next work in operational state.

## Recommended sequence

1. Phase 0: foundation, conversion matrix, factions, regions, event outlines, paper simulation.
2. Phase 1: deterministic headless simulation.
3. Phase 2: storyteller, traces, memory, and authoring tools.
4. Phase 3: Three.js rendering and lifecycle proof.
5. Phase 4: complete `The Descent Decision` representative playable.
6. Only after the evidence gate: procedural three-system campaigns and asymmetric 4X expansion.

## GPT content loop

For event chains, assets, data, UI copy, and tests:

1. Generate against an exact schema and governing source.
2. Validate mechanically.
3. Adversarially review causality, repetition, ambiguity, and scope.
4. Perform one bounded repair.
5. Commit the artifact with validation evidence.

## Do not

- issue one giant “build the whole game” prompt;
- let agents select new frameworks casually;
- permit unbounded repository scans or retry loops;
- create production art before systems gates;
- leave decisions only in chat;
- merge generated code without checking the affected path;
- call a task complete without appropriate runtime or user-path evidence.

The downloadable jumpstart package contains the full canonical report, 45-asset specification and prompt library, source/licensing strategy, complete roadmap, schemas, data, QA, and phase prompts.
