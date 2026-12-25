# Repeating the tests

Apply `switches.patch` to the `sar_rng_fix` branch and build SAR. The patch is only for testing and is not part of the
proposed change. It adds one command:

```
sar_rng_fix_skip <part>[,<part>...]   // turns parts off; without a part, everything is on again
```

The names of the parts are in [examples.md](../examples.md).

1. Put `scripts/main/turret_blocker.p2tas` into `portal2/tas`.
2. Turn a part off and the fix on, for example `sar_rng_fix_skip cmdseed; sar_rng_fix 1`.
3. Play the script with `sar_tas_play turret_blocker`, and compare it with a playback where no part is off.

The numbers here come from a trace of the player and of the game's entities on every tick, compared bit by bit. SAR's own
`sar_trace_record` and `sar_trace_compare` show the same kind of differences.
