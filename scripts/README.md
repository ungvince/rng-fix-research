# Test scripts

136 scripts in three groups. 128 of them make up the results in the [README](../README.md).

Copy a script to `portal2/tas` and play it with `sar_tas_play <name>`. Scripts that begin with `start save` or `start next save` need a
save file. The saves and custom maps are not in this repository.

## main

The scripts that were tested most: 16 playbacks on each PC.

| Script | Author | Start | Notes |
|---|---|---|---|
| [Future-Starter_1882](main/Future-Starter_1882.p2tas) | sear | `map sp_a1_intro6` |  |
| [Future-Starter_1882_raw](main/Future-Starter_1882_raw.p2tas) | sear | `map sp_a1_intro6` | the same run as raw inputs |
| [inconsistency_simplest_7](main/inconsistency_simplest_7.p2tas) | Krzyhau | `map inconsistency_simplest_7` | needs a custom map (not included) |
| [laser_seg1](main/laser_seg1.p2tas) | Archer | `map sp_a4_laser_platform` |  |
| [laser_seg1_raw](main/laser_seg1_raw.p2tas) | Archer | `map sp_a4_laser_platform` |  |
| [laser_seg1_tools](main/laser_seg1_tools.p2tas) | Archer | `map sp_a4_laser_platform` | the same map with TAS tools |
| [laser_seg2](main/laser_seg2.p2tas) | Archer | `save laser-p-seg1` | needs a save (not included); not part of the results |
| [laser_seg2_raw](main/laser_seg2_raw.p2tas) | Archer | `save laser-p-seg1` | needs a save (not included) |
| [turret-intro_test](main/turret-intro_test.p2tas) | rudko | `save turret_rng_test` | needs a save (not included) |
| [turret_blocker](main/turret_blocker.p2tas) | Archer | `map sp_a2_turret_blocker` | needs nothing: start here |
| [turret_blocker_rec](main/turret_blocker_rec.p2tas) | Archer | `map sp_a2_turret_blocker` | `turret_blocker` with a declared demo recording |
| [week97_main](main/week97_main.p2tas) | derdilla | `map workshop/2149964884853875424/1698027692` | needs the workshop map in its `start` line |

## nosla

The map scripts of the community's NoSLA full-game TAS, unchanged. **They belong to their authors.** "Consistency" is what the
authors wrote in the script, from playing it without the fix. They were tested with `sar_record_at 1; sar_autorecord -1`.

