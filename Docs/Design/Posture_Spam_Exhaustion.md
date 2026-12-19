# Posture spam / exhaustion (design — not implemented)

> **Status: parked design, not implemented.** Feature freeze until the vertical slice (hit, block, hitstun) works. See [Decisions_and_Conventions.md](../Decisions_and_Conventions.md).
> When we build it, everything will be in integer frames inside the simulation (no float penalties).

Future anti-spam for rapid posture flicking. Parked so the vertical slice stays first.

---

## Problem

If posture changes are free and instant (or only lightly delayed), rolling the direction input makes the fighter **unreadable** on purpose — best mix-up tool with no cost.

Goal: punish **spam**, not honest stance changes.

---

## Preferred direction: “exhaustion / slow-mo” mix

Combine ideas rather than only classic move-staling floats:

| Layer | Effect when spamming posture changes |
|-------|--------------------------------------|
| **Locomotion** | Lower move speed while changing / while exhausted |
| **Posture** | Extra delay / longer `PostureChanging` (frame ints, not float mystery) |
| **Offense / defense** | Longer startup (and maybe recovery) on attacks / guard while exhausted |
| **Presentation** | Clear visual (desat, slower anim rate, VFX) so the player *feels* the tax |

Read as: the fighter is **winded**, not “secret frame math happened.”

Scaling schedule still fits: first changes cheap, repeated changes in a short window stack exhaustion; idle clears it over N frames.

---

## What not to do first

- Don’t invent a complex float staling curve before hitboxes exist.  
- Don’t hard-lockout so hard that one mis-flick ruins a round (tune later).  

---

## See also

- [Sim_Foundation.md](Sim_Foundation.md) (posture in the simulation)
