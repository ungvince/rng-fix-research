# Measurements

Distances are in game units. Ticks count from the start of the script.

## windows-proton.csv

Every script with `sar_rng_fix 1`, on Windows with an Intel i5-9400F and under Proton with an AMD Ryzen 9 9950X. A "result" is a
checksum of the exact position, velocity and angle of the player and of every recorded entity on every tick: two playbacks with the
same result were identical.

## approximate-instructions.csv

The 198 `rsqrtss`, `rsqrtps`, `rcpss` and `rcpps` instructions in the game files that `sar_rng_fix` replaces. How to read the
addresses: [docs/sources.md](../docs/sources.md#how-to-read-the-addresses).

## fix-off.csv

64 scripts with `sar_rng_fix 0`, under Proton on AMD.

| Column | Meaning |
|---|---|
| `authors`, `consistency_in_header` | what the script's header says |
| `playbacks`, `different_playbacks` | how many were recorded, and how many different results they gave |
| `player_max_units` | largest distance of the player to the first playback, on any tick |
| `player_end_units` | the same at the end of the script |
| `first_tick_over_1_unit` | the first tick on which the player was more than 1 unit away |

## one-part-off.csv

65 scripts with `sar_rng_fix 1` and one part switched off, under Proton on AMD. It has a row for each playback that was not
correct; a script that is not listed for a part played correctly.

| Column | Meaning |
|---|---|
| `playback` | 1 = first after launching the game, 2 = second |
| `first_different_tick` | the first tick with any difference |
| `player_max_units`, `player_end_units` | distance of the player to the correct playback: largest, and at the end |
| `entity_max_units`, `entity`, `entity_tick` | the object that was furthest off, and when |
