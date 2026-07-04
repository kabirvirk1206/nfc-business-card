# nfc-business-card

A PCB business card with an NXP NT3H2111 NFC tag and a trace antenna: tap a phone and it opens my portfolio. Built for Hack Club's Hacker Card jam, designed in EasyEDA and assembled by JLCPCB.

<!-- photo:start -->
<!-- photo:end -->

<!-- results:start -->
<!-- results:end -->

## How it works

- **Antenna on LA/LB.** A trace coil around the card; the inner end crosses out on a via and a bottom-layer trace.
- **Powered by the phone.** VCC tied to VOUT with 220 nF to GND; an LED + resistor from VOUT lights from harvested field power.
- **NDEF URL record** written with NXP TagWriter, left unlocked so the link can change.
- **Art.** Front: name, an Elder Futhark rune line, GitHub, LinkedIn, phone and email rows, a fading pentagon tiling and the NFC symbol. Back: the NFC logo in the soldermask.

## Specs

| Item | Value |
|---|---|
| Size | 88.9 × 50.8 mm |
| Thickness | 1.0 mm |
| Finish | black mask, HASL silver art |
| Chip | NXP NT3H2111 |
| Assembly | JLCPCB |

## Hardware

| Part | Notes |
|---|---|
| NT3H2111 | NFC tag IC |
| PCB trace antenna | on LA/LB |
| LED + resistor | field-power indicator |
| 220 nF | VOUT decoupling |

## Build and run

- `hardware/`: EasyEDA source, schematic PDF, Gerbers, BOM and pick-and-place, ready to order from JLCPCB.
- Write the URL with NXP TagWriter; check it with NXP TagInfo.

## Verification

- DRC, with antenna/drill flags explained.
- Read range with NXP TagInfo (5 taps).
- Tested on iPhone and Android.

## Photos and captures

<!-- front of the card, phone tapping it, handing it over -->

## Credits

Based on Hack Club's Hacker Card jam.

## Repo layout

```
hardware/  EasyEDA source, schematic PDF, Gerbers, BOM, pick-and-place
art/       front/back images
docs/      photos, read-range results
```
