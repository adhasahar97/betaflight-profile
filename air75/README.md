# Air75

BetaFPV Air75, 1S analog whoop (craft name `AIR75 F`). Onboarded 2026-12-21 on BetaFPV's factory
firmware (Betaflight 2026.6.0-alpha), upgraded the same day to 2026.6.2.

## Hardware

| Part | Detail |
|---|---|
| Flight controller | BetaFPV G473 V2. Betaflight target `BETAFPVG473_V2`, STM32G474 |
| Gyro | ICM42622P, `align_board_yaw = -45` (factory) |
| Barometer, GPS, compass | None |
| Blackbox | 16 MB onboard flash (`blackbox_device = SPIFLASH`) |
| Receiver | ExpressLRS **2.4 GHz**, CRSF on UART3. Radio model ID 3 on the TX15 internal module |
| Video | Analog VTX, SmartAudio on UART2, OSD chip MAX7456 (30 x 13, NTSC). Channel R8 (5917 MHz). 200 mW for outdoor flying, 25 mW until the first arm (factory: R3, 25 mW) |
| ESCs | DShot300 bidirectional, 12-pole motors, `yaw_motors_reversed = ON` (props out) |
| Battery | 1S LiHV (`vbat_max_cell_voltage = 440`, warning 3.45 V), current sensor on (`ibata_scale = 750`, `ibata_offset = -600`) |

## Firmware

Betaflight **2026.6.2**, cloud build for `BETAFPVG473_V2`:

| Option | Value |
|---|---|
| Radio protocol | CRSF |
| Telemetry protocol | Automatically included |
| OSD protocol | Analog |
| Motor protocol | DSHOT |
| Other options | Acro Trainer, Altitude Hold, Chirp, LED Strip, VTX |

Altitude Hold has no barometer to work with on this quad; it is only in the build to match the
others. The CLI `bl` command reboots this board into DFU (`DFU in FS Mode`), no BOOT button needed.

## Migration: factory 2026.6.0-alpha to 2026.6.2 (done 2026-12-21)

The quad shipped with BetaFPV's own build, Betaflight 2026.6.0-alpha (Apr 15 2026, `norevision`).
Its config is in `archive/`: the untouched factory
[`dump`](archive/2026-12-21_bf-2026.6.0-alpha_factory-dump.txt) and the
[`diff all`](archive/2026-12-21_bf-2026.6.0-alpha_diff-all.txt) taken after the switch layout and
telemetry changes.

That `diff all` restored onto 2026.6.2 with no errors; every setting name exists unchanged. A
setting-by-setting comparison of the two full dumps (539 settings in common) found one tune value
whose default differs between the builds:

| Setting | Factory build default | 2026.6.2 default | Now |
|---|---|---|---|
| `d_max_advance` | 20 | 35 | 20, set explicitly to keep BetaFPV's tune as shipped |

The other differences are defaults that do not matter here: the autopilot (`ap_*`) values, the
positions of OSD elements that are switched off, and one new default-on OSD warning
(`osd_warn_bitmask`). `feature LED_STRIP` is on because the build includes LED Strip.

## Modes

Standard layout shared with every quad, see [the root README](../README.md#standard-switch-layout).
No GPS and no barometer, so GPS RESCUE, ALT HOLD and POS HOLD are left out and SB does nothing.

| Mode | Channel | Range | Radio switch (TX15) |
|---|---|---|---|
| ARM | AUX1 (ch5) | 1700-2100 | SE down |
| BEEPER | AUX4 (ch8) | 1700-2100 | SC down |
| HORIZON | AUX5 (ch9) | 1300-1700 | SD middle |
| ANGLE | AUX5 (ch9) | 1700-2100 | SD down (SD up = Acro) |
| FLIP OVER AFTER CRASH (turtle) | AUX6 (ch10) | 1700-2100 | SF, hold |

Changed 2026-12-21 from the factory layout:

| Mode | Factory | Now |
|---|---|---|
| ANGLE | AUX2 low (`aux 1 1 1 900 1300`) | AUX5 down (`aux 1 1 4 1700 2100`) |
| HORIZON | AUX2 middle (`aux 2 2 1 1300 1700`) | AUX5 middle (`aux 2 2 4 1300 1700`) |
| TURTLE | AUX3 high (`aux 4 35 2 1700 2100`) | AUX6 (`aux 4 35 5 1700 2100`) |

ARM and BEEPER were already on the standard channels. Failsafe: Betaflight default (drop).

## Telemetry

`feature TELEMETRY` (off from the factory; without it the radio reads 0 V) and
`report_cell_voltage = ON`, both set 2026-12-21. `beacon RX_LOST` and `beacon RX_SET` were on.

## Radio (EdgeTX)

RadioMaster TX15, model `AIR75` = `MODELS/model5.yml` on the SD card, copy in
[`radio-model.yml`](radio-model.yml). Cloned 2026-12-21 from METEOR75: same channel map, whoop
main screen and 1S battery alerts (voice from 3.6 V/cell, buzz from 3.5 V, warning tone at
3.3 V, quiet with no pack). ELRS model ID 3 (2.4 GHz).

Restore: radio in USB Storage mode, copy `radio-model.yml` to `MODELS/model5.yml`, eject.

## Tune

BetaFPV's factory tune, PID profile `GF 1614`, sliders on (master 85), carried over to 2026.6.2
unchanged. Rates: Actual-style
factory values, super rate 75 / 75 / 70, expo 10 / 10 / 5. Unchanged.
