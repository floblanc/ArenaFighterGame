# Simulation foundation: design

> **Status: proposal, waiting for Florian's review.** No code is written for this yet.
> Roadmap step 1. It describes what step 2 ("Foundation") will build.
> Decisions it relies on: [Decisions_and_Conventions.md](../Decisions_and_Conventions.md).

This doc does two jobs:

1. **Teach** the game-development ideas behind the design (part 1), so you can judge the design rather than take it on trust.
2. **Specify** what we will build (parts 2 to 6), precisely enough that you can say "yes", "no" or "change this" on each point.

Part 7 lists the open questions that need your answer. Code shown here is **illustrative**: it shows shapes and intent. The real code arrives in step 2, in small reviewable pieces.

---

## Contents

- [Part 1: Concepts](#part-1-concepts)
  - [1.1 Frames, ticks and the game loop](#11-frames-ticks-and-the-game-loop)
  - [1.2 Fixed timestep](#12-fixed-timestep)
  - [1.3 Simulation vs display](#13-simulation-vs-display)
  - [1.4 Determinism](#14-determinism)
  - [1.5 Rollback in one page](#15-rollback-in-one-page)
  - [1.6 Data-oriented state](#16-data-oriented-state)
  - [1.7 Integer units instead of floats](#17-integer-units-instead-of-floats)
- [Part 2: Architecture overview](#part-2-architecture-overview)
- [Part 3: Data types](#part-3-data-types)
- [Part 4: One simulation frame, step by step](#part-4-one-simulation-frame-step-by-step)
- [Part 5: The Unreal side](#part-5-the-unreal-side)
- [Part 6: Tests](#part-6-tests)
- [Part 7: Open questions for Florian](#part-7-open-questions-for-florian)
- [Part 8: What happens to the PR #1 code](#part-8-what-happens-to-the-pr-1-code)
- [Part 9: Out of scope for step 2](#part-9-out-of-scope-for-step-2)
- [Glossary](#glossary)
- [Further reading](#further-reading)

---

## Part 1: Concepts

### 1.1 Frames, ticks and the game loop

Every game runs a loop that repeats as fast as it can:

```
while (running)
{
    read devices (keyboard, gamepad)
    update the game world (move things, resolve hits...)
    render the image
}
```

One pass through this loop is a **frame**. In Unreal, the "update" part is **Tick**: every actor and component that wants it gets a `Tick(float DeltaTime)` call, where `DeltaTime` is the real time since the last frame (for example 0.0166 s at 60 fps, or 0.0069 s at 144 fps).

The default Unreal approach is to scale everything by `DeltaTime`: `Position += Speed * DeltaTime`. That keeps speed constant whatever the frame rate. It is fine for most games. It is **not** fine for a fighting game, for two reasons:

- **Fighting games are counted in frames.** A jab has "5 frames of startup". A punish window is "3 frames". Designers, players and balance all talk in whole frames at a fixed rate (almost always 60 per second). With a variable `DeltaTime`, "5 frames" means a different real duration on a 60 Hz and a 144 Hz screen.
- **Rollback needs to replay frames exactly** (see 1.5). If one machine runs 2.3 updates for a given moment and the other runs 2.4, they can never agree.

### 1.2 Fixed timestep

The standard solution is to **decouple the simulation rate from the render rate**. The game logic advances in fixed steps of exactly 1/60 s, no matter how fast the screen refreshes. This pattern is known as "fix your timestep" (see [Further reading](#further-reading)).

The mechanism is an **accumulator**:

```cpp
// Called once per rendered frame with the real elapsed time.
void Tick(float DeltaTime)
{
    Accumulator += DeltaTime;                 // bank the real time that passed
    while (Accumulator >= 1.0f / 60.0f)       // spend it in fixed 1/60 s chunks
    {
        AdvanceOneSimFrame();                 // always the same step size
        Accumulator -= 1.0f / 60.0f;
    }
    // Leftover time stays in the bank for the next render frame.
}
```

What this gives:

- At 144 fps, most render frames run **0** simulation steps and some run **1**.
- At 30 fps, every render frame runs **2** simulation steps.
- The simulation itself never sees `DeltaTime`. It only knows "one more frame happened".

Note that the accumulator uses a float, and that's fine: it lives **outside** the simulation. It only decides *how many* steps to run, and each step is identical on every machine. In online play, the rollback session will take over this decision (it decides which frame to simulate next), and the accumulator remains only for local play.

**Safety cap (the "spiral of death").** If the game freezes for 2 seconds (a hitch, a breakpoint), the accumulator holds 120 frames. Running them all at once can take so long that the next frame is even later. So we cap the number of steps per render frame (PR #1 already does this), and drop the excess time.

**Known limitation: display stutter.** At a render rate that isn't a multiple of 60 (for example 144 Hz), some render frames show a new simulation state and some don't, which can look slightly uneven. The fix is **interpolation**: display a blend between the last two simulation states. We don't need it now. It can be added later in display code only, without touching the simulation.

### 1.3 Simulation vs display

This is the most important idea in the whole design. It is the same idea as model/view separation in other software.

| | Simulation ("sim") | Display ("presentation", "view") |
|---|---|---|
| Question it answers | What is true in the game? | What does the player see and hear? |
| Examples | Position, posture, attack phase, health, hitstun | Mesh, animation, camera, VFX, sounds, HUD |
| Who changes it | Only `Advance(inputs)` | Unreal actors and components, every render frame |
| Determinism required | **Yes** | No |
| Saved and restored by rollback | **Yes** | No: it simply redraws from the restored state |
| Can read the other side | **Never** reads display | Reads the sim state freely |

**The one rule:** information flows **one way**, sim → display. The simulation never asks Unreal anything (no `GetActorLocation`, no animation time, no physics trace, no `GetWorld()->GetTimeSeconds()`). If the simulation needs information from the local machine, it **must arrive through the input** (see 3.1 for the camera example).

Why so strict? Because anything the simulation reads from Unreal is something rollback cannot replay. During a rollback, the simulation re-runs past frames in a few microseconds, while Unreal's world stays in the present. Reading the present while simulating the past gives wrong answers, and the two machines diverge.

In PR #1 this split already exists in spirit (`FFighterCombatSim` vs the component), but it leaks: position, facing and lock-on live in Unreal (Character Movement, camera component), and animation montages are triggered by events. This design closes those leaks.

### 1.4 Determinism

A simulation is **deterministic** when the same starting state plus the same inputs always produce exactly the same result, bit for bit, on every machine, every time.

Rollback depends on it completely: each player's machine only exchanges *inputs*, never the state. Each machine computes the state on its own. If the computations differ by even one bit, the two games **desync**: one player sees a hit, the other sees a miss, and the difference grows from there.

Common sources of non-determinism, and our rule for each:

| Source | Why it breaks determinism | Our rule |
|---|---|---|
| Floating-point math | Results can differ between compilers, CPU instruction sets, optimization flags and platforms | No floats in the simulation (1.7) |
| Real time (`FDateTime::Now`, `GetTimeSeconds`, `DeltaTime`) | Different on every machine | Time is the frame number, nothing else |
| Random numbers (`FMath::Rand`) | Global state, platform implementation | Our own seeded generator, stored in the state if we ever need randomness |
| Iterating a hash map or set (`TMap`, `TSet`) | Order can depend on memory addresses | No maps in the state. Fixed arrays, iterated by index |
| Pointers and memory addresses | Different on every machine and every run | No pointers in the state. Refer to things by index |
| Uninitialized memory | Contains leftover garbage | Every field has a default value |
| Unreal physics, Character Movement, animation time | Variable step, float math, outside our control | Not used by the simulation |
| Update order (who goes first) | Unreal actor tick order isn't guaranteed | The simulation updates fighters in index order, and resolves interactions in two phases (Part 4) |
| Multithreading | Order of execution varies | The simulation runs on one thread |

### 1.5 Rollback in one page

**The problem.** Over the internet, the opponent's input for frame 100 might arrive 5 frames late. Classic "delay-based" netcode waits for it, so the game stutters or adds input lag for both players.

**The rollback idea:**

1. **Don't wait. Predict.** At frame 100, the remote input hasn't arrived, so we guess it. The usual guess is "same as their last known input", which is right most of the time because humans hold buttons for many frames.
2. **Save state every frame.** Keep a copy of the full game state for each of the last N frames (a ring buffer).
3. **When the real input arrives and the guess was wrong:** load the state saved at frame 100, then re-run frames 100 to 105 instantly with the corrected input. This is **resimulation**. Then display the corrected frame 105.
4. If the guess was right, nothing happens.

The player sees their own actions with no delay. When a correction happens, the opponent's character "snaps" slightly. Small rollbacks (1 to 3 frames) are almost invisible, especially when animations hide them.

**What this demands from our code:**

- `Advance(state, inputs)` must be a **pure function**: it depends only on its arguments. It's the only way resimulating gives the same answer as the first run.
- The state must be **cheap to copy**: we save it every frame. Plain structs with no pointers, copied in one go.
- `Advance` must be **fast**: in the worst case, we resimulate about 8 frames inside one 16 ms render frame. That's why the GDC talk about Mortal Kombat is called "8 frames in 16 ms". Our simulation will cost microseconds per frame, far below that budget, as long as it stays small and avoids engine calls.
- Display must be able to **jump to any state** (1.3): after a rollback, the opponent's animation must show "attack, local frame 7" even though it was showing "idle" a moment ago.

**Input delay.** A small fixed delay can be combined with rollback: local inputs are applied 1 or 2 frames later, which reduces how far back rollbacks go. It's a tuning setting of the online session, not a design change, so we just leave room for it in the input history (3.5).

**GGPO** is an open-source library (MIT licence) that implements exactly this session logic: exchanging inputs, predicting, deciding when to roll back. It calls *our* functions to save, load and advance the state. Part of this doc is about making those three functions possible.

### 1.6 Data-oriented state

Object-oriented code tends to spread state across many objects that point at each other. For rollback we want the opposite: **all the state of the match in one plain block of memory**.

- **"Plain" means trivially copyable:** no pointers, no `TArray` or `FString` (they hold pointers to heap memory, so copying the struct doesn't copy the data they own), no virtual functions. Only numbers, enums, and fixed-size arrays of those. Saving the state is then one copy of a few hundred bytes.
- **References by index, not by pointer:** "fighter 1 is locked on fighter 0" is stored as `LockTarget = 0`, not as a pointer to an actor.
- **Derive instead of storing when possible:** for example, the attack phase (startup, active or recovery) can be computed from "frames since the attack started" plus the move data. Storing less means fewer things that can get out of sync.
- **Separate state from configuration:** values that change during a fight (posture, health) are **state**. Values that never change during a fight (posture delay, frame data, damage) are **data**: loaded once at match start, read-only, and *not* part of what rollback saves. PR #1 mixes both in `FFighterSimState`, and this design splits them.

In C++ terms you'll recognise this as C-style structs plus free functions. That's not a step backwards: it's the standard approach for deterministic game cores, and it maps directly onto your C experience.

### 1.7 Integer units instead of floats

Floats are approximate, and the approximation can differ between machines. Integers are exact: `3 + 4` is `7` everywhere. So the simulation uses integers with a chosen unit, the way money is often stored as integer cents instead of float euros.

| Quantity | Unit (proposal) | Type | Range / precision |
|---|---|---|---|
| Position | **micrometer** (µm, 1/1000 mm) | `int32` | ±2,147 m, more than any arena |
| Speed | µm per frame | `int32` | Walking at 4 m/s = 66,667 µm/frame |
| Angle (facing, directions) | 65,536 units = one full turn | `uint16` | ~0.0055° per unit |
| Time | frames (1/60 s) | `int32` | ~1 year of continuous play |
| Health, damage | points | `int32` | exact |
| Stick direction | -127..127 per axis | `int8` | 255 steps, more than a stick's real precision |

**Why micrometers and not millimeters?** The decision doc says mm. With mm, the smallest speed is 1 mm/frame = 6 cm/s, too coarse for smooth acceleration (speeding up by 0.3 mm/frame each frame is impossible). With µm the precision problem disappears, and `int32` still covers ±2 km. **This changes an earlier decision, so it's open question Q1.**

**The angle trick.** With 65,536 units per turn stored in a `uint16`, overflow does the right thing for free: `65,535 + 1` wraps to `0`, which is exactly what an angle does after a full turn. No `if (angle >= 360) angle -= 360`.

**Multiplication needs care.** `Speed * Cosine` can overflow `int32`, so intermediate results use `int64`, then shift back down. The math helpers do this once, correctly, so gameplay code never has to think about it.

**Sine, cosine and atan2 come from lookup tables (LUTs)**: precomputed arrays of integers. One important detail:

> The tables must be **written in the source code as constants**, generated once by a script and committed to git. They must not be computed with `sin()` at startup. Two machines computing `sin()` at startup could disagree in the last bit, which is exactly the problem we're avoiding.

**Square roots** use an exact integer algorithm. Most of the time we don't even need them: to check "is A within 2 m of B", compare squared distances (`dx*dx + dy*dy <= 2000000²`, computed in `int64`). The arena's size keeps this safe: across a 100 m arena, `dx` is at most 10⁸ µm, and its square (10¹⁶) fits easily in `int64` (max ~9.2 × 10¹⁸). The simulation will clamp positions to the arena bounds, so this can't overflow.

**Where floats are still allowed:** everywhere outside the simulation: converting a position to an `FVector` for the mesh (Unreal works in centimeters, so `µm / 10000`), the camera, animations, UI. Those don't need to be deterministic.

---

## Part 2: Architecture overview

```
┌─────────────────────────── Unreal world (display) ─────────────────────────────┐
│                                                                                │
│  PlayerController ──► UFighterInputReader ──┐                                  │
│   (Enhanced Input)    latches device values │ samples one FSimInput per        │
│                                             │ fighter per sim frame            │
│                                             ▼                                  │
│                              ┌───── UMatchSubsystem (UTickableWorldSubsystem) ─┐
│                              │  - the only clock (fixed 60 Hz accumulator)     │
│                              │  - owns FMatchState, FMatchData, input history  │
│                              │  - calls FMatchSim::Advance once per sim frame  │
│                              │  - then pushes the new state to the views       │
│                              └───────────────┬─────────────────────────────────┘
│                                              │ ApplyState(fighter i)           │
│                                              ▼                                 │
│  AFighter actor ── UFighterViewComponent: posture for AnimBP, montage position,│
│                    transform (from step 4), lock-on info for the camera        │
│                                                                                │
└────────────────────────────────────────────────────────────────────────────────┘
                     │ includes, one way only
                     ▼
┌──────────── Simulation (pure C++, no UObject, no engine calls) ────────────────┐
│  SimMath    integer units, sin/cos/atan2 tables, integer sqrt                   │
│  SimInput   FSimInput (8 bytes per fighter per frame)                           │
│  SimState   FMatchState, FFighterState                                          │
│  SimData    FMatchData, FFighterData, FMoveData (read-only during a match)      │
│  MatchSim   FMatchSim::Advance(State, Inputs, Data)    ← the only mutation      │
│  SimHash    HashState(State) for tests and desync detection                     │
└────────────────────────────────────────────────────────────────────────────────┘
```

**Why a World Subsystem owns the match.** A subsystem is an object Unreal creates automatically, one per world (each level / PIE session gets its own), with no need to place anything in the level. `UTickableWorldSubsystem` adds a `Tick` function. It's the natural "match manager": it outlives individual fighters, there's exactly one per world, and it isn't tied to either player. In PR #1, each fighter's component ran its own clock, which is why two fighters could drift apart.

**Why the subsystem pushes state to views** (instead of views reading in their own Tick): Unreal doesn't guarantee the order in which actors and subsystems tick. If a view ticked before the subsystem, it would display last frame's state. Pushing right after `Advance` removes the question entirely.

**Proposal: put the simulation in its own C++ module** (open question Q2). An Unreal project is made of *modules*. Each module declares which other modules it may use, in its `.Build.cs` file. If `PurgatoriumLexSim` declares only `Core` (basic types and containers), then any `#include` of an actor, component or world in simulation code **fails to compile**. The compiler enforces the "sim never reads display" rule for us, permanently. The cost is a second `.Build.cs` and one line in the `.uproject`.

Proposed folders:

```
Source/
  PurgatoriumLexSim/          ← new module, depends on Core only
    Public/   SimMath.h  SimInput.h  SimState.h  SimData.h  MatchSim.h  SimHash.h
    Private/  SimMath.cpp (incl. generated tables)  MatchSim.cpp  SimHash.cpp
    Tests/    SimMathTests.cpp  SimDeterminismTests.cpp
  PurgatoriumLex/             ← existing game module, depends on PurgatoriumLexSim
    Match/    MatchSubsystem  FighterInputReader  FighterViewComponent  FighterDataAsset
```

---

## Part 3: Data types

### 3.1 Input: `FSimInput`

What one player does during one simulation frame. 8 bytes.

```cpp
struct FSimInput
{
    uint16 Buttons   = 0;   // bitfield of held buttons, see ESimButton
    int8   MoveX     = 0;   // movement stick or WASD, -127..127 (right = +)
    int8   MoveY     = 0;   //                          (forward = +)
    int8   PostureX  = 0;   // dedicated posture stick, -127..127 (0,0 = not used)
    int8   PostureY  = 0;
    uint16 CameraYaw = 0;   // camera heading, 65,536 units per turn
};

namespace ESimButton
{
    constexpr uint16 LightAttack = 1 << 0;
    constexpr uint16 LockOn      = 1 << 1;   // toggles lock-on on press
    constexpr uint16 Run         = 1 << 2;
    // Guard, HeavyAttack, etc. added when their features are built.
}
```

Design points:

- **Held state, not events.** The input says "LightAttack is held this frame". The simulation computes "pressed this frame" itself by comparing with the previous frame's buttons, which it keeps in the fighter state (`PrevButtons`):
  ```cpp
  const uint16 Pressed = Input.Buttons & ~Fighter.PrevButtons;  // was up, now down
  ```
  This removes the "sticky flags" bug class from PR #1: nothing is written once and forgotten. Each frame's input is complete on its own.
- **Quick taps aren't lost.** A press and release within the same 16 ms would be invisible if we only sampled "is it held right now". The input reader on the Unreal side remembers "was pressed at some point since the last sample" and reports the button as held for that one sample.
- **Quantized.** Sticks report floats; the input reader converts them to `int8` (after the deadzone). The quantized value is what the simulation uses, what goes into the history, and later what goes over the network: 8 bytes per frame per player.
- **Why `CameraYaw` is in the input.** When not locked on, "push forward" means "move where the camera looks", and the camera only exists on the local machine. The rule from 1.3 applies: anything the simulation needs from the local machine travels in the input. The remote machine then knows exactly what direction "forward" meant for you. When locked on, movement is relative to the target, so the simulation ignores `CameraYaw`.
- **Posture input is relative to the player's view**, not to the world: posture stick up always means posture Up.

### 3.2 Fighter state: `FFighterState`

Everything about one fighter that changes during a fight and must be restored by rollback.

```cpp
struct FFighterState
{
    // Body (positions used from step 4; spawn values until then)
    FSimVec3 Position;            // µm, int32 x/y/z
    FSimVec3 Velocity;            // µm per frame
    uint16   Facing        = 0;   // angle units

    // Lock-on
    int8     LockTarget    = -1;  // index of the locked fighter, -1 = none

    // Input memory
    uint16   PrevButtons   = 0;   // for edge detection
    int32    LastLightAttackPressFrame = -1000;  // for the input buffer

    // Posture
    EPosture Posture        = EPosture::E_Neutral;
    EPosture PendingPosture = EPosture::E_Neutral;
    int32    PostureChangeStartFrame = -1;       // -1 = no change pending

    // Current action
    ESimAction Action      = ESimAction::None;   // None, LightAttack (later: Guard, Heavy...)
    EPosture   ActionPosture = EPosture::E_Neutral;  // posture frozen at press
    int32      ActionFrame = 0;                  // frames since the action started

    // Combat (used from step 5)
    int32    Health        = 0;
    int32    StunFrames    = 0;
    uint32   Flags         = 0;                  // named bits, e.g. Invulnerable
};
```

What's **not** in it, on purpose:

- **Attack phase.** Derived: `if ActionFrame < Startup → Startup; else if < Startup + Active → Active; ...`. A helper function `GetPhase(Fighter, Data)` computes it.
- **Posture delay, frame data, damage values, buffer window.** That's configuration: it lives in `FFighterData`.
- **Stale penalty.** Removed until the exhaustion design is built ([Posture_Spam_Exhaustion.md](Posture_Spam_Exhaustion.md)).
- **Anything about meshes, montages, camera.** Display only.

`EPosture` keeps its current values and `UMETA` display names, so the AnimBP and the editor labels stay the same.

### 3.3 Match state: `FMatchState`

```cpp
constexpr int32 MaxFighters = 4;   // 2v2-ready; 1v1 uses 2 slots (Q6)

struct FMatchState
{
    int32         Frame       = 0;
    uint8         NumFighters = 0;
    FFighterState Fighters[MaxFighters];
};

static_assert(std::is_trivially_copyable_v<FMatchState>, "Match state must be a plain copyable block");
```

The `static_assert` is a compile-time guarantee: if someone later adds a `TArray` or a pointer to the state, the build fails with that message instead of rollback silently breaking months later.

Saving for rollback is then just `Saved[Frame % N] = State;`.

### 3.4 Read-only data: `FMatchData`, `FFighterData`, `FMoveData`

```cpp
struct FMoveData
{
    int32 StartupFrames  = 8;
    int32 ActiveFrames   = 3;
    int32 RecoveryFrames = 12;
    int32 Damage         = 10;
    // Hitboxes added in step 5.
};

struct FFighterData
{
    FMoveData LightAttack[7];          // one per EPosture value
    int32 PostureChangeDelayFrames = 3;
    int32 InputBufferFrames        = 6;
    int32 MaxHealth                = 1000;
    // Movement speeds added in step 4.
};

struct FMatchData
{
    FFighterData Fighters[MaxFighters];
};
```

**Where it comes from.** Designers edit a **Data Asset** in the editor: `UFighterDataAsset`, a `UPrimaryDataAsset` with readable fields (one row per posture, plus montages for display). At match start, the subsystem **copies** the numbers into `FFighterData`. This is "baking". From then on, the simulation reads plain C++ data only. It never touches a UObject, and nobody can change a value mid-match (which would desync).

The montages stay in the Data Asset and are used only by the view component.

### 3.5 Input history

A ring buffer of the last 256 frames (about 4 seconds) of `FSimInput` for every fighter:

- **Now:** debugging ("what did P2 press at frame 812?") and the determinism tests.
- **Later:** rollback (resimulate from saved inputs), input delay (apply local input N frames later), and replay files (save the inputs of a whole match: a few kilobytes per minute).

---

## Part 4: One simulation frame, step by step

`FMatchSim::Advance(FMatchState& State, const FSimInput Inputs[MaxFighters], const FMatchData& Data)`

```
Advance:
  1. State.Frame += 1
  2. For each fighter i, in index order (0, 1, ...):
       a. Input bookkeeping
            Pressed = Input.Buttons & ~PrevButtons
            if LightAttack pressed: LastLightAttackPressFrame = Frame
       b. Lock-on
            if LockOn pressed: toggle LockTarget (pick a target, see Q4)
       c. Posture
            apply a pending change whose delay has elapsed
            compute the wanted posture:
              - posture stick used           → posture from that direction
              - else locked on and moving    → posture from movement direction
              - else no direction            → Neutral
            if wanted != current: start (or retarget, see Q3) a delayed change
       d. Action
            if an action is running: ActionFrame += 1, end it after its total frames
            if idle and a LightAttack press is still in the buffer window:
                start LightAttack, freeze ActionPosture = Posture, clear the buffer
       e. Movement                                        (step 4)
       f. PrevButtons = Input.Buttons
  3. Interactions, in two phases                          (step 5)
       detect: test every active hitbox against every hurtbox, collect results
       apply:  apply all collected hits at once (damage, stun)
```

**Why the order inside a fighter matters.** Posture (c) runs before action (d), so an attack pressed on the same frame a posture change completes uses the new posture. If the change is still pending, the attack uses the current posture. Both are deterministic. We can swap them if you prefer the other feel.

**Why two-phase interactions.** If we applied fighter 0's hit immediately and then checked fighter 1, fighter 1 might be "already stunned" and lose an attack that, in fact, landed on the same frame. Detecting everything first and applying afterwards makes simultaneous hits trade fairly, and the result never depends on who has index 0.

**Input buffer.** Fighting games accept a press slightly before the action becomes possible (for example during the last frames of recovery). We store the frame of the last press; when the fighter becomes free, a press within the last `InputBufferFrames` frames still triggers the attack. Being frame-numbered and inside the state, it's deterministic and rollback-safe for free. It replaces the GAS-era client-side buffer.

**Posture from direction, without floats.** PR #1 computes the angle with `atan2` in floats, then uses your readable range checks (56..125 = Up, etc.). We keep **the same readable range checks**: an integer `atan2` (from a table) gives the angle in angle units, converted to whole degrees (`Deg = Angle * 360 / 65536`), and the `IsAngleInRange` chain stays exactly as you approved it.

---

## Part 5: The Unreal side

### 5.1 `UMatchSubsystem`

A `UTickableWorldSubsystem`. Responsibilities, in order, each render frame:

1. **Match setup (once):** fighters register themselves on `BeginPlay`. When the expected number is present, the subsystem bakes the Data Assets into `FMatchData`, fills the initial `FMatchState` (spawn positions, health), and starts the clock.
2. **Clock:** the accumulator from 1.2, with the catch-up cap.
3. **For each simulation step:** ask each fighter's input source for an `FSimInput` (a fighter with no controller gets an empty input); store the inputs in the history; call `FMatchSim::Advance`.
4. **After the steps:** push each fighter's state to its view component.

It holds no gameplay rules. If gameplay `if`s start appearing in the subsystem, they belong in `MatchSim`.

### 5.2 `UFighterInputReader`

Lives on the controller side. Receives Enhanced Input events (the existing Input Actions and mapping contexts stay), keeps the latest stick values and the "pressed since last sample" latches, and produces one quantized `FSimInput` when the subsystem asks. Splitscreen (step 6) is then just two local controllers, each with its own reader. Later, a remote player's inputs come from the network instead, and the simulation can't tell the difference.

### 5.3 `UFighterViewComponent`

Receives `ApplyState` and turns sim state into what's on screen:

- **Posture:** exposes the current posture as a Blueprint-readable property, so `ABP_Posture` keeps its blending logic and only changes where it reads from.
- **Attack animation, rollback-safe:** the montage position is computed from the state, not triggered by an event.
  ```
  expected position = ActionFrame / 60 seconds
  if the action changed (or just started): play the move's montage at that position
  else if the montage drifted by more than one frame: set its position
  ```
  After a rollback, the animation jumps to the right place on its own.
- **Transform:** from step 4, the actor's location and rotation come from `Position` and `Facing` (converted to centimeters and degrees). Until then, Character Movement still moves the actor (transition period, see Part 9).
- **Camera:** `LockOnCameraComponent` reads the lock target from the sim state instead of deciding it.
- **Sound and VFX:** triggered by state changes, with duplicate filtering ("already played for this action instance"), so a rollback doesn't play a hit sound twice.

### 5.4 `UFighterDataAsset`

Replaces `ULightAttackMoveSet` (no instance of it exists in Content yet, so nothing to migrate in the editor). One asset per fighter: posture delay, buffer window, health, and the light attack rows (frames, damage, montage). Later: movement speeds, other moves, hitboxes.

---

## Part 6: Tests

The simulation is pure C++ with no engine dependency, so it can be tested automatically and quickly, without opening a level. Tests use Unreal's **Automation** framework and can be run from the editor (Session Frontend) or the command line. Exact macro flags and the command line will be checked against the UE 5.8 headers when we write them (to verify).

| Test | What it proves |
|---|---|
| **Math** | Sine/cosine tables are symmetric and match reference values; `atan2` gives the right angle on known directions; every posture sector and boundary maps to the right posture |
| **Determinism** | Generate 10,000 frames of pseudo-random inputs (our own seeded generator, `xorshift`), run them twice from the same start, compare the state hash at every frame: must be identical |
| **Save/load** (rollback rehearsal) | Run to frame 1,000, copy the state, continue to 2,000 → hash A. Restore the copy, replay frames 1,000 to 2,000 from the history → hash B. A must equal B |
| **Gameplay rules** | Small scripted scenarios: "press attack on frame 10 → active on frame 10 + startup", "press during recovery within the buffer → attack starts on the first free frame", "posture change takes exactly N frames" |

The save/load test is rollback in miniature: we validate the most important property of the netcode in step 2, long before any networking exists.

**The hash.** `HashState` mixes every field of the state into one number (FNV-1a), field by field. Why not hash the raw bytes of the struct in one go? Compilers insert invisible **padding bytes** between fields to align them in memory. Their content is undefined, so two identical states could hash differently. Hashing field by field avoids that trap.

---

## Part 7: Open questions for Florian

| # | Question | My recommendation |
|---|---|---|
| **Q1** | Position unit: **µm** instead of the mm decided earlier? (see 1.7) | µm |
| **Q2** | Separate `PurgatoriumLexSim` module, so the compiler enforces "no engine in the sim"? (see Part 2) | Yes |
| **Q3** | Posture input arrives while a change is pending: **ignore** it (current behavior; the latest input can get lost), **retarget** the pending change and keep its start frame, or **restart** the delay with the new target? | Retarget, keep start frame: the player always ends in the posture they're holding, and spamming can't make changes faster |
| **Q4** | Lock-on target selection in the sim: the screen-based filtering you built can't be used (the screen isn't sim state). Proposal: **nearest enemy within range, in front of the fighter's facing**. In 1v1 that's simply "the opponent, if within range". | Yes |
| **Q5** | Light attack input buffer window: 6 frames (your previous value)? | 6 |
| **Q6** | `MaxFighters = 4` now, so 2v2 needs no restructuring later? | Yes |
| **Q7** | Can a light attack start while a posture change is pending? (PR #1: yes, using the current posture) | Yes, keep |
| **Q8** | Posture from movement only while locked on, Neutral when nothing is held: same rules as today? | Yes, keep |

---

## Part 8: What happens to the PR #1 code

| PR #1 piece | Becomes |
|---|---|
| `EPosture` | Kept as-is (moved to the sim module) |
| `ECombatMovePhase` | Kept as the return type of `GetPhase` (derived, not stored) |
| `FighterStateFlags` | Kept as the idea behind `Flags` |
| `FFighterFrameInput` | Replaced by `FSimInput` (held buttons, quantized) |
| `FFighterSimState` | Split into `FFighterState` (state) and `FFighterData` (config) |
| `FCombatPostureMath` | Kept, angle computed with integers; same readable ranges |
| `FFighterCombatSim` | Its posture and light attack logic moves into `FMatchSim` |
| `UFighterCombatComponent` | Replaced by `UMatchSubsystem` (clock) + `UFighterViewComponent` (display) |
| `ULightAttackMoveSet` | Replaced by `UFighterDataAsset` |
| `LockOnCameraComponent` | Kept for the camera; lock state comes from the sim |
| `PlayerCharacter` input bindings | Posture, light attack and lock-on go to the input reader |
| PR #1 bugs (posture sticking after release, stale penalty not applied) | Gone by design (input re-read every frame; staling removed until designed) |

GAS, the dead character code, the template assets and the `Fighter` class merge are **step 3**, not this step. Keeping them separate keeps each review small.

---

## Part 9: Out of scope for step 2

- **Movement in the simulation:** step 4. Until then Character Movement still moves the actors. The simulation already has `Position` and `Facing` fields (spawn values) so step 4 doesn't change the state layout much.
- **Hitboxes, hurtboxes, blocking, damage, stun:** step 5. Fields exist, rules come later.
- **Networking and the GGPO session:** step 7. Step 2 only guarantees the three functions it needs: save, load, advance.
- **Display interpolation:** later, display-only.
- **Editor work:** step 2 needs only one asset (`UFighterDataAsset`, created and assigned on the fighter Blueprint). Exact editor steps will come with the code, marked "to verify".

---

## Glossary

| Term | Meaning |
|---|---|
| **Frame** | One step of the simulation: 1/60 s. Also used for render frames; this doc says "simulation frame" when it matters |
| **Tick** | Unreal's per-render-frame update call |
| **Fixed timestep** | Advancing the simulation in constant steps, independent of render rate |
| **Accumulator** | The bank of real time not yet spent on simulation steps |
| **Deterministic** | Same state + same inputs → same result, bit for bit, everywhere |
| **Desync** | Two machines' simulations have diverged |
| **Rollback** | Restoring a saved past state when a predicted input turns out wrong |
| **Resimulation** | Re-running the frames after a rollback with corrected inputs |
| **Prediction** | Guessing a remote input that hasn't arrived (usually "same as last") |
| **Input delay** | Applying local inputs a few frames late to reduce rollback distance |
| **Startup / Active / Recovery** | The three phases of an attack: before it can hit, while it can hit, after, before the fighter can act again |
| **Hitstun / Blockstun** | Frames during which a fighter who was hit / who blocked can't act |
| **Hitbox / Hurtbox** | Shapes that can deal a hit / receive a hit |
| **Input buffer** | Accepting a press a few frames before the action becomes possible |
| **Edge** | The frame on which a button goes from up to down ("pressed") |
| **LUT** | Lookup table: precomputed values stored in an array |
| **Trivially copyable** | A type whose copy is a plain memory copy (no pointers to follow) |
| **Baking** | Converting editor assets into plain runtime data at match start |
| **Module** | A unit of C++ code in an Unreal project, with declared dependencies |
| **Subsystem** | An object Unreal creates automatically, one per world (or game instance, editor...) |

---

## Further reading

- Glenn Fiedler, [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/): the fixed timestep and accumulator pattern.
- Infil, [Explaining how fighting games use delay-based and rollback netcode](https://words.infil.net/w02-netcode.html): the clearest explanation of rollback for fighting games, with diagrams.
- Michael Stallone, [8 Frames in 16ms: Rollback Networking in Mortal Kombat and Injustice 2](https://gdcvault.com/play/1025471/8-Frames-in-16ms-Rollback) (GDC 2018): how a large studio retrofitted rollback onto an Unreal-based fighter, and what it cost.
- [GGPO on GitHub](https://github.com/pond3r/ggpo): the rollback session library.
- Epic, [UTickableWorldSubsystem API](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UTickableWorldSubsystem).
