# Akmal

A friend's Stellar 25, matched to my [STELLAR25](../stellar25/) on 2027-01-01. Not my craft.

## Hardware

| Part | Detail |
|---|---|
| Flight controller | `DSH743AIO` (manufacturer `DS`), STM32H743, ICM42688P gyro, DPS310 barometer |
| GPS | u-blox M10 on UART6 |
| Receiver | CRSF on UART4. Link not tested |
| Video | MSP DisplayPort on UART1 |

GPS and video are on swapped UARTs compared with my STELLAR25. **Never paste one quad's full config
on the other**: the boards differ.

## Firmware

Betaflight 2025.12.5, left as it came. The official build server has no `DSH743AIO` target
(checked 2027-01-01), so there is no matching 2026.6.2 build for it.

## Matched to my STELLAR25

- Switches: the [standard layout](../README.md#standard-switch-layout). **ARM moved from AUX1 low (900-1200)
  to AUX1 high (1700-2100)**, so the arm switch works the other way round from before.
- Rates, OSD layout, cell voltage telemetry, lost-signal beeper, assisted crash flip.
- `pos_hold_without_mag = ON`: 2025.12 needs it for Position Hold without a compass.

## Kept as it was

- PID tune. My STELLAR25's gains are much higher and were made for another board and loop rate.
- Ports, board alignment, motor protocol, current sensor, accelerometer calibration, battery limits.
- The chirp test lines on my STELLAR25 are temporary and were not copied.

## Archive

[`archive/as-received_BF2025.12.5_diff-all.txt`](archive/as-received_BF2025.12.5_diff-all.txt): the config before any change.
