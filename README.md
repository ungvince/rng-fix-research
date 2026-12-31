# Research behind `sar_rng_fix`

`sar_rng_fix 1` is a proposed change to [SourceAutoRecord](https://github.com/p2sr/SourceAutoRecord) that makes
Portal 2 TAS scripts play the same way every time: on every playback, after every game launch, and on Intel and AMD CPUs.

This repository explains why playback is random without it, how each cause was found, and what each part of the change does,
with scripts where exactly that part matters.

- **[docs/research.md](docs/research.md)**: the causes in depth, with nine case studies
- **[docs/sources.md](docs/sources.md)**: where each cause is in the game's code, with addresses and links
- **[examples.md](examples.md)**: every part, what goes wrong without it, and a measured example
- **[scripts/](scripts)**: all 136 test scripts, with their authors and what they need
- **[data/](data)**: all measurements as CSV files
- **[scripts/main/turret_blocker.p2tas](scripts/main/turret_blocker.p2tas)**: the main example. It starts on a normal game map and
  needs no extra files.
- **[tools/switches.patch](tools/switches.patch)**: adds a console command that turns single parts off, to repeat the tests

## The problem

64 scripts were played with `sar_rng_fix 0`, twice in each of two game launches:

- **58 of 64** did not play the same way every time.
- In **18 of 64**, the player ended more than 100 units away from where the first playback ended.

| Script | Consistency noted by its authors | Player's end position, largest distance to the first playback |
|---|---|---|
| ricochet | 5% | 1886 units |
| catapult-intro | 50% | 1525 units |
| turret-intro (672) | 25% | 1375 units |
| ceiling-catapult | 30% | 834 units |
| escape | 90% | 448 units |
| ceiling-button | 5% | 92 units |

12 of the 64 scripts only recorded one playback per launch, so they were compared over two playbacks instead of four.

For scale: the player is 32 units wide and 72 units tall.

## The result

With `sar_rng_fix 1`, every playback of a script was identical, down to the last bit of every position, velocity and
angle of the player and of every recorded entity, on every tick:

| Test | Proton, AMD CPU | Windows, Intel CPU |
|---|---|---|
| 11 scripts, 16 playbacks each (real time, uncapped, skipping) | 176 of 176 | 176 of 176 |
| 54 community scripts, 2 playbacks each | 54 of 54 | 54 of 54 |
| 63 maps, 2 playbacks each | 63 of 63 | 63 of 63 |

The results on the two PCs are also identical to each other, for all 128 scripts and maps
([data/windows-proton.csv](data/windows-proton.csv)).

These runs used a test build of SAR with a more exact position log, compiled with clang. SAR's official build (made by its CI) was
also tested with 64 of the scripts: the player's view position and angles in the recorded demos were identical on both PCs. The two
builds do not give the same result as each other, most likely because the compilers round the math of SAR's TAS tools differently.
So compare results only between playbacks with the same SAR build.

**"The same every time" does not mean "successful every time".** The fix always gives the result of one playback after a
fresh game launch. If a script fails in that playback, it now always fails, and its inputs need a change (or the
`prerun_restarts` header line, which gives another outcome).

## How the examples were made

`sar_rng_fix` has 25 parts that can be turned off separately with the patch in `tools`. 65 scripts were played twice in one
game launch, first with everything on (the control, all 65 correct), then again with one part off at a time.
Any difference from the correct result is caused by the missing part.

These runs used a version with 27 parts. Two of them made no difference in any test and
[were removed](examples.md#two-parts-that-were-removed). The results of the 128 scripts and maps above are from the version without them.

All of these runs used Proton on an AMD CPU, with up to 8 games running at once. Both matter for the numbers with the fix
off: they depend on timing, so expect other numbers on your PC.

## Credits

`turret_blocker` and the `laser_seg` scripts were written by [Archer](https://github.com/ungvince), who also maintains this repository.
The other scripts in [scripts/main](scripts/main) are by sear (`Future-Starter_1882`), derdilla (`week97_main`),
rudko (`turret-intro_test`) and Krzyhau (`inconsistency_simplest_7`).

The scripts in [scripts/nosla](scripts/nosla) are from the community's NoSLA full-game TAS and belong to their authors, who are
listed in [scripts/README.md](scripts/README.md).

superaiderton and j_p_smith found that walking with the portal gun
[seeds the game's random numbers again](docs/research.md#the-stream-is-seeded-again-during-play), and explained why.

SAR could already save and restore some of the game's randomness before this change:

- [mlugg](https://github.com/mlugg) added `sar_rng_save`, `sar_rng_load` and the `rngmanip` option for TAS scripts in 2022, for gel
  sprayers ([a123e225](https://github.com/p2sr/SourceAutoRecord/commit/a123e225)) and view punches
  ([2291517e](https://github.com/p2sr/SourceAutoRecord/commit/2291517e)).
- [AMJ](https://github.com/ThisAMJ) added the game's random seeds in 2024
  ([7ea093ce](https://github.com/p2sr/SourceAutoRecord/commit/7ea093ce)) and made the commands use the script's own file by default
  ([c6cd8120](https://github.com/p2sr/SourceAutoRecord/commit/c6cd8120)). AMJ also made them find files in all of the game's folders
  ([4bb05764](https://github.com/p2sr/SourceAutoRecord/commit/4bb05764)).
- [Krzyhau](https://github.com/Krzyhau) fitted `rngmanip` into the rework of SAR's TAS playback in 2023
  ([9d648710](https://github.com/p2sr/SourceAutoRecord/commit/9d648710)) and fixed its Windows build
  ([b9d880fd](https://github.com/p2sr/SourceAutoRecord/commit/b9d880fd)).
