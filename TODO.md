# TODO

## Seeker 5: onboarding (started 2026-12-31)

- [x] Back up the config as received (Betaflight 2025.12.2).
- [x] Flash Betaflight 2026.6.2, restore the config, standard switch layout, `report_cell_voltage = ON`.
- [x] Radio model `SEEKER5` (`model7.yml`, ELRS model ID 5), cloned from STELLAR.
- [ ] Select SEEKER5 on the radio, bind the receiver, set the packet rate in the ExpressLRS Lua, check it links.
- [ ] GPS detected with a battery in, gets a fix outdoors.
- [ ] Setup tab orientation check (nose down, roll right, yaw right).
- [ ] Receiver tab (LiPo in, props off, do not arm): sticks and AUX1-AUX6 move the right channels.
- [ ] Motors tab, props off: motor order and direction (props out).
- [ ] Erase the full blackbox flash, once the old logs are not needed.
- [ ] First hover in Angle mode.

## TBS Mojito GT: onboarding (started 2026-12-23)

- [x] Back up the config as received from the shop (INAV 9.1.0, TBS preset).
- [x] Standard switch layout, ANGLE mode added, `report_cell_voltage = ON`.
- [x] Radio model `MOJITO` (`model6.yml`, ELRS model ID 4), no mix on ch10, Li-ion battery alerts.
- [x] GPS fault fixed 2026-12-26: harness moved from the UART6 pads to UART2 (white to RX2, yellow to TX2); INAV shows the module and 29 satellites.
- [ ] Select MOJITO on the radio, set the packet rate and TX power in the ExpressLRS Lua, check it links.
- [ ] Receiver tab: sticks move the right channels. Modes tab: SD, SB and SA light the modes in the README table.
- [ ] Surface directions in MANUAL, prop off: stick back = all four up, stick left = left up and right down.
- [ ] Crow brake: find which yaw-stick side gives outers up and inners down.
- [ ] In ACRO, tilt the wing by hand: surfaces move against the tilt.
- [ ] Motor direction, prop off: clockwise seen from behind.
- [ ] Failsafe, prop off: radio off shows RTH in the OSD.
- [ ] O4 Pro: activated, OSD shows in the goggles.
- [x] Video power switch works (2026-12-26): disarmed, SC down turns the O4 Pro off and SC up brings it back. The O4 Pro is on the switchable 10 V supply.
- [ ] Video power switch, armed check (prop off): with SE down, SC down must leave the video on.
- [ ] Centre of gravity on the marks with the flight battery, slightly nose-heavy.
- [ ] Decide the Li-ion voltage limits in INAV (still LiPo: warning 3.5 V, minimum 3.3 V).
- [ ] Maiden: flight 1 servo autotrim (SA middle until disarmed), flight 2 autotune, save.

## Air75: onboarding (started 2026-12-21)

- [x] Back up the factory config (Betaflight 2026.6.0-alpha, BetaFPV build).
- [x] Standard switch layout, `feature TELEMETRY`, `report_cell_voltage = ON`.
- [x] Radio model `AIR75` (`model5.yml`, ELRS model ID 3), cloned from METEOR75.
- [x] Select AIR75 on the radio, bind the receiver, set the 2.4 GHz packet rate (250 Hz) in the ExpressLRS Lua, check it links (2026-12-21: 100%, -40 dBm at 100 mW).
- [x] Flash Betaflight 2026.6.2 (target `BETAFPVG473_V2`, analog OSD, Chirp) and restore the config.
- [ ] Setup tab orientation check (nose down, roll right, yaw right): proves `align_board_yaw = -45` on 2026.6.2.
- [ ] Receiver tab (LiPo in, props off, do not arm): sticks and AUX1-AUX6 move the right channels.
- [ ] Motors tab, props off: motor order and direction (props out).
- [ ] RxBt on the radio shows the cell voltage with a pack in; OSD and VTX channel (R8) show in the goggles.
- [ ] First hover in Angle mode.

## Meteor75 Pro: onboarding (started 2026-11-08)

- [x] Flash Betaflight 2026.6.2 with Chirp, target `BETAFPVG473` (needs the BOOT button for DFU).
- [x] Restore the migrated config, standard switch layout, `report_cell_voltage = ON`.
- [x] Radio model `METEOR75` (`model4.yml`, ELRS model ID 2), whoop main screen, battery alerts.
- [x] Chirp test setup on SA down, blackbox flash erased.
- [ ] Setup tab orientation check (nose down, roll right, yaw right): proves `align_board_yaw = 270`.
- [ ] Select METEOR75 on the radio, bind the receiver, set the 2.4 GHz packet rate in the ExpressLRS Lua, check it links.
- [ ] Switch to STELLAR and ROC7 once and check each still links on its own band.
- [ ] Receiver tab (LiPo in, props off, do not arm): sticks and AUX1-AUX6 move the right channels.
- [ ] Motors tab, props off: motor order and direction.
- [ ] First hover in Angle mode (D values were remapped to the new D-max scheme).
- [ ] Chirp test flight, Autotune import, then remove the test lines and erase the flash
      (same steps as STELLAR below).

## STELLAR25: chirp autotune (in progress, set up 2026-11-07)

Firmware has the Chirp build option and the test settings are on the quad (see
[stellar25/README.md](stellar25/README.md#autotune-chirp)). Blackbox flash is erased.

- [ ] Setup tab orientation check: nose down, roll right, yaw right all move the 3D model the same way.
- [ ] Fly the chirp test: Angle mode hover, SA down / wait for `CHIRP IS FINISHED` / SA up, three times (roll, pitch, yaw).
- [ ] Blackbox tab: *Save flash to file* (`.bbl`).
- [ ] Autotune tab: *Import* the `.bbl`, review the recommended gains before *Apply*.
- [ ] Remove the test settings and save:
      `set debug_mode = NONE`, `set blackbox_high_resolution = OFF`, `aux 8 0 0 900 900 0 0`, `aux 9 0 0 900 900 0 0`.
- [ ] Erase the blackbox flash, `diff all`, commit the new tune to `stellar25/diff-all.txt`.

## Radio: one-time ELRS band setup (done 2026-11-07, both models link)

- [x] Select model ROC7 (model ID 1): ExpressLRS Lua, set the 900 MHz packet rate used for ROC7. Confirm it links.
- [x] Select model STELLAR (model ID 0): ExpressLRS Lua, confirm the 2.4 GHz packet rate. Confirm it links.
- [x] Switch between the two models once more and check each still links without touching the Lua.

## ROC7: checks after the 2026.6.2 upgrade

- [ ] Setup tab orientation check (nose down, roll right, yaw right).
- [ ] Receiver tab (LiPo in, props off, do not arm): sticks and AUX1-AUX6 move the right channels.
- [ ] Motors tab, props off: motor order and direction unchanged (props out).
- [ ] GPS gets satellites outdoors; ESC telemetry shows RPM / temperature.
- [ ] First hover in Angle mode before flying the custom tune hard (D values were remapped to the new D-max scheme).

## STELLAR25: other open checks

- [ ] GPS gets satellites outdoors (BZ-121 on UART1).
- [ ] Hear the low-battery alert once (temporarily set L1 to 4.4 on the radio, then back to 3.5).
