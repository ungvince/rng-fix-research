# Where to find it in the game

The places in the game that [research.md](research.md) and [examples.md](../examples.md) talk about, so that every claim can be
checked.

## How to read the addresses

Valve has not published the source code of Portal 2's engine, so an engine address points into the compiled game file. `vphysics.dll+0x788a0` means:
0x788a0 bytes after the start of the loaded `vphysics.dll`. These files use the base 0x10000000, so a disassembler like Ghidra or IDA
shows it as `0x100788a0`.

The addresses are for the Windows game, Steam build 27196539. They change with game updates. These are the files:

| File | MD5 |
|---|---|
| `bin/engine.dll` | `6fb3f8323556f3535d6e2d0a207c78f3` |
| `bin/vphysics.dll` | `ebfb834336910fc58c87e39c4929ed28` |
| `bin/soundemittersystem.dll` | `66e61765f111cff71875a3bac5e69372` |
| `portal2/bin/server.dll` | `cd89f4d1fb4b40cef589d81b0df73f6c` |
| `portal2/bin/client.dll` | `5dcf08b42607e17a6ab1a78674ae7f0b` |

The "Public source" links go to Valve's [Source SDK 2013](https://github.com/ValveSoftware/source-sdk-2013). It belongs to other games on
the same engine family, **not to Portal 2**. It is easier to read, and the places linked here work the same way, but
details can differ. The game file is what counts. Function names come from the SDK or from research on the game; the game files
themselves contain almost none.

## Random numbers

