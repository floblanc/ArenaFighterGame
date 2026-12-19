# PurgatoriumLex — instructions for Claude

This file sits at the repo root because Claude Code only loads it from here. Everything else is in `Docs/`.

**Read first:** `Docs/Decisions_and_Conventions.md` (decisions, roadmap, working rules). Doc index: `Docs/README.md`.

**Start of every session:** remind Florian of each item under "Waiting on Florian" in that doc, until he has done it. He asked for this explicitly.

## Working rules
- Florian (the owner) reviews everything. Nothing is committed, pushed or merged without his validation. He is learning game development: explain the *why* and the game-dev paradigm behind each change, in detail.
- C++ first. Blueprint only for small wiring, Data Assets and AnimBP.
- Small, reviewable changes: one subject per commit or PR, compiled and tested before the next. Few, meaningful commits.
- Design before code: a design doc in `Docs/Design/`, reviewed in a pull request, then code.
- All docs go in `Docs/`, never elsewhere.

## Accuracy
- Engine version: whatever `PurgatoriumLex.uproject` → `EngineAssociation` says (currently 5.8).
- Engine API and editor claims need a source: Epic's versioned docs or the installed engine headers (`E:\Epic Games\UE_5.8` when running on Florian's PC). Without a source, say "uncertain".
- Editor steps are marked "to verify"; Florian confirms with screenshots.
- The compiler and the automated tests are the ground truth. When running on Florian's PC, build `PurgatoriumLexEditor` and run the tests before asking for review.

## Simulation rules (non-negotiable, see `Docs/Design/Sim_Foundation.md`)
- The simulation never reads Unreal (no actors, world, time, physics, animation). Information flows sim → display only.
- No floats, no pointers, no `TArray`/`TMap` in simulation state. Integer units only.
- `FMatchSim::Advance` is the only code that changes simulation state.

## Git
- Content `.uasset` files are in Git LFS. In cloud sessions they are pointer stubs: never commit them from there.
- Branch naming: `feature/...`, `fix/...`, `docs/...`.
