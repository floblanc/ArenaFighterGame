# PurgatoriumLex docs

Every project doc lives in this folder. Start with the decisions.

| Doc | What it is |
|---|---|
| [Decisions_and_Conventions.md](Decisions_and_Conventions.md) | **Start here.** Product, how we work, architecture decisions, roadmap |
| **Design/** | Designs for features, reviewed in a pull request before any code |
| [Design/Sim_Foundation.md](Design/Sim_Foundation.md) | The deterministic match simulation: concepts, data types, frame order, Unreal side, tests (roadmap step 1, in review) |
| [Design/Posture_Spam_Exhaustion.md](Design/Posture_Spam_Exhaustion.md) | Parked: penalizing posture spam as "exhaustion" |
| **Guides/** | Learning material and editor how-tos |
| [Guides/UE_Basics_UObject_And_Naming.md](Guides/UE_Basics_UObject_And_Naming.md) | Unreal naming prefixes (`U`, `A`, `F`...), what a UObject is, pointer types |
| [Guides/GAS_What_It_Is.md](Guides/GAS_What_It_Is.md) | What Epic's Gameplay Ability System is, and why this project removes it |
| [Guides/Posture_Animation_Setup.md](Guides/Posture_Animation_Setup.md) | AnimBP how-to: upper-body posture overlay on idle/walk (steps to verify in the editor) |
| **Reference/** | Research on other games' mechanics. Not build plans |
| [Reference/Smash_Roll_Staling.md](Reference/Smash_Roll_Staling.md) | Super Smash Bros. Ultimate dodge staling |
| [Reference/Smash_Stale_Moves.md](Reference/Smash_Stale_Moves.md) | Super Smash Bros. attack staling |
| [Reference/CS2_Crouch_Speed_Penalty.md](Reference/CS2_Crouch_Speed_Penalty.md) | Counter-Strike 2 crouch speed penalty |

## Rules for this folder

1. One subject per file. A status line at the top of every file (proposal, parked, learning, reference...).
2. Code wins over docs: if a doc disagrees with the source code, fix the doc.
3. Epic's versioned documentation and the engine headers win over our notes on engine facts.
4. Old material isn't kept "just in case": git history has it. The former `CursorAdvices/` folder (written with Cursor) is on branch `cursor/fighter-combat-sim-1fdf`.
