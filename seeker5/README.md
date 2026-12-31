# DeepSpace Seeker 5

Onboarded 2026-12-31 on Betaflight 2025.12.2, upgraded the same day to 2026.6.2.

## Hardware

| Part | Detail |
|---|---|
| Flight controller | TBS Lucid Pro FC. Betaflight target `TBS_LUCID_PRO_FC`, AT32F435M |
| Sensors detected | Gyro and accelerometer (MPU6000), barometer (BMP388) |
| Compass | None |
| Receiver | CRSF on UART5. Radio model ID 5 on the TX15 internal module. Link not tested yet |
| GPS | UART7. **Not detected on USB power** (2026-12-31); recheck with a battery in |
| Video | None fitted (its O4 is on the STELLAR25). UART3 is still set for MSP DisplayPort |
| ESCs | DShot600 bidirectional, props out (`yaw_motors_reversed = ON`) |
| Board alignment | `align_board_roll = 180`, `align_board_yaw = 0` (the board default is 180) |
| Blackbox | 8 MB flash, **full** (2026-12-31) |

## Firmware

Betaflight **2026.6.2**, cloud build:

| Option | Value |
|---|---|
| Radio protocol | CRSF |
| Telemetry protocol | Automatically included |
| OSD protocol | Digital |
| Motor protocol | DSHOT |
| Other options | Acro Trainer, Altitude Hold, Chirp, GPS, LED Strip, Pin IO, Position Hold, VTX |

Flashed with `dfu-util`. CLI `bl` enters DFU on this board; macOS may ask to allow the accessory first.

`d_max_gain = 37` and `d_max_advance = 20` are set on purpose. They were the defaults the tune was
flown on in 2025.12.2; 2026.6.2 changed them to 0 and 35.

## Modes

Standard layout shared with every quad, see [the root README](../README.md#standard-switch-layout).
Position Hold has no compass here: it needs GPS to work out the heading from a stretch of straight
forward flight first.

On signal loss the quad goes to GPS Rescue (`failsafe_procedure = GPS-RESCUE`). Rescue values are the
Betaflight defaults: return altitude 30 m, 7.5 m/s, minimum start distance 15 m. Arming without a GPS
fix is allowed (`gps_rescue_allow_arming_without_fix = ON`), and then rescue has no home to return to.

## Radio (EdgeTX)

RadioMaster TX15, model `SEEKER5` = `MODELS/model7.yml` on the SD card, copy in
[`radio-model.yml`](radio-model.yml). Cloned from STELLAR: same channel map and LiPo battery alerts.
Model ID 5.

## Archive

[`archive/as-received_BF2025.12.2_diff-all.txt`](archive/as-received_BF2025.12.2_diff-all.txt): the config before any change.
