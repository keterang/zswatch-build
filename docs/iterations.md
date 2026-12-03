# Iterations

The order is not recorded. This page follows the breadboard photo from left to right.

![Four boards](../media/2026-11-05_173452_four-boards.jpg)

## A. Waveshare 1.28inch Touch LCD

![Waveshare module](../media/2026-11-05_173521_waveshare-touch-lcd-back.jpg)

A round display module. The silkscreen lists VCC, GND, MISO, MOSI, SCLK, LCD_CS, LCD_DC, LCD_RST, LCD_BL, TP_SDA, TP_SCL, TP_INT and TP_RST. Waveshare lists a GC9A01 display driver over SPI and a CST816S touch chip over I2C (**Source**). ZSWatch's getting-started guide has pointed to this module for a development setup with an nRF5340-DK, according to a search summary of the guide (**Source**).

## B. Donor smartwatch board

![Donor board](../media/2026-11-05_173648_donor-watch-board.jpg)

A board still in its inner frame. Flexes read `RT-H120B-A1 V1.1`, dated 2021-12-02 and 2022-03-30. A 32.000 MHz crystal, charging contacts and a board-to-board connector are visible. I could not identify the watch model.

## C. Bare ZSWatch PCB

| Component side | Back |
|---|---|
| ![Front](../media/2026-11-05_173715_bare-pcb-front.jpg) | ![Back](../media/2026-11-05_173725_bare-pcb-back.jpg) |

Unpopulated. The back carries the ZSWatch, open source hardware and KiCad marks.

## D. Populated ZSWatch PCB

![Populated board](../media/2026-11-05_173815_populated-pcb-dock-battery.jpg)

Bought assembled (**Told**), with a u-blox module, a magnetic dock connector and a battery wired on (**Photo**).

## Other screens

### Sensor readout, Nov 5

![Sensor screen](../media/2026-11-05_174757_sensor-screen-in-case.jpg)

Shows `ACC_X -794.18`, `ACC_Y 368.40`, `ACC_Z -508.05`, three gyro values and `BAT(V)=4.26`.

If the acceleration is in thousandths of g, the three values combine to about 1012, which is roughly 1 g. That is what a still or slowly moving sensor should read. (**Inferred**)

It resembles the demo screens that come with round RP2040 or ESP32 display boards, not ZSWatch's interface (**Inferred**). A Samsung cell sits behind the case.

### Alarm clock, Nov 13

![Alarm screen](../media/2026-11-13_003531_alarm-clock-screen.jpg)

An "alarm clock" page with hour, minute and off-on controls, in a glossy round housing, running from a cell marked `HE3012142734`. The board is not identified.
