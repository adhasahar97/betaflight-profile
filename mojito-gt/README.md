# TBS Mojito GT

TBS Mojito GT, a 130 cm FPV flying wing on 6S with one pusher motor. Assembled by the shop,
received 2026-12-23. This craft runs **INAV**, not Betaflight.

GPS working since 2026-12-26 (see [GPS fault](#gps-fault-fixed)). Bench checks in [TODO.md](../TODO.md) are still open.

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
| SC | ch8, AUX4 | | | Video power off (only while disarmed) |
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
aux 8 57 3 1700 2100   # USER3 (cuts VTX power)    AUX4 down, moved from AUX6
aux 9 1 4 1700 2100    # ANGLE            AUX5 down
```

In an INAV `aux` line the third number is the AUX channel counted from 0: 0 is AUX1 (ch5),
4 is AUX5 (ch9).

**SC down switches the video transmitter's power off** (USER3, for bench cooling), and only while
disarmed. The radio model sends SC on ch8 only when SE is up, so arming always turns the video
back on and SC cannot cut it in flight. The radio says "vtx off" when it takes effect. The air
unit needs several seconds to start again, so switch SC up and wait for the picture before
arming. In the TBS preset this was on ch10 at 2050 to 2100; the MOJITO radio model still has no
mix on ch10, and USER1 and USER2 are left on it as shipped.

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
- No mix on ch10. SC feeds ch8 only while SE is up (see above); L5 = SC down and SE up plays "vtxoff".
- Battery call-outs for Li-ion, per cell: voice below 3.3 V, haptic below 3.1 V, warning tone
  below 3.0 V, quiet with no pack.
- Voice on switch: manual (SD up), acro (SD middle), cruise (SB middle), rth (SB down), armed (SE).

## GPS fault (fixed)

Found 2026-12-23, fixed 2026-12-26.

- **Symptom:** the module had power and a fix (red LED blinking), but INAV reported
  `GPS=UNAVAILABLE`, `HW Version: Unknown`, on USB and on battery. `gpspassthrough` on UART2 gave
  0 bytes, and so did UART4, UART5, UART7 and UART8.
- **Cause:** the GPS harness (red 4V5, black GND, yellow, white) was soldered to the UART6 pads,
  the same two data lines as the receiver plug. The receiver held the RX6 line, so the GPS data
  never got through. A serial port serves one device; INAV does not allow GPS and serial RX on
  one port either.
- **Proof:** with the receiver unplugged and the GPS function moved to UART6, INAV detected a
  u-blox M10 (protocol 34.09) with 23 satellites.
- **Fix:** harness moved to the UART2 pads as in the manual (page 17: white to RX2, yellow to
  TX2). No config change. Checked 2026-12-26 on USB: `GPS=OK`, 29 satellites, HDOP 0.93.

Trap met while testing: turning serial RX off on a port makes INAV reset `receiver_type` to
`NONE`. Putting the port back is not enough; `set receiver_type = SERIAL` is needed too.

## Before the first flight

Propeller off for every bench check. The list is in [TODO.md](../TODO.md).
