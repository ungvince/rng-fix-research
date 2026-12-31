# Every change, with an example

How the causes work and how they were found is in [docs/research.md](docs/research.md).

Each example compares two builds that differ in **one part** of `sar_rng_fix`. "Off by" is the distance to where the
player or entity is on the same tick with everything on. The number after a map name is part of the script's name.

"Changed scripts" counts the scripts (of 65) that played differently without the part. "2nd playback only" means the
first playback after launching the game was still right in the example.

| Part | Changed scripts | Player ends in another place (over 1 unit) |
|---|---|---|
| [`render`](#skipping) | 59 | 14 |
| [`physseed`](#random-numbers) | 56 | 14 |
| [`random`](#random-numbers) | 40 | 10 |
| [`mixer`](#clocks) | 27 | 3 |
| [`soundclock`](#clocks) | 24 | 3 |
| [`intel`](#intel-and-amd) | 22 | 2 |
| [`waves`](#sound) | 22 | 4 |
| [`mixercache`](#sound) | 18 | 3 |
| [`soundblocks`](#sound) | 15 | 0 |
| [`dsp`](#sound) | 14 | 2 |
| [`cmdseed`](#random-numbers) | 13 | 1 |
| [`impact`](#sound) | 13 | 1 |
| [`soundrandom`](#clocks) | 10 | 0 |
| [`view`](#start-state) | 5 | 1 |
| [`dspclock`](#clocks) | 4 | 0 |
| [`interval`](#random-numbers) | 2 | 1 |
| [`listener`](#sound) | 2 | 0 |
| [`tickphase`](#start-state) | 2 | 0 |
| [`soundload`](#sound) | 1 | 1 |
| [six more parts](#parts-without-an-example) | 0 | 0 |

## Why sound changes a TAS

Many parts below are about sound, which sounds wrong at first. The game uses **one stream of random numbers** for almost
everything. A sound that picks one of three wave files takes a number from it, and the next number goes to a turret's
aim or a cube's spin. One extra sound shifts every random number after it, until the stream is
[seeded again](docs/research.md#the-stream-is-seeded-again-during-play), for example by walking with the portal gun.

## Skipping

**`render`**: `sar_tas_skipto` normally skips rendering. The client then runs different code, some of which uses random
numbers. With the fix, skipped frames are rendered too.

- *turret-intro (672)*, played with `sar_tas_skipto`: the first difference is on tick 8, and the player ends 1047 units off.
- *smooth-jazz (1306)*, skipped: the player ends 1517 units off.

All 59 scripts were still right when played normally. This is the "it works until I skip" problem.

## Random numbers

**`physseed`**: the physics engine has its own random seed. A level load still uses the one that the previous playback left
behind; the game only sets it back to 1 after the level has started. It is 1 when the game launches, so the
fix sets it to 1.

- *smooth-jazz (1306)*: a cube takes another path from tick 32, and the player ends 1517 units off.
- *catapult-intro (1886)*: 1st playback almost right, 2nd playback 1525 units off at the end.

**`random`**: at launch, the game seeds its random numbers from the time that has passed since it started. They count until
something [seeds them again](docs/research.md#the-stream-is-seeded-again-during-play), and decide how gel sprayers start. The fix
sets them to a state recorded from a fresh launch.

- *portal-gun (1732)*: differs from tick 76, and the player ends 2540 units off.
- *ricochet (1508)*: a cube is up to 2248 units off.

**`cmdseed`**: on nearly every tick on which the player walks with the portal gun, and on every portal shot, the game
[seeds all of its shared random numbers](docs/research.md#the-stream-is-seeded-again-during-play) from the number of player commands so
far, which keeps counting over restarts. The fix counts as in the first playback.

- **[turret_blocker](scripts/main/turret_blocker.p2tas)**: right until tick 680, then the cube flies differently and is 63 units
  off on tick 691.
- *test (5562)*, 2nd playback: the player ends 43 units off.

**`interval`**: the game checks for stuck players only on every n-th command. The fix uses
the numbering of the first playback here too.

- *column-blocker (2014)*: a check on tick 660 falls on another tick, and the player ends 28 units off.

## Clocks

These parts make the game advance by a fixed time per frame instead of following the PC's clock.

**`mixer`**: the game mixes as much sound as the sound card asks for, and sound effects use random numbers while mixing.
The fix mixes exactly one frame of sound per frame.

- **[turret_blocker](scripts/main/turret_blocker.p2tas)**: differs from tick 120, cube 48 units off on tick 691.
- *escape (2256)*, 2nd playback: the player ends 450 units off.

**`soundclock`**: where the sound clock stands when a level starts depends on how long the game has been running. The fix
starts it from the same point.

- **[turret_blocker](scripts/main/turret_blocker.p2tas)**: differs from tick 120, cube 33 units off on tick 691.
- *escape (2256)*: the player ends 380 units off.

**`soundrandom`**: some sound scripts seed random numbers from the current time. The fix gives them a fixed clock.

- **[turret_blocker](scripts/main/turret_blocker.p2tas)**: right until tick 680, then the cube is 65 units off on tick 691.

**`dspclock`**: sound effects fade over real time. The fix counts frames.

- *trust-fling (2724)*: an object is up to 415 units off. The player ends in the right place.

## Start state

**`view`**: levels start with the last camera view of the previous level, which decides which sounds can be heard.
The fix clears it.

- *turret-factory (2962)*, 2nd playback only: the player ends 3751 units off.

**`tickphase`**: the first tick starts with a leftover fraction of a tick from the menu. The fix always uses the same
fraction.

- *finale-2 (2068)*: an object is 0.04 units off from tick 2002. This is the smallest effect of all.

## Sound

These parts clear what the previous playback left behind in the sound system.

**`waves`**: the game remembers which variants of a sound it has already played.

- **[turret_blocker](scripts/main/turret_blocker.p2tas)**, 2nd playback only: cube 24 units off on tick 691.
- *escape (2256)*, 2nd playback only: the player ends 41 units off.

**`mixercache`**: loaded sounds and volume changes stay active after a restart.

- **[turret_blocker](scripts/main/turret_blocker.p2tas)**: differs from tick 114, cube 53 units off on tick 691.
- *escape (2256)*, 2nd playback only: the player is up to 371 units off.

**`soundblocks`**: "do not play this sound again yet" timers carry over and mute sounds in the next playback.

- **[turret_blocker](scripts/main/turret_blocker.p2tas)**: differs from tick 120, cube 36 units off on tick 691.

**`dsp`**: echo and room effects keep their state.

- *turret-intro_test*, 2nd playback only: a turret is up to 148 units off, and the player ends 8 units off.

**`impact`**: the timer that limits impact sounds is not reset.

- **[turret_blocker](scripts/main/turret_blocker.p2tas)**, 2nd playback only: right until tick 680, then the cube is 34 units off
  on tick 693.

**`listener`**: until the first frame is drawn, the game "hears" from the old camera position.

- *trust-fling (2724)*, 2nd playback only: an object is up to 739 units off. The player ends in the right place.

**`soundload`**: a sound that is still loading starts on a later frame, depending on disk speed. The fix waits for it.

- *escape (2256)*: differs from tick 74, and the player ends 36 units off. The other playback was right, as expected for a
  problem that depends on disk speed.

## Intel and AMD

**`intel`**: Intel and AMD processors give slightly different results for four fast approximate math instructions
(`rcpss`, `rcpps`, `rsqrtss`, `rsqrtps`). Both are allowed by the specification. With the fix, the game gets
Intel's results on every processor. The tests ran on an AMD CPU, so without this part they show the difference directly.

- *escape (2256)*: a turret falls differently from tick 644, and the player ends 196 units off. Both playbacks gave the same
  wrong result: the script is consistent on AMD, but not the same as on Intel.

## Parts without an example

Turning these parts off changed none of the 65 scripts:

| Part | What it does |
|---|---|
| `steam` | Waits for Steam's profile data before the start, and holds Steam's messages back during a TAS |
| `nocollide` | Removes "these two do not collide" entries of deleted entities |
| `stuckclock` | Gives the "is the player stuck" check the clock of a first playback |
| `soundtime` | The same clock for the sound system |
| `frametime` | Makes the engine's frame time fixed |
| `nettime` | Makes the network clock fixed |

This does not prove that they do nothing. Some only matter in rare situations, or when something happens at a certain
moment (`steam`), and another part may cover for a missing one. Three of them have a known case from an earlier investigation:

- `steam`: [4.2](docs/research.md#42-steam-answers-in-the-middle-of-a-tas-week97_main-part-steam) and
  [4.3](docs/research.md#43-the-login-check-that-shrank-the-player-part-steam), in 1 of 4 and 1 of 120 playbacks
- `nocollide`: [4.4](docs/research.md#44-the-turret-that-was-not-there-turret-intro_672-part-nocollide), in 7 of 1636 playbacks
- `soundtime`: [4.6](docs/research.md#46-a-door-that-depends-on-how-long-the-game-has-been-running-part-soundtime), only in the random
  numbers

## Two parts that were removed

Earlier versions had two more parts. They were tested again and then removed, to keep the change small:

| Part | What it did |
|---|---|
| `backdoor` | Turned off a local network shortcut that only exists when loading from a running level |
| `aimotor` | Set a value that the game never initializes for AI characters |

- With `backdoor` off and a demo recording, all 80 playbacks of three scripts were correct. An earlier version did need it:
  [4.9](docs/research.md#49-demo-recording-and-the-shortcut-between-server-and-client-former-part-backdoor).
- Both were also turned off together with `stuckclock`, `soundtime`, `frametime` and `nettime`, in case one part covers for another. All
  282 playbacks were correct: 130 uncapped, 130 after a long wait in the menu and 22 in real time.
- The other four stayed, because they remove a known dependence on the clock or on earlier playbacks.
