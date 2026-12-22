# NFC Business Card

A PCB business card with an NXP NT3H2111 NFC tag and a trace antenna: tap a phone and it opens my portfolio. Built for Hack Club's Hacker Card jam, designed in EasyEDA and assembled by JLCPCB.

<!-- photo:start -->
![NFC business card, front](docs/img/card-front.jpg)
<!-- photo:end -->

<!-- results:start -->
## Results

| Metric | Value | How measured |
|---|---|---|
| DRC | clean, 3 antenna/drill flags reviewed and explained | EasyEDA DRC |
| Minimum clearance | 0.69 mm | EasyEDA DRC |
| Read range | 4 cm max | iPhone 15, tapped many times while moving the phone further from the card; the longest distance that still opened the link, measured with a ruler |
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

| Ref | Part | Notes |
|---|---|---|
| U1 | NXP NT3H2111W0FHKH | NTAG I²C plus tag IC (LCSC C710403) |
| — | 48 × 48 mm trace coil | antenna on LA (pin 1) / LB (pin 8) |
| C1 | 220 nF, 0603 | VOUT decoupling |
| LED1 | 0805 yellow LED | lights from harvested field power |
| R1 | 47 Ω, 0603 | LED current limit |

SCL, SDA and FD are left unconnected: the card only needs the RF side, so nothing is wired to the I²C pins.

## Build and run

- `hardware/`: EasyEDA schematic and PCB source. Open them in EasyEDA Standard (File → Open → EasyEDA Source), then generate Gerbers, BOM and pick-and-place to order from JLCPCB. The phone number on the silkscreen is removed from the published PCB file.
- Write the URL with NXP TagWriter; check it with NXP TagInfo.

## Verification

- DRC, with antenna/drill flags explained.
- Read range with NXP TagInfo (5 taps).
- Tested on iPhone and Android.

## Photos and captures

### PCB render

![PCB render, front](docs/img/pcb-front.png)

### Schematic

![Schematic](docs/img/schematic.png)

<!-- phone tap photo goes here -->

## Credits

Based on Hack Club's Hacker Card jam.

## Repo layout

```
hardware/  EasyEDA schematic + PCB source
docs/img/  photo, PCB render, schematic
```
