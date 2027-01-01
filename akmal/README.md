# Akmal

A friend's Stellar 25, matched to my [STELLAR25](../stellar25/) on 2027-01-01. Not my craft.

## Hardware

| Part | Detail |
|---|---|
| Flight controller | DeepSpace H7 AIO. Betaflight target `DEEPSPACEH7AIO` (came with the maker's own `DSH743AIO`), STM32H743, ICM42688P gyro, DPS310 barometer |
| GPS | u-blox M10 on UART6 |
| Receiver | CRSF on UART4. Link not tested |
| Video | MSP DisplayPort on UART1 |

GPS and video are on swapped UARTs compared with my STELLAR25. **Never paste one quad's full config
on the other**: the boards differ.

## Firmware

Betaflight **2026.6.2**, cloud build, target `DEEPSPACEH7AIO`, same options as my STELLAR25.
Flashed 2027-01-01 from the maker's 2025.12.5 build (`DSH743AIO`). Checked before flashing that it is the
same board: every pin in use is the same, and the old custom gyro angle (yaw 90.0) equals the new fixed CW90.

- The maker's 2025.12.5 build is not on the official build server. A full copy of the chip is kept
  outside this repo.
- `ibata_scale = 250` is the maker's value for this board; the official default is 400.
- H743 mass erase takes longer than dfu-util waits, so it reports `MASS_ERASE get_status`. Read the chip
  back: if it is blank, carry on with the write.

## Radio

Akmal flies with his own radio, so there is no model for it on my TX15. It must send (AETR order):

| Channel | Low | Middle | High |
|---|---|---|---|
| ch5 | disarmed | | ARM |
| ch7 | off | ALT HOLD + POS HOLD | GPS RESCUE |
| ch8 | off | off | BEEPER |
| ch9 | ACRO | HORIZON | ANGLE |
| ch10 | off | off | TURTLE |

## Matched to my STELLAR25

- Switches: the [standard layout](../README.md#standard-switch-layout). **ARM moved from AUX1 low (900-1200)
  to AUX1 high (1700-2100)**, so the arm switch works the other way round from before.
- Rates, OSD layout, cell voltage telemetry, lost-signal beeper, assisted crash flip.

## Different on purpose

`gps_rescue_allow_arming_without_fix = OFF` (the default; my STELLAR25 has it ON). It will not arm until GPS is
ready, so there is always a home point. Without one GPS Rescue cannot fly home: the switch does not start it, and
on a lost radio link the quad comes down where it is.

Not affected by [betaflight#15960](https://github.com/betaflight/betaflight/issues/15960) (in-air disarm): that needs a build with the
`FLIGHT_PLAN` option, which none of my builds use. Do not add it until that issue is fixed.

## Kept as it was

- PID tune. My STELLAR25's gains are much higher and were made for another board and loop rate.
- Ports, board alignment, motor protocol, current sensor, accelerometer calibration, battery limits.
- The chirp test lines on my STELLAR25 are temporary and were not copied.

## Archive

[`archive/as-received_BF2025.12.5_diff-all.txt`](archive/as-received_BF2025.12.5_diff-all.txt): the config before any change.