| Script | Authors | Consistency | Start | Tested |
|---|---|---|---|---|
| [bomb-flings_2086](nosla/bomb-flings_2086.p2tas) | sear, szeimartin, lucasskywalker | 80% | `map sp_a3_bomb_flings` | yes |
| [bridge-intro_2162](nosla/bridge-intro_2162.p2tas) | Burger40 | 80% | `map sp_a2_bridge_intro` | uses `rngmanip`, which `sar_rng_fix 1` refuses |
| [bridge-the-gap_1634](nosla/bridge-the-gap_1634.p2tas) | Burger40, szeimartin, Blender09 | 70% | `map sp_a2_bridge_the_gap` | yes |
| [catapult-intro_1886](nosla/catapult-intro_1886.p2tas) | Burger40 | 50% | `map sp_a2_catapult_intro` | yes |
| [cave-johnson_1294](nosla/cave-johnson_1294.p2tas) | sear, Blenderiste09, szeimartin | 100% | `save sp_a3_03` | yes |
| [ceiling-button_1576](nosla/ceiling-button_1576.p2tas) | Burger40 | 5% (sometimes succeeds but 2 ticks slower) | `map sp_a4_tb_trust_drop` | yes |
| [ceiling-catapult_2328](nosla/ceiling-catapult_2328.p2tas) | AMJ, Can't Even, szeimartin | 30% | `map sp_a2_sphere_peek` | yes |
| [column-blocker_2014](nosla/column-blocker_2014.p2tas) | szeimartin, Can't Even | 30% | `map sp_a2_column_blocker` | yes |
| [container-ride_19987](nosla/container-ride_19987.p2tas) | AMJ | 30% | `map sp_a1_intro1` | yes |
| [conversion-intro_1648](nosla/conversion-intro_1648.p2tas) | Can't Even, Krzyhau, sear (reference) | 40% (Jumping out of the elevator) | `map sp_a3_portal_intro` | yes |
| [core_12552](nosla/core_12552.p2tas) | AMJ, mlugg | ~50% | `next save sp_a2_core_pre` | needs a save that was not available |
| [crazy-box_2068](nosla/crazy-box_2068.p2tas) | AMJ | - | `map sp_a3_crazy_box` | yes |
| [cube-momentum_1494](nosla/cube-momentum_1494.p2tas) | lucasskywalker | 100% | `map sp_a1_intro5` | yes |
| [dual_lasers_1298](nosla/dual_lasers_1298.p2tas) | szeimartin, Burger40 | 100% | `map sp_a2_dual_lasers` | yes |
| [escape_2256](nosla/escape_2256.p2tas) | Burger40 | 90% | `save sp_a2_bts2` | yes |
| [finale-1_3088](nosla/finale-1_3088.p2tas) | AMJ | 100% | `map sp_a4_finale1` | yes |
| [finale-2_2068](nosla/finale-2_2068.p2tas) | Burger40, Krzyhau | 100% | `next save sp_a4_finale2_pre` | yes |
| [finale-3_1002](nosla/finale-3_1002.p2tas) | rainbow | 100% | `save sp_a4_finale3` | yes |
| [finale-4_9183](nosla/finale-4_9183.p2tas) | Can't Even, Krzyhau | ~2% | `next save sp_a4_finale4_pre` | yes |
| [fizzler-intro_982](nosla/fizzler-intro_982.p2tas) | sear | 100% | `map sp_a2_fizzler_intro` | yes |
| [funnel-catch_1946](nosla/funnel-catch_1946.p2tas) | Burger40 | 40% | `map sp_a4_tb_catch` | yes |
| [funnel-intro_1574](nosla/funnel-intro_1574.p2tas) | Burger40 | 8% | `map sp_a4_tb_intro` | does not load: `strafe` without a value in line 22 |
| [future-starter_1892](nosla/future-starter_1892.p2tas) | Can't Even, Burger40 | 20% | `map sp_a1_intro6` | yes |
| [incinerator_3154](nosla/incinerator_3154.p2tas) | Can't Even | 100% | `map sp_a2_intro` | yes |
| [jailbreak_2220](nosla/jailbreak_2220.p2tas) | Burger40 | 95% | `map sp_a2_bts1` | yes |
| [laser-catapult_1802](nosla/laser-catapult_1802.p2tas) | Burger40 | 100% | `map sp_a4_laser_catapult` | yes |
| [laser-chaining_1510](nosla/laser-chaining_1510.p2tas) | Can't Even, szeimartin | 75% (somehow) | `map sp_a2_laser_chaining` | yes |
| [laser-intro_1088](nosla/laser-intro_1088.p2tas) | AMJ, Blenderiste09 | 100% | `map sp_a2_laser_intro` | yes |
| [laser-over-goo_1602](nosla/laser-over-goo_1602.p2tas) | Blenderiste09, szeimartin, Burger40 | 100% | `map sp_a2_laser_over_goo` | yes |
| [laser-platform_1498](nosla/laser-platform_1498.p2tas) | szeimartin | 3% | `map sp_a4_laser_platform` | yes |
| [laser-relays_szei_1696](nosla/laser-relays_szei_1696.p2tas) | not named in the file | - | `save sp_a2_laser_relays` | yes |
| [laser-vs-turret_1740](nosla/laser-vs-turret_1740.p2tas) | sear | 25% | `map sp_a2_laser_vs_turret` | yes |
| [long-fall_4658](nosla/long-fall_4658.p2tas) | AMJ | 100% (it's Long Fall) | `map sp_a3_00` | yes |
| [neurotoxin-sabotage_2668](nosla/neurotoxin-sabotage_2668.p2tas) | szeimartin | 1% (could be lower) | `save sp_a2_bts5` | needs a save that was not available |
| [pit-flings_1836](nosla/pit-flings_1836.p2tas) | sear | 100% | `map sp_a2_pit_flings` | yes |
| [polarity_1108](nosla/polarity_1108.p2tas) | sear, Blenderiste09, Burger40 | 100% | `map sp_a4_tb_polarity` | yes |
| [portal-carousel_1964](nosla/portal-carousel_1964.p2tas) | Can't Even, szeimartin | 15% | `map sp_a1_intro2` | yes |
| [portal-gun_1732](nosla/portal-gun_1732.p2tas) | Blenderiste09 | 70% | `map sp_a1_intro3` | yes |
| [potatos_1526](nosla/potatos_1526.p2tas) | Can't Even, Krzyhau, szeimartin (Reference) | 10% | `map sp_a3_transition01` | yes |
| [propulsion-catch_3058](nosla/propulsion-catch_3058.p2tas) | Burger40, szeimartin | 44% (11/25) | `save sp_a4_speed_tb_catch` | yes |
| [propulsion-flings_1930](nosla/propulsion-flings_1930.p2tas) | szeimartin, Burger40 | 2% | `map sp_a3_speed_flings` | yes |
| [propulsion-intro_1564](nosla/propulsion-intro_1564.p2tas) | Can't Even, baister09 | 100% (possible inconsistency with elevator) | `map sp_a3_speed_ramp` | yes |
| [pull-the-rug_1420](nosla/pull-the-rug_1420.p2tas) | szeimartin | 100% | `map sp_a2_pull_the_rug` | yes |
| [repulsion-intro_2450](nosla/repulsion-intro_2450.p2tas) | szeimartin | 90% | `map sp_a3_jump_intro` | yes |
| [repulsion-polarity_1946](nosla/repulsion-polarity_1946.p2tas) | Krzyhau | 2% with rngmanip, <0.1% without | `map sp_a4_jump_polarity` | uses `rngmanip`, which `sar_rng_fix 1` refuses |
| [ricochet_1508](nosla/ricochet_1508.p2tas) | lucasskywalker | 5% | `map sp_a2_ricochet` | yes |
| [secret-panel_1192](nosla/secret-panel_1192.p2tas) | AMJ, szeimartin | 100% | `map sp_a1_intro7` | yes |
| [smooth-jazz_1306](nosla/smooth-jazz_1306.p2tas) | Burger40, Krzyhau, Can't Even | 10% | `map sp_a1_intro4` | yes |
| [stop-the-box_1840](nosla/stop-the-box_1840.p2tas) | sear, Burger40 | 64% (16/25) | `map sp_a4_stop_the_box` | yes |
| [test_5562](nosla/test_5562.p2tas) | Burger40 | ??% (TODO verify script) | `map sp_a4_intro` | yes |
| [three-gels_3274](nosla/three-gels_3274.p2tas) | szeimartin, Krzyhau | ~5% with rngmanip? | `next save sp_a3_end_pre` | uses `rngmanip`, which `sar_rng_fix 1` refuses |
| [triple-laser_1230](nosla/triple-laser_1230.p2tas) | Krzyhau | 20% | `map sp_a2_triple_laser` | yes |
| [trust-fling_2724](nosla/trust-fling_2724.p2tas) | AMJ, szeimartin, Burger40 | 40% | `map sp_a2_trust_fling` | yes |
| [tube-ride_3104](nosla/tube-ride_3104.p2tas) | mlugg | 100% (it's Tube Ride) | `map sp_a2_bts6` | yes |
| [turret-factory_2962](nosla/turret-factory_2962.p2tas) | Blenderiste09 | 40% | `save sp_a2_bts3` | yes |
| [turret-intro_428](nosla/turret-intro_428.p2tas) | lucasskywalker | 1% to get the correct save | `map sp_a2_turret_intro` | yes |
| [turret-intro_672](nosla/turret-intro_672.p2tas) | lucasskywalker, szeimartin | 25% | `save turretboost` | yes |
| [turret-sabotage_3402](nosla/turret-sabotage_3402.p2tas) | Can't Even | 5% | `next save sp_a2_bts4` | needs a save that was not available |
| [underground_3490](nosla/underground_3490.p2tas) | rainbow | 100% | `map sp_a3_01` | yes |
| [wakeup_9038](nosla/wakeup_9038.p2tas) | Burger40 | 100%\* | `next save sp_a1_wakeup_pre` | yes |
| [wall-button_2386](nosla/wall-button_2386.p2tas) | Burger40, Blenderiste09 | 20% | `map sp_a4_tb_wall_button` | yes |

## maps

One script for each of 63 single-player maps, all with the same 400 ticks of walking, jumping, ducking and looking around. They do not
solve anything. They check that every map starts and runs the same way every time.
