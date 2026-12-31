# Inventory

What I own, whether it has a config in this repo or not. Last updated 2026-12-23.

## Craft

| Craft | Type | Video | Receiver | Firmware | Status |
|---|---|---|---|---|---|
| [STELLAR25](stellar25/) | 2.5 inch quad | DJI O4 (moved from the Seeker 5) | ELRS 2.4 GHz | Betaflight 2026.6.2 | Enrolled |
| [ROC7](roc7/) | 7 inch quad | | ELRS 900 MHz | Betaflight 2026.6.2 | Enrolled |
| [Meteor75 Pro](meteor75/) | 75 mm whoop, 1S | DJI O4 Lite (moved from the Mobula8) | ELRS 2.4 GHz | Betaflight 2026.6.2 | Enrolled |
| [Air75](air75/) | 75 mm whoop, 1S | Analog, 5.8 GHz | ELRS 2.4 GHz | Betaflight 2026.6.2 | Enrolled |
| [DeepSpace Seeker 5](seeker5/) | 5 inch quad | None (its O4 is on the STELLAR25) | CRSF, link not tested yet | Betaflight 2026.6.2 | Enrolled. Bind and GPS check still to do |
| Mobula8 | 85 mm whoop | None (its O4 Lite is on the Meteor75 Pro) | | | Not enrolled |
| Flywoo Firefly 18 V3 | 1.8 inch quad | None | | | Not enrolled |
| [TBS Mojito GT](mojito-gt/) | 130 cm flying wing, 6S | DJI O4 Pro | BetaFPV SuperX Gemini Xross Mono (ELRS 2.4 GHz / 915 MHz), bound on 2.4 GHz | INAV 9.1.0 | Enrolled. GPS fixed 2026-12-26; bench checks and maiden still to do |

"Enrolled" means the craft has a folder here with its config, and a model on the radio.

### TBS Mojito GT parts

| Part | Item |
|---|---|
| Airframe | TBS Mojito GT Kit |
| Flight controller | TBS Lucid H7 OEM (target `TBS_LUCID_H7_OEM`) |
| Power board | TBS Lucid Wing V2 PDB |
| ESC | TBS Lucid 12S 90A |
| Motor and prop | TBS Mojito GT 2826 1000 kv, GF 8x6R (CW) |
| Servos | 2 x Servo 10L / 10R (inner), 2 x Servo 32L / 32R (outer) |
| GPS | TBS M10 GPS GLONASS |
| Video | DJI O4 Pro Air Unit |
| Receiver | BetaFPV SuperX ELRS Gemini Xross Mono |

Battery limits from the TBS manual: 6S 3,600 to 13,000 mAh, at most 70 x 50 x 230 mm.

## Batteries

| Qty | Pack | Chemistry | Brand |
|---|---|---|---|
| 2 | 6S1P 4000 mAh | Li-ion | Dogcom |
| 1 | 6S2P 8000 mAh | Li-ion | Dogcom |
| 2 | 6S 2200 mAh | LiPo | Dogcom |
| 2 | 6S 1550 mAh | LiPo | Dogcom |
| 6 | 1S 580 mAh | LiPo | LAVA |

## Radio and goggles

| Item | Notes |
|---|---|
| RadioMaster TX15 | EdgeTX, internal ELRS module (LR1121, 2.4 GHz or 900 MHz). RF module replaced under warranty, December 2026 |
| DJI Goggles 3 | With the [tinkerglass](https://github.com/tinkerglass-org/tinkerglass) Analog FPV mod for the analog Air75 |
