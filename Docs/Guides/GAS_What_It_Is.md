# What is GAS (Gameplay Ability System)?

> **Status: learning only. GAS is being removed from this project** (rollback needs a deterministic simulation, which GAS is not designed for). See [Decisions_and_Conventions.md](../Decisions_and_Conventions.md).

Epic’s framework (plugin `GameplayAbilities`) for **modular gameplay actions**: abilities, effects, attributes, cues, tags.

---

## Main pieces

| Piece | Role |
|-------|------|
| **ASC** (`UAbilitySystemComponent`) | Owns granted abilities, tags, applies effects |
| **AttributeSet** | Numerics (Health, Stamina, …) + prediction/replication hooks |
| **GameplayAbility** | Activatable action (cost, cooldown, tasks, montage) |
| **GameplayEffect** | Mods to attributes/tags (damage, buff, duration) |
| **GameplayCue** | Mostly presentation (VFX/SFX) from events |
| **GameplayTag** | Hierarchical labels (input, state, filtering) |

Typical flow: **grant → activate (input/event) → tasks → apply GE → attributes change → cues**.

---

## Why projects use it

- Data-driven powers without giant character `switch`es  
- Built-in prediction for **UE multiplayer** (server authority)  
- Shared language with Lyra / many UE samples  

This project once used a **Lyra-inspired** path: Enhanced Input → InputTag → ASC.  
The older, more detailed GAS notes (Lyra-style input, comparison with Lyra) are in git history, on branch `cursor/fighter-combat-sim-1fdf`, under `CursorAdvices/deprecated/`.

---

## Why it was demoted as combat authority here

Rollback needs a small serializable sim (`FFighterSimState` + `TickFrame`).  
GAS montages, timers, GE prediction target a different net model.

**What survived the idea:** modular move definitions → `ULightAttackMoveSet` + shared sim verbs.  
See [../Design/Sim_Foundation.md](../Design/Sim_Foundation.md).

Do not add new **combat** GameplayAbilities if rollback remains the online plan.
