<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/circuitforge-logo.png">
    <img alt="CIRCUITFORGE" src="docs/images/circuitforge-logo-claro.png" width="720">
  </picture>
</p>

# CIRCUITFORGE | RP2040 Development Board

A two-layer RP2040 development board for learning and prototyping embedded firmware. A seven-segment display, eight LEDs, four user buttons and a buzzer let you experiment with GPIO and timers without wiring a separate breadboard.

**Status:** Schematic and layout checked in KiCad. Prototype testing and firmware are not included.

## Board views

| Front | Back |
| :---: | :---: |
| <img src="docs/images/top.png" alt="Front PCB view showing component footprints, USB-C and GPIO/SWD header" width="460"> | <img src="docs/images/bottom.png" alt="Back PCB view showing the CircuitForge logo and header pin labels" width="460"> |

*These renders show the bare PCB from the included layout, not a manufactured board.*

## Hardware

| Function | Implementation |
| --- | --- |
| MCU, clock and storage | Raspberry Pi RP2040, 12 MHz crystal and W25Q16JVSS external QSPI flash |
| Power and data | USB-C for 5 V input and USB 2.0 data; AP2112K-3.3 regulator for the 3.3 V rail |
| Display and indicators | LTS-6980HR single-digit seven-segment display (GP0–GP7); eight LEDs (GP8–GP15) |
| User input and sound | BT0–BT3 (GP16–GP19); transistor-driven buzzer (GP20) |
| Programming and debug | BOOT and RESET buttons; SWD on J2 |
| PCB | 100 × 70 mm; two copper layers |

### J2 · GPIO and SWD

Pin 1 is marked on the front silkscreen. GPIO signals use 3.3 V logic.

| Pin | Signal | Pin | Signal |
| ---: | --- | ---: | --- |
| 1 | 3V3 | 8 | GP26 |
| 2 | GND | 9 | GP27 |
| 3 | GP21 | 10 | GP28 |
| 4 | GP22 | 11 | GP29 |
| 5 | GP23 | 12 | GND |
| 6 | GP24 | 13 | SWCLK |
| 7 | GP25 | 14 | SWDIO |

## Design files

- [KiCad project](hardware/CircuitForge.kicad_pro), [schematic](hardware/CircuitForge.kicad_sch), [PCB layout](hardware/CircuitForge.kicad_pcb) and [custom board rules](hardware/CircuitForge.kicad_dru).
- [Schematic PDF](docs/schematic.pdf) for reviewing the circuit without KiCad.

Keep the four KiCad files together and open the project in **KiCad 10** with the standard symbol and footprint libraries installed.

## Verification and next steps

The included revision was checked with **KiCad CLI 10.0.8** using the project's configured rules: **0 ERC violations, 0 DRC violations, 0 unconnected items and 0 schematic-to-PCB mismatches**. These checks do not validate electrical behaviour on a physical board.

Before fabrication, review the BOM and connector footprints, verify that the 12 MHz crystal uses pins 1 and 3 for the crystal and pins 2 and 4 for ground, and confirm whether the manufacturer can print white front and tomato-red back silkscreen on black solder mask. After assembly, check the 3.3 V rail, USB boot, SWD and each onboard peripheral. No production files or firmware are included.

**Design credit:** dalcripeto / CIRCUITFORGE. No reuse licence is specified.
