# Research: why the same script plays differently

This document explains the causes behind `sar_rng_fix` in depth: how each one works, how it was found, and what was
measured. [examples.md](../examples.md) is the short version with one example per part.

The investigations took place over several months, on more than one build of the game and of SAR, and the first ones on the native
Linux game. Counts in the case studies are from those builds. The results in the [README](../README.md) and in `data/` are
from the current version (Portal 2 build 27196539).

"Where" lines name the place in the game. [sources.md](sources.md) has all of them, explains the addresses, and shows some of the code.

1. [Two kinds of causes](#1-two-kinds-of-causes)
2. [The shared stream of random numbers](#2-the-shared-stream-of-random-numbers)
3. [The physics engine's own seed](#3-the-physics-engines-own-seed)
4. [Case studies](#4-case-studies)
5. [What the fix does at the start of a script](#5-what-the-fix-does-at-the-start-of-a-script)
6. [Is this still the normal game?](#6-is-this-still-the-normal-game)
7. [Windows, Proton, Intel and AMD](#7-windows-proton-intel-and-amd)
8. [How the causes were found](#8-how-the-causes-were-found)
9. [What was ruled out or did not work](#9-what-was-ruled-out-or-did-not-work)
10. [Open questions](#10-open-questions)

## 1. Two kinds of causes

A TAS script gives the game the same inputs on the same ticks. That is not enough, because the game has other inputs:

- **Leftovers.** Restarting a level does not reset everything. Random seeds, sound timers, counters and memory contents
  stay from what the game did before. The first playback after a launch therefore differs from the second.
- **The clock.** Some code asks how much real time has passed: the sound mixer, network timing, sound effects, Steam. Two
  playbacks never take exactly the same time, so they differ even right after a fresh launch.

`sar_rng_fix` handles the first kind by setting the leftovers to what they are after a fresh launch. It handles the second by
letting those clocks count frames instead of real time.

## 2. The shared stream of random numbers

Most of the game takes its random numbers from **one** generator. It is seeded when the game launches, from the time
the engine has been running. After that, every user takes the next number in line, until something
[seeds it again](#the-stream-is-seeded-again-during-play):

| Who takes numbers | For example |
|---|---|
| The server (decides what happens) | turret behaviour, random map timers, effects of shots |
| The client (draws the picture) | older particle effects, prediction, the "ghost" of an object in a portal |
| The sound system | which of several sound files to play, its volume and pitch |
| The sound mixer | the slow random movement inside echo effects |

Where: seeded at `engine.dll+0x198e07`; [public functions of the stream](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/public/vstdlib/random.h#L92-L98).

So a random number for the picture is usually not "visual only". If the client takes one number more, the later numbers of the server
are different ones. That is why a spark sound can move a cube, and why the picture and the sound have to be the same for a TAS to
be the same.

There is one large exception: the newer particle systems (`.pcf` files) have random numbers of their own, seeded from a memory address
and the clock. They look different in every playback, also with the fix. No way was found in which they change the game.
Where: `client.dll+0x5a090f`.

It also explains why a script can look fine for hundreds of ticks. An extra number may only change something that is not
visible yet, such as the time at which something happens later.

### The stream is seeded again during play

An extra number does not shift the stream forever. Three things in normal play seed the **whole** stream again, for every user:

| What | When | The seed is calculated from | Seen in 57 scripts |
|---|---|---|---|
| Choosing the player's animation | nearly every tick on which the player walks with the portal gun | the command number | 17237 times |
| Shooting a portal | twice per shot, for the view punch, also in the air or standing still | the command number | 918 times |
| A gel sprayer | for every blob | a counter of that sprayer, which starts at a random number from -9999 to 9999 | 5292 times |

Together these are all 23447 calls of `RandomSeed` that were logged while the 57 scripts played (on an earlier build of the game).
Where: [sources.md](sources.md#what-seeds-the-shared-stream-during-play).

The animation is the surprising one. Walking with the portal gun has more than one variant, and the client and the server have to
choose the same one. So the game seeds the shared stream with a number that both can calculate, and takes one number from it:

```
a    = MD5_PseudoRandom(command number) & 0x7fffffff
seed = CRC32(a, 0, "SelectWeightedSequence")
```

Everything that takes a number after that, on the same tick, continues from this seed.

- **What it wipes out:** all differences in the stream from before. While the player walks, the time of the launch and earlier extra
  numbers no longer matter.
- **What it does not wipe out:** numbers that were already used. If a turret has turned another way or a timer has been set to another
  time, it stays that way. Extra numbers that are taken after the seed and before another user on the same tick also still count. And
  the [physics engine's seed](#3-the-physics-engines-own-seed) is a separate one.
- **It needs the same command numbers.** They depend on the length of the load, and keep counting over level restarts and level
  changes. That is what `cmdseed` takes care of.
- **Gel makes it launch-dependent again.** The counter of a sprayer starts with a number from the shared stream when the sprayer is
  created during the load. Without the fix, that number is another one after every launch.
- **Before the first of these events**, and on stretches without them, the old rule holds: one number more shifts all later ones.
  In 4 of the 57 scripts there is none at all.

superaiderton and j_p_smith found the walking case, and use it in a route for `sp_a2_trust_fling` that a human can play: restart the game, press the
button within 0.1 seconds, and keep walking while the dropper chooses its objects. In a demo of that route, the command number is always
the demo's tick + 12. The seeds calculated from it give the right object for all four random choices of the dropper.

## 3. The physics engine's own seed

The physics engine has a second, much simpler generator:

```
seed = seed * 75
result = (seed & 0xffff) / 65536
```

Where: `vphysics.dll+0x788a0` ([the instructions](sources.md#the-physics-generator)), used at `+0x74310` and `+0x74380`.

There is one seed for the whole game process. The server's physics and the client's physics both use it. After a
restart, the seed of the previous playback is still there while the level loads. Right after the level has started, the game sets it
back to 1 itself (`vphysics.dll+0x1048c`). But by then the load has already used the old seed, and that decides when the server first
checks its sleeping objects. Among other things, it decides when sleeping objects are checked for movement next (every 15 to 19 steps). A
different seed changes *when* a cube falls asleep or wakes up, which shows up as "the cube sometimes rolls a bit further".

After a launch the seed is 1: that number is stored in `vphysics.dll` itself, at `+0xf3918`. The fix sets it back to 1 when the script's level loads. In `one-part-off.csv` this part
(`physseed`) changes 56 of 65 scripts, more than any other part in normal playback.

## 4. Case studies

### 4.1 The spark that moved a cube (`turret_blocker`, part `soundrandom`)

`turret_blocker` played differently in 9 of 48 playbacks, in 4 variants, always from tick 680, with the player in exactly
the right place.

- The map has a flickering light. Each flicker has a 10% chance of starting a spark sound 0.05 seconds later.
- The sound script rolls that chance with a generator of its own, seeded from the real time in steps of 10 ms. So whether the
  spark plays depended on the moment the flicker happened.
- A spark takes 10 numbers from the shared stream, to choose its sound file, volume and pitch.
- On tick 680 a turret acted differently, and the cube flew another way.

How the spark leads to the difference on tick 680 is **not known**. An earlier version of this document said that all numbers of the
server were shifted by 10 from the spark on. That cannot be right: the 10 numbers were taken around tick 502 to 514, and the player walks
on ticks 506 to 596, 631 and 678 to 685, which [seeds the stream again](#the-stream-is-seeded-again-during-play) each time. The spark may
have changed something that was decided in between, such as a timer. A log of every random number on these ticks is needed to tell.

Where: `engine.dll+0x4b541`.

Fix: this one piece of code gets a clock that counts frames. The 10% chance is still rolled, with the same result every time.

### 4.2 Steam answers in the middle of a TAS (`week97_main`, part `steam`)

About 1 in 4 playbacks of `week97_main` differed, and nothing in the script or the map explained it.

- Some time after launch, Steam reports that the player's profile has been loaded.
- The game reacts by running `config.cfg` again. In the native Linux game, where this was investigated, every `exec` takes a number
  from the shared stream.
- When the answer comes depends on Steam's servers. It landed anywhere from tick 110 to tick 1378.

Fix: SAR waits for the answer before it starts the script, as if the player had waited in the menu. Later answers are held
back until the TAS has ended, and then delivered.

**Not explained for the Windows game:** there, an `exec` takes its number from a generator of its own (`engine.dll+0x158da0`), so it does
not shift the shared stream in this way. Whether running `config.cfg` in the middle of a TAS changes a playback in another way has not been
tested in the current version. The fix keeps Steam's answers out of the TAS either way.

### 4.3 The login check that shrank the player (part `steam`)

A script that rides the elevator of `sp_a1_intro6` differed in about 1 of 120 launches: the player's height was off by the
smallest possible amount, 17.5312481 instead of 17.5312462.

- Even in single player, the game runs a small server that checks the player's Steam login.
- When the answer arrives, the game sets the player's model again. For a moment, the player's size is **zero**, until
  the next command.
- If that moment fell just before the elevator pushed the player, the push was calculated for a point instead of a box, and
  rounded differently.

It was found by letting the processor stop the game on every write to the player's size. Fix: these answers are also held
back until the TAS has ended.

### 4.4 The turret that was not there (`turret-intro_672`, part `nocollide`)

This was the rarest case: 7 of 1636 playbacks on Windows.

- The game keeps a list of pairs of objects that must not collide, and identifies objects by their **memory address**.
- When a player is in a portal, the game creates temporary copies of them. A copy touched a turret, and the pair went on the list.
- The copy was deleted, but its pair stayed on the list.
- Usually that is harmless. In those 7 playbacks, a later copy happened to get the same address. The game found the old pair,
  and the turret did not collide with the player.

Where: `server.dll+0x1e0749`; [the same code in the public SDK](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/shared/physics_shared.cpp#L497-L501).

Fix: when an object is deleted, its pairs are deleted too. After that, 720 of 720 playbacks were identical. At the old rate
about 3 bad ones were expected, so this alone is not proof (there is a chance of about 4.5% of seeing none), but the mechanism is known.

This is also why switching the part off changes nothing in a test with two playbacks per script.

### 4.5 The previous level's camera (part `view`)

The first playback after a launch and the second took different random numbers on `sp_a3_end`, `sp_a2_bts5` and
`sp_a2_laser_over_goo`.

- To decide how muffled a sound is, the game checks what lies between the sound and the camera.
- The camera position is only updated when a picture is drawn, and SAR's fast loads do not draw any.
- So the first sounds of a level were checked from **where the camera was when the previous level ended**.

Where: `engine.dll+0xdd5c3` stores the camera.

On `sp_a2_bts4` the shape of the picture mattered too: the very first picture after a launch is 4:3, and a lab monitor just
outside of it was inside the wider picture of a second playback. That monitor uses random numbers when it is drawn.

### 4.6 A door that depends on how long the game has been running (part `soundtime`)

On `sp_a2_pit_flings`, a door sound started a second sound on tick 47, but only if the game had been running for less than
8 seconds.

Sound times are stored as 32-bit numbers with a decimal point. The larger such a number gets, the coarser it is. At 8
seconds the step size doubles, and a comparison of "has enough time passed?" gave the other answer. The fix gives the sound
system the running time of a first playback.

Where: `engine.dll+0xd4e0` asks for the running time.

This effect was measured in the random numbers. In the test of single parts it did not change any object's movement, so
`soundtime` is in the list of parts without an example.

### 4.7 A fraction of a tick (part `tickphase`)

The game keeps the part of a tick that has not been simulated yet, to draw objects smoothly between two ticks. Menus
run at whatever frame rate the PC has, so a random fraction is left when a level starts, and it stays for the whole level.

Where: `engine.dll+0x197e98`.

In `Future-Starter_1882_raw`, that shifted the frame on which an object counted as "in the portal". Each such object takes one
random number for its ghost picture.

Setting the fraction to 0 looked like the obvious fix and was **wrong**: `week97_main` then gave another result in all 16
playbacks, because a real game never has exactly 0. The fix uses a fraction that was recorded in a real first playback.

### 4.8 Exactly 113 ticks in the menu (an error in the fix itself)

One of 176 playbacks on the Windows PC was wrong: `turret_blocker_rec`, from tick 680. The cause was in the fix itself.

- The engine does not mix sound twice for the same moment. It compares the current time with the last time it mixed.
- The fix sets that time back to a fixed value. If the game had spent exactly 113 ticks in the menu (110 for scripts
  that start on a map), the fixed value was the same as the last mixed time, and one mix was skipped.
- The echo effects then took their 512 random numbers one frame late.

With a menu of exactly that length the error appeared in 3 of 3 and 2 of 2 launches. At 29 and 14 other lengths it never did. The fix
now also clears the last mixed time: 8 of 8 and 6 of 6 launches were right.

A rare failure is worth chasing: this one had an exact, repeatable cause.

### 4.9 Demo recording and the shortcut between server and client (former part `backdoor`)

In single player, the client may read the server's data directly instead of getting it over the simulated network. This
shortcut exists when a level is loaded from a running level, but not when it is loaded from the menu.

Where: `engine.dll+0x94c00` switches the shortcut on and off.

Starting a demo recording makes the server send everything again. With the shortcut, some of the data had never been
prepared, so the update was bigger and could finish on tick 27 or on tick 31. On the Windows game, `week97_main` therefore had two
results: 13 and 3 of 16 playbacks on Windows, 10 and 6 under Proton. With the shortcut switched off during the load, 32 of
32 were the same.

The current version no longer needs this. When the part was turned off in the current version, all 80 playbacks of three scripts with a
demo recording were still correct (under Proton), so it was removed. Which other change made it unnecessary was not investigated.

## 5. What the fix does at the start of a script

1. **Wait for Steam's profile data**, so it cannot arrive later.
2. **Load the level once as a warm-up**, or twice if it is the first load since SAR was loaded. The first load of a game process is
   different from every other load, so the load that counts is never one of the first two.
3. **Load it again.** During this load, the leftovers are set to the values of a fresh launch: the random stream, the physics
   seed, the sound system, the camera, the counters.
4. **Prerun restarts**, if the script asks for them (see below).
5. **Play the script.** The clocks count frames from here on.

Two details matter more than they seem:

- **Resetting the seed is not enough.** A fresh launch takes tens of thousands of random numbers before the first level starts. The fix seeds
  the generator like a recorded launch and then takes as many numbers as that launch did: 95289 for a map and 94777 for a save.
- **Command numbers count on.** Every player command has a number that keeps counting across restarts, and a seed is
  calculated from it ([public source](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/client/in_main.cpp#L1272)). Walking and portal shots
  [seed the whole shared stream](#the-stream-is-seeded-again-during-play) with it. The fix calculates them with the numbers of a first playback.

### If the fixed result is not the one you want

The fix always gives the result of *one* playback after a fresh launch. If a trick needs other random numbers, there are two
ways to get them: change the inputs a little, or add `prerun_restarts N` to the script's header. That restarts the level N
times before the script starts, as a player could do, and the result for each number of restarts is repeatable too.

## 6. Is this still the normal game?

That was the most important rule: the fix may not create something that the normal game cannot do.

- **Every value was recorded, not invented.** The start values come from first playbacks of the unmodified game with SAR's fast loads. An
  earlier version was compared with 350 first playbacks on the Windows PC, to see which values occur and how often.
- **No random number goes to other code** than in the normal game. The shared stream stays shared. Giving the server its own
  stream would have been much easier, but it would create situations that the normal game does not have.
- **No choice of seed.** An early version could set any seed. That was removed on purpose, because it would let a player pick
  their luck.
- **The clocks behave like a PC whose frames all take exactly the same time.**
- Game rules, physics and inputs are not touched.

## 7. Windows, Proton, Intel and AMD

### Windows and Proton

Proton runs the Windows version of the game, so both execute the same code. The question was whether Wine, the graphics
translation (DXVK) or the timing of Linux change anything. They do not: all 128 scripts and maps give identical results.
[data/windows-proton.csv](../data/windows-proton.csv) lists each of them.

### Intel and AMD

Processors have fast instructions for *approximate* results of `1/x` and `1/sqrt(x)`. The specification only limits the
error, so Intel and AMD may return different numbers. They do:

| Instruction | Inputs with a different result (Intel i9-14900HX and AMD Ryzen 9 9950X) |
|---|---|
| `rsqrtss` (1/sqrt) | 26% |
| `rcpss` (1/x) | 51% |

In `Future-Starter_1882`, the camera is turned when the player goes through a portal. One `rsqrtss` in that calculation
gave a slightly different result, the view was off by the smallest possible amount, and 18 ticks later the player was on another path.

The fix replaces these instructions in the game ([198 places](../data/approximate-instructions.csv)) with a table that returns Intel's result. The table was
checked against a real Intel processor for **all 4,294,967,296 possible inputs**. It costs speed on AMD: in one test, a
playback without a frame limit took 5.19 seconds instead of 4.27. At normal speed that is 0.26 ms per tick.

Sines and other functions of the old x87 floating point unit also differ between Intel and AMD in their last digits. 19 of the
20 places that needed checking were tested on their whole range of inputs, and the value the game stores was equal every time.

### Windows on an AMD processor

This was tested once, with an earlier version, in a virtual machine: 11 of 11 scripts were identical, with 16 playbacks each. It
has not been repeated with the current version.

## 8. How the causes were found

1. **Record everything, compare bits.** A test build writes the position, velocity and angle of the player and of the
   recorded entities on every tick, as exact bits. Rounded numbers would hide the first difference.
2. **Find the first tick that differs**, not the first one that looks wrong.
3. **Log who takes random numbers.** Knowing which code took an extra number usually leads straight to the cause.
4. **Compare a first playback with a second one.** That finds leftovers. **Compare two launches.** That finds clocks.
5. **Make it worse on purpose.** Keeping all processor cores busy, pausing the game for a moment or changing the time spent in the
   menu turns a rare error into a frequent one.
6. **Repeat a lot.** An error in 1 of 100 playbacks is invisible in a test with 4.
7. **Switch off one part at a time**, to see whether each part is needed.

## 9. What was ruled out or did not work

- **Settings of the floating point unit.** Changing them on purpose made no difference.
- **Freezing the server during loads.** The engine calculates the server's tick from the frame time, so this is not possible.
- **Using a first playback's command numbers everywhere.** Movement code then behaves differently: `Future-Starter` changed at tick 423. Only the
  random seed and one check use them.
- **Rewinding the engine's own tick counter.** First playbacks then differed between launches.
- **The menu language** changed nothing. **Closed captions** do: they take random numbers during every load.

## 10. Open questions

- Whether Steam's answer ([4.2](#42-steam-answers-in-the-middle-of-a-tas-week97_main-part-steam)) can change a playback of the Windows game, and how.
- How the spark in [4.1](#41-the-spark-that-moved-a-cube-turret_blocker-part-soundrandom) leads to the difference on tick 680.
- One place that uses the old x87 unit has two independent inputs and could not be tested completely. It decides what is
  visible, not what happens.
- Some conditions are outside the fix, and scripts should state them: the settings in `config.cfg`, the picture size, and
  whether and when a demo is recorded.
- Coop scripts and `start next now` are not supported yet.
- The recorded start values belong to one build of the game. After a game update, they may have to be recorded again.