| Part | What | Game file | Public source |
|---|---|---|---|
| `random` | The shared stream is seeded from the time since launch | `engine.dll+0x198e07` to `+0x198e1a` | [the functions of the shared stream](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/public/vstdlib/random.h#L92-L98) |
| `physseed` | The physics engine's generator (`ivp_rand`) | `vphysics.dll+0x788a0`, seed at `+0xf3918` | - |
| `physseed` | Its two uses: when to check sleeping objects next | `vphysics.dll+0x74310` and `+0x74380` | - |
| `physseed` | The game sets the seed back to 1 after a level has started | `vphysics.dll+0x1048c` | - |
| `cmdseed` | A command's seed is calculated from its number | - | [`random_seed`](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/client/in_main.cpp#L1272), [`MD5_PseudoRandom`](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/tier1/checksum_md5.cpp#L259-L271) |
| `interval` | The stuck check runs on every n-th command (`CheckInterval`) | `server.dll+0x1738b0`, called at `+0x17ae66` and `+0x349486` | [`CheckInterval`](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/shared/gamemovement.cpp#L690-L702) |

### The physics generator

```
vphysics.dll+0x788a0:
    mov   eax, [seed]          ; seed is at +0xf3918
    imul  eax, eax, 75
    mov   [seed], eax
    and   eax, 0xffff
    ...                        ; convert to a decimal number
    fmul  [1/65536]            ; the constant at +0xd6adc
    ret
```

The seed's starting value is stored in the file itself: the four bytes at `+0xf3918` are the number **1**. So the seed is 1 after every
launch, and that is the value the fix sets.

Both users calculate `15 - (int)(random * -5)`, which gives 15 to 19: the number of steps until sleeping objects are checked again.

### The seed of the shared stream

```
engine.dll+0x198e07:
    call  Plat_FloatTime       ; seconds since the engine started
    fstp  [time]               ; as a 32-bit decimal number
    mov   esi, [time]          ; its bits, read as a whole number
    and   esi, 0x7fffffff
    push  esi
    call  RandomSeed
```

### What seeds the shared stream during play

| What | Game file | Public source |
|---|---|---|
| Choosing between variants of an animation (`SelectWeightedSequence`) | `server.dll+0xbe880`, the call at `+0xbe984` | - |
| `SharedRandomInt`: calculates the seed, calls `RandomSeed`, takes one number | `server.dll+0x284a00` | [`SharedRandomInt`](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/shared/util_shared.cpp) |
| The view punch of a portal shot, two calls | `server.dll+0x3ffe2f` and `+0x3ffe5f` | - |
| `SharedRandomFloat` | `server.dll+0x284970` | [the same file](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/shared/util_shared.cpp) |
| A blob of a gel sprayer | `server.dll+0x3a50cd` | - |
| The sprayer's counter (`m_nBlobRandomSeed`): first value, and + 1 per blob | `server.dll+0x3a4be1` and `+0x3a59fc` | - |

`SelectWeightedSequence` only seeds the stream while a player's command is running (the pointer at `server.dll+0x7babd0` is not zero) and
if there is more than one variant. Otherwise it takes a normal number, or none.

The names that go into the seeds are `SelectWeightedSequence`, `CWeaponPortalgun::PrimaryAttack() ViewPunchX` and
`CWeaponPortalgun::PrimaryAttack() ViewPunchY`.

## Clocks

| Part | What | Game file | Public source |
|---|---|---|---|
| `soundrandom` | The sound script's own random numbers, seeded with time * 100 | `engine.dll+0x4b541` | - |
| `nettime` | The network clock (`NET_SetTime`) | `engine.dll+0x1c74a0` | - |
| `mixer`, `soundclock` | The sound clock follows the sound card (`GetSoundTime`) | `engine.dll+0xd71f` (its end) | - |
| `mixer`, `soundclock` | How far ahead sound is mixed | `engine.dll+0x1cd35` | - |
| `dspclock` | Sound effects read the clock | `engine.dll+0x20234` to `+0x2a79c` | - |
| `soundtime` | The sound system asks for the running time | `engine.dll+0xd4e0` | - |
| `stuckclock` | The "is the player stuck" timers | - | [`CheckStuck`](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/shared/gamemovement.cpp#L3528-L3533); [SAR already changes its clock](https://github.com/p2sr/SourceAutoRecord/blob/5eaa7a6dfa21af4c5253c846f8839cec479aee2e/src/Modules/Server.cpp#L980-L981) |
| `tickphase` | The leftover fraction of a tick (`host_remainder`) | `engine.dll+0x197e98` | - |

The sound script case ([4.1](research.md#41-the-spark-that-moved-a-cube-turret_blocker-part-soundrandom)) is only a few instructions. The
constant at `+0x348260` is 100, so the seed changes every 10 ms:

```
engine.dll+0x4b541:
    call  Plat_FloatTime
    fmul  [100.0]
    call  <convert to a whole number>
```

## Leftovers

| Part | What | Game file | Public source |
|---|---|---|---|
| `view` | The engine's camera is stored (`SetMainView`) | `engine.dll+0xdd5c3` | - |
| `backdoor` (removed) | The shortcut between server and client | `engine.dll+0x94c00` | - |
| `nocollide` | Removing a deleted object's pairs | `server.dll+0x1e0749` | [only if it is marked for deletion](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/shared/physics_shared.cpp#L497-L501), [the question "may these collide?"](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/server/physics.cpp#L619-L622) |
| `aimotor` (removed) | The value that is never initialized | `server.dll+0x6cdb1` reads it | [the constructor, which leaves out `m_flNextTurnGesture`](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/server/ai_blended_movement.h#L28-L59), [its use](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/server/ai_blended_movement.cpp#L1569) |
| `impact` | The impact sound timer | `server.dll+0x1ba1d0` (`PhysFrame`) | [`m_impactSoundTime`](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/game/server/physics.cpp#L404-L412) |
| `waves` | Which variants of a sound were already played | `soundemittersystem.dll+0x5dc0` | - |
| `soundblocks` | "Do not play again yet" timers | `engine.dll+0x45510` frees one | - |
| `dsp` | Freeing the echo and room effects at a load | `engine.dll+0x292a0` | - |
| `dsp` | The automatic room effect | `engine.dll+0x1525c` | - |

The `nocollide` case shows why the public source helps. In the SDK, a deleted object's pairs are only removed if the object is already
marked for deletion, and the game file does the same: `test byte [eax+0xc8], 1` at `+0x1e0749` skips the removal otherwise. This is how the
pair in case [4.4](research.md#44-the-turret-that-was-not-there-turret-intro_672-part-nocollide) stayed behind.

## Intel and AMD

- All 198 instructions that the fix replaces, with file, address and bytes:
  [data/approximate-instructions.csv](../data/approximate-instructions.csv)
- Public source: [a fast 1/sqrt(x) that uses `rsqrtss`](https://github.com/ValveSoftware/source-sdk-2013/blob/20709ee115380dea9bdab5da70243262d25ae1dd/src/mathlib/sse.cpp#L127-L140)
- Reference: [`rsqrtss`](https://www.felixcloutier.com/x86/rsqrtss) and [`rcpss`](https://www.felixcloutier.com/x86/rcpss), with the
  allowed error

## Without a location

- `render`, `mixercache`, `listener`, `soundload` and `frametime` do not belong to one place in the game: they use functions that
  SAR already knows, or console commands. The description of the change (`docs/determinism.md` in SAR) lists what they do.
- `steam` holds back messages from Steam. The effect in case
  [4.3](research.md#43-the-login-check-that-shrank-the-player-part-steam) was traced on the native Linux version, so there is no Windows
  address for it here.
