# ZSWatch: my build

![Status: work in progress](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![SoC: nRF5340](https://img.shields.io/badge/SoC-nRF5340-blue)
![Upstream: ZSWatch](https://img.shields.io/badge/upstream-ZSWatch-lightgrey)

A complicated smartwatch that went through a handful of iterations before I found the open source [ZSWatch](https://github.com/ZSWatch/ZSWatch) project. I bought the main board already populated, did the wiring and battery soldering, and 3D printed a custom case for it.

[Timeline](docs/timeline.md) · [Thought process](docs/thought-process.md) · [Iterations](docs/iterations.md) · [Hardware](docs/hardware.md) · [Case](docs/case.md) · [Firmware](docs/firmware.md) · [Battery safety](docs/battery-safety.md) · [Sources](docs/sources.md)

| Four boards, one idea | Case design under review, Dec 2024 |
|---|---|
| ![Four boards on a breadboard](media/2026-11-05_173452_four-boards.jpg) | ![Case CAD with a note](media/2024-12-08_105808_case-cad-note-raise.jpg) |

> [!NOTE]
> This is my build log, not the ZSWatch project. For the design files and firmware, go to [ZSWatch/ZSWatch](https://github.com/ZSWatch/ZSWatch) and [zswatch.dev](https://zswatch.dev/).

> [!WARNING]
> One of the LiPo cells photographed here has a dented pouch. Read [Battery safety](docs/battery-safety.md) before wiring anything.

## Table of contents

- [About](#about)
- [How to read this repository](#how-to-read-this-repository)
- [Where the build stands](#where-the-build-stands)
- [Iterations](#iterations)
- [Case](#case)
- [Roadmap](#roadmap)
- [Open questions](#open-questions)
- [Repository layout](#repository-layout)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## About

ZSWatch is a smartwatch built from scratch, hardware and software, on the Zephyr real-time operating system. Its README lists an nRF5340 Bluetooth chip on a u-blox NORA module, a 240x240 round 1.28 inch touch display, motion, pressure, magnetic and light sensors, and an open firmware stack. (**Source**)

My build follows on from the Artemis Watch 2.0, which was the prelude.

## How to read this repository

| Tag | Meaning |
|---|---|
| **Told** | From my own description of the project |
| **Photo** | Visible in a photo in [`media/`](media/README.md) |
| **Source** | From a page listed in [`docs/sources.md`](docs/sources.md) |
| **Inferred** | A reasonable reading of the evidence that I have not confirmed |

Times come from photo filenames. The photos carry no other date information.

## Where the build stands

| Area | State | Tag |
|---|---|---|
| Main board | Populated board in hand | Photo, Told |
| Battery wiring | A cell wired to the populated board | Photo |
| Dock connector | Magnetic 5-pin connector fitted; DIY micro-USB dock made | Photo |
| Display | Two round displays in hand | Photo |
| Case | Three prints made, supports being removed | Photo |
| Firmware on the ZSWatch board | Not documented yet | - |
| Final assembly | Not documented yet | - |

## Iterations

| Board | Role | Tag |
|---|---|---|
| Waveshare 1.28inch Touch LCD | Round display module | Photo |
| Donor smartwatch board (RT-H120B-A1) | Taken from a finished watch | Photo |
| Bare ZSWatch PCB | Unpopulated board | Photo |
| Populated ZSWatch PCB | Current direction | Photo, Told |

Two other lit screens were photographed: a sensor readout on Nov 5 and an alarm clock on Nov 13. Neither looks like the ZSWatch interface, and the boards behind them are not identified. Details in [docs/iterations.md](docs/iterations.md).

| Sensor readout | Alarm clock |
|---|---|
| ![Sensor readout](media/2026-11-05_174757_sensor-screen-in-case.jpg) | ![Alarm clock screen](media/2026-11-13_003531_alarm-clock-screen.jpg) |

## Case

| With supports | Cleaned |
|---|---|
| ![Printed case with supports](media/2026-11-05_174134_printed-case.jpg) | ![Cleaned case](media/2026-11-05_175556_case-cleaned.jpg) |

See [docs/case.md](docs/case.md) for the measurements and cleanup.

## Roadmap

- [x] Review the case CAD (Dec 2024)
- [x] Get a populated board
- [x] Wire a battery to it
- [x] Make a dock cable
- [x] Print the case
- [ ] Identify the board revision
- [ ] Choose a safe battery and confirm the charge voltage
- [ ] Build and flash matching firmware
- [ ] Fit the board, display and battery in the case
- [ ] Wear it

## Open questions

- [ ] Which ZSWatch revision is my board? It decides the firmware target.
- [ ] Who modelled the case, and can the CAD be shared?
- [ ] Who was the Dec 2024 note for?
- [ ] Where was the populated board bought, and when?
- [ ] Which boards are behind the sensor and alarm screens?
- [ ] In what order did the early iterations happen?

## Repository layout

```text
zswatch-build/
├── README.md
├── docs/
│   ├── timeline.md
│   ├── thought-process.md
│   ├── iterations.md
│   ├── hardware.md
│   ├── case.md
│   ├── firmware.md
│   ├── battery-safety.md
│   └── sources.md
└── media/         (32 photos and screenshots, indexed)
```

## Acknowledgments

- The [ZSWatch](https://github.com/ZSWatch/ZSWatch) project and its contributors.
- [Zephyr](https://www.zephyrproject.org/) and [KiCad](https://www.kicad.org/), which ZSWatch is built with.

## License

No license chosen yet for my notes and photos. ZSWatch itself, and its watch and dock hardware, are GPL-3.0, so anything derived from those files has to follow that license.
