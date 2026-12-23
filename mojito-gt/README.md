# TBS Mojito GT

TBS Mojito GT, a 130 cm FPV flying wing on 6S with one pusher motor. Assembled by the shop,
received 2026-12-23. This craft runs **INAV**, not Betaflight.

**Not flyable yet: the GPS is not detected (see [GPS fault](#gps-fault)).**

## Hardware

| Part | Detail |
|---|---|
| Flight controller | TBS Lucid H7 OEM on a TBS Lucid Wing V2 PDB. INAV target `TBS_LUCID_H7_OEM` |
| Sensors | Gyro and accelerometer MPU6000, barometer DPS310. No compass. `align_board_roll = -1800`, `align_board_yaw = -900` |
| ESC and motor | TBS Lucid 12S 90A, DShot300, on output S9. TBS Mojito GT 2826 1000 kv, GF 8x6R (CW) pusher prop |
| Servos | S1 / S2 outer elevons (left / right), S3 / S4 inner flaperons (left / right) |
| GPS | TBS M10 GPS GLONASS on UART2, 115200 |
| Receiver | BetaFPV SuperX ELRS Gemini Xross Mono, CRSF on UART6. Bound on **2.4 GHz**. Radio model ID 4 on the TX15 internal module |
| Video | DJI O4 Pro on UART3, MSP DisplayPort, `osd_video_system = DJI_NATIVE` (53 x 20) |
| Battery | 6S, 3,600 to 13,000 mAh, at most 70 x 50 x 230 mm (TBS manual). Voltage limits in INAV are still the LiPo defaults (warning 3.5 V, minimum 3.3 V per cell) |
| Blackbox | SD card slot, no card fitted |

## Firmware

INAV **9.1.0** for `TBS_LUCID_H7_OEM`, with the official TBS preset
([`tbs-mojito-gt-inav-9.txt`](https://www.team-blacksheep.com/media/files/tbs-mojito-gt-inav-9.txt))
pasted into the CLI. Manual:
[TBS Mojito GT](https://www.team-blacksheep.com/media/files/tbs-mojito-gt-manual.pdf).

[`diff-all.txt`](diff-all.txt) is the current config. The config exactly as the shop handed it
over is in [`archive/`](archive/2026-12-23_inav-9.1.0_as-received_diff-all.txt).

What differs from the TBS preset:

| Setting | TBS preset | Now | Set by |
|---|---|---|---|
| Channel map | TAER | AETR (the INAV default) | Shop |
| Servo centres 1 to 4 | 1500 | 1580 / 1590 / 1480 / 1560 | Shop |
| Accelerometer calibration | none | done | Shop |
| Modes | TBS layout | Standard layout below, ANGLE added | Me |
| `report_cell_voltage` | OFF | ON, so the radio shows volts per cell | Me |

## Modes

Same switches as the quads, with wing modes in the matching places.

| Switch | Channel | Up | Middle | Down |
|---|---|---|---|---|
| SE | ch5, AUX1 | disarmed | | ARM |
| SA | ch6, AUX2 | | SERVO AUTOTRIM | AUTO TUNE |
| SB | ch7, AUX3 | | NAV CRUISE | NAV RTH |
| SC | ch8, AUX4 | | | |
| SD | ch9, AUX5 | MANUAL | ACRO (no mode) | ANGLE |
| SF | ch10, AUX6 | not sent by the radio model | | |

```
aux 0 0 0 1500 2100    # ARM              AUX1
aux 1 12 4 900 1300    # MANUAL           AUX5 up
aux 2 53 2 1300 1700   # NAV CRUISE       AUX3 middle
aux 3 10 2 1700 2100   # NAV RTH          AUX3 down
aux 4 21 1 1700 2100   # AUTO TUNE        AUX2 down
aux 5 37 1 1300 1700   # SERVO AUTOTRIM   AUX2 middle
aux 6 47 5 2050 2100   # USER1 (VSW rail)          AUX6, TBS preset
aux 7 48 5 900 2100    # USER2 (camera, always on) AUX6, TBS preset
aux 8 57 5 2050 2100   # USER3 (cuts VTX power)    AUX6, TBS preset
aux 9 1 4 1700 2100    # ANGLE            AUX5 down
```

In an INAV `aux` line the third number is the AUX channel counted from 0: 0 is AUX1 (ch5),
4 is AUX5 (ch9).

**ch10 high cuts the video transmitter power** (USER3, meant for bench cooling). On the quads SF
feeds ch10, so the MOJITO radio model has no mix on ch10. Do not power the wing with another
model selected and press SF.

The yaw stick is crow braking (`smix 8` to `11`, raw yaw stick input). One direction gives outer
surfaces up and inner down; the other gives the reverse. Check on the bench which side is the
brake and only use that side.

Failsafe is `RTH`. Auto-launch (`feature FW_LAUNCH`) is on: 2000 launch, 1300 cruise, 1150 minimum throttle.

### Autotrim and autotune

From the INAV 9.1.0 source, not the TBS manual:

- **SERVO AUTOTRIM** applies new servo centres after 2 s, but restores the old ones if the switch
  goes off while armed. Keep SA in the middle until landed and disarmed; it saves at disarm.
- **AUTO TUNE** keeps its gains when switched off. Save after landing, before unplugging.
- Going from middle to down on SA leaves autotrim, so the two need separate flights.
- Continuous trim (`feature FW_AUTOTRIM`) is off on purpose: it also trims during a slow approach.

## Radio

`MOJITO`, `model6.yml` on the TX15 (EdgeTX 3.0.0), a clone of STELLAR. Copy in
[`radio-model.yml`](radio-model.yml).

- ELRS model ID 4. Set the packet rate and TX power once in the ExpressLRS Lua.
- No mix on ch10 (see above).
- Battery call-outs for Li-ion, per cell: voice below 3.3 V, haptic below 3.1 V, warning tone
  below 3.0 V, quiet with no pack.
- Voice on switch: manual (SD up), acro (SD middle), cruise (SB middle), rth (SB down), armed (SE).

## GPS fault

Found 2026-12-23, open.

- The module has power and its red LED blinks (it has a fix).
- INAV reports `GPS=UNAVAILABLE`, `HW Version: Unknown`, on USB and on battery.
- `gpspassthrough` on UART2 gave 0 bytes in 18 s.
- Moving the GPS function to UART4, UART5, UART7 and UART8 in turn found nothing either.

So the GPS data wire does not reach the flight controller. Per the manual the white wire goes to
the RX2 pad and yellow to TX2 on the underside of the PDB. Without GPS there is no RTH, no
NAV CRUISE and no failsafe return.

## Before the first flight

Propeller off for every bench check. The list is in [TODO.md](../TODO.md).
