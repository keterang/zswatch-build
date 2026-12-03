# Hardware

## My board, as photographed

| Item | What is visible |
|---|---|
| Module | u-blox label that reads as NORA-B106, code 00B-00 22/47 |
| Buttons | Four positions, marked S1 to S4 |
| Motor pads | M- and M+ |
| Dock row | 5V, GND, Reset, SWDIO, SWDCLK |
| Test pads | BAT, 1V8, 3V3, SDA, SCL, RESET, GND, GPIO0 to GPIO3 |
| Marks | ZSWatch, open source hardware, Designed with KiCad |
| Revision number | None that I could read |

![Back of the bare PCB](../media/2026-11-05_173725_bare-pcb-back.jpg)

### NORA-B106 or NORA-B10?

The ZSWatch README says NORA-B10. The Watch-HW 1.1.0 release notes name NORA-B106 as the module in the base design, with NORA-W126 as a drop-in alternative (**Source**). B106 looks like a member of the B10 family, so the two probably agree (**Inferred**).

## What current ZSWatch hardware lists

From the project README. My board may be an earlier revision, so do not assume a match. (**Source**)

| Function | Part |
|---|---|
| SoC | nRF5340, 128 MHz dual core, 512 KB RAM, 1 MB flash |
| Display | 240x240 round IPS, 1.28 inch, capacitive touch |
| Motion | Bosch BMI270 |
| Pressure | Bosch BMP581 |
| Magnetometer | ST LIS2MDLTR |
| Light | Broadcom APDS-9306-065 |
| Microphone | Knowles SPK0641HT4H-1 |
| Clock | Micro Crystal RV-8263-C8 |
| Power management | Nordic nPM1300 |
| Board size | 38 mm diameter |

## Dock

| Connector halves | With a micro-USB breakout |
|---|---|
| ![Halves](../media/2026-11-05_174503_magnetic-connector-halves.jpg) | ![DIY dock](../media/2026-11-05_174513_diy-dock-micro-usb.jpg) |

The dock row mixes power with debug signals. Micro-USB carries power and USB data, which is not the same as SWDIO and SWDCLK. Check continuity pin by pin before plugging the DIY dock in: USB data lines landing on the debug or reset pins would be a wiring fault. How the four or five contacts were actually mapped is not recorded.

## Bench

- Portable soldering iron with a display
- Spring-loaded PCB holder
- Hobby knife, pliers, flush cutters
- Breadboard, wire, small screw assortment
- Micro-USB breakouts and a blue sensor breakout board

![Bench](../media/2026-11-05_173410_bench-overview.jpg)
