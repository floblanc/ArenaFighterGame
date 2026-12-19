# PurgatoriumLex — Decisions and conventions

This is the reference doc for every session. It is short on purpose. Update it whenever a decision changes.
This repo file is the master copy; the claude.ai project "PurgatoriumLex" keeps a mirror of it.
Last update: 2026-12-19.

## Product
- 1v1 third-person arena fighter, made in Unreal Engine (currently **UE 5.8**, the last major UE5 release; UE6 comes later).
- Directional combat in the style of For Honor, with **6 postures + neutral**: Up, Left, Right, Down, DownLeft, DownRight, Neutral.
  - Posture changes passively with movement while locked on, or actively with a dedicated input (which overrides the passive one).
  - Posture is always visible (upper-body tilt) and drives attacks and defense.
- Plan: local splitscreen 1v1 first, then online with **rollback netcode** (GGPO-style, peer-to-peer).
- Keep the door open for 2v2: no hardcoded "2" or "the opponent" in the simulation.

## How we work
- Florian reviews everything, and nothing is done without his validation. Explain the *why*, not only the *what*, including the game-dev paradigms involved.
- C++ first. Blueprint stays small: data assets, AnimBP, wiring.
- Small, reviewable changes, each compiled and tested before the next. Few, meaningful commits.
- Accuracy: Florian's compiler and automated tests are the ground truth. Engine API claims need a source (versioned Epic docs, or the engine headers when the PC is linked); otherwise say "uncertain". Editor steps are marked "to verify", and Florian confirms with screenshots.
- Repo: github.com/floblanc/ArenaFighterGame. Working branch: `feature/sim-foundation`, based on PR #1. PR #2 is archived as branch `archive/cursor-transcripts`.
- All docs live in `Docs/` (index: [README.md](README.md)). Design docs are reviewed in pull requests before any code.
- Every session starts by reminding Florian of the items in "Waiting on Florian" below, until they're done.

## Waiting on Florian
- **Review PR #3** (simulation foundation design, `Docs/Design/Sim_Foundation.md`): comment, and answer the 8 open questions Q1 to Q8 in Part 7. Opened 2026-12-19.

## Assets (`.uasset`, `.umap`) and backup
- **Git LFS on GitHub is the backup** for Content. GitHub Free quota: 10 GiB LFS storage and 10 GiB download bandwidth per month. Each saved version of a binary counts in full, and a full clone downloads all current LFS files.
- **Only Florian commits Content**, from his PC, in commits of their own (for example `Content: add DA_Fighter_Default`). Claude never commits Content from the cloud, where LFS files are only pointers.
- **Push work in progress often** on a branch: GitHub only protects what's pushed.
- **Set the GitHub LFS budget to $0**, so going over the quota blocks for the month instead of billing. Check usage from time to time.
- Second local backup (external or cloud drive): optional, decided later.
- Known issue: 751 Content files (~1.2 GB) were committed as normal git files before the LFS rule existed. They are fixed in roadmap step 3, and the history is cleaned before merging to `master` (see Roadmap).

## Architecture decisions
1. **Combat authority is a custom deterministic simulation, not GAS.** GAS gets removed completely: the ability system component, the AttributeSet, GA/GE assets, the attribute-based HUD, and the Lyra InputTag layer.
2. **The simulation is per match, not per fighter.** One `MatchState` (frame + array of fighters) and one `Advance(inputs[])`. A World Subsystem owns it and is the only clock, at a fixed 60 Hz. Unreal actors and components only display the state.
3. **Movement lives in the simulation and is written by us**: walk, run, orbit around the locked target, facing. No Character Movement or Mover as authority. Capsule and mesh are display only.
4. **No floats in the simulation.** Integers with units: positions and speeds in mm and mm/frame (`int32`); angles in 65,536 units per turn, with sin/cos lookup tables; squared distances in `int64`; integer square root when needed. Floats exist only in display code. (The design doc proposes µm instead of mm, question Q1.)
5. **Input** is sampled once per frame into a compact struct: a bitfield of held buttons plus quantized `int8` directions. It is stored in a history buffer. The simulation derives "pressed this frame" by comparing with the previous frame. The input buffer lives inside the simulation.
6. **Moves are data.** One shared verb (for example a light attack); each fighter has its own move data, with one row per posture (frames, damage, hitboxes, montage). Data Assets are copied into plain read-only tables at match start.
7. **Frame data uses the standard vocabulary**: startup, active and recovery frames. Hit detection uses hitboxes and hurtboxes defined per frame in move data, tested in the simulation. It never comes from physics traces or animated bones.
8. **Posture:** the simulation owns it, and the AnimBP reads a mirror. An attack freezes the posture at the moment of the press.
9. **Display is a function of state.** Animation is computed from "move X, local frame N", which keeps it safe under rollback. Events are only for sound and VFX, and they are filtered for duplicates.
10. **One `Fighter` class** for both sides, controlled by a local player, a remote player or AI.
11. **Determinism is tested from the start:** the same input file played twice must give the same state hash.

## Roadmap
0. Housekeeping (done 2026-12-19).
1. Short design doc for the simulation foundation, validated by Florian: [Design/Sim_Foundation.md](Design/Sim_Foundation.md) (in review).
2. Foundation: integer math, input and history, match simulation and subsystem, posture and light attack moved over, components reduced to display, determinism test.
3. Cleanup: remove GAS, the dead character code (roll, tech, buffer, charge) and the template assets; one `Fighter` class.
   - Content: Florian deletes unused content in the editor (StarterContent, templates, tutorial, duplicated mannequin folders), then runs `git add --renormalize .` on his PC to move the remaining assets into LFS.
   - Then, before merging to `master`: merge the work, delete the old branches, clean the history with `git lfs migrate` (rewrites history, needs a force-push, run on Florian's PC with exact steps from Claude).
4. Movement in the simulation.
5. Vertical slice: hitboxes and hurtboxes, hit and block matched by posture, hitstun.
6. Local splitscreen 1v1.
7. Rollback: save/load ring buffer and a forced-rollback test, then a GGPO or custom session.

**Feature freeze:** no roll, tech, staling, grab or exhaustion work before step 5 works. Their designs are kept in the docs.

## Parked design ideas
- Posture spam penalty modeled as "exhaustion": slower movement, slower posture changes and attack startup, with clear visuals ([Design/Posture_Spam_Exhaustion.md](Design/Posture_Spam_Exhaustion.md)).
- Roll staling and attack staling inspired by Smash Bros, and tech on ground and walls ([Reference/](Reference/)).
- Pending posture change: retarget it to the latest input instead of dropping that input (design doc question Q3).
- Grabs.
