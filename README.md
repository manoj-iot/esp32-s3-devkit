# ESP32-S3 DevKit

An ESP32-S3 development board with USB-C, designed in KiCad 10.

![3D view of the board](images/01_hero.png)

> **Version:** v0.1 ([changelog](CHANGELOG.md))
>
> **Status:** this is a design-only project. The board has not been built or tested. KiCad's design check shows 0 errors and 0 unrouted connections.

## Features

- **ESP32-S3-WROOM-1 (N16R8)** module: Wi-Fi, Bluetooth LE, 16 MB flash, 8 MB PSRAM
- **USB-C** connected directly to the ESP32-S3's built-in USB, for power, programming and serial
- **USB protection:** ESD protection chip (USBLC6-2SC6) and a resettable fuse
- **3.3 V regulator:** AP7361C-33E
- **BOOT** and **RESET** buttons
- **Power LED** and a **WS2812B RGB LED** on IO48
- **Two 20-pin headers**, 2.54 mm pitch, 22.86 mm (0.9 in) apart
- **4-layer board**, 25.8 x 60 mm

## Pictures

| Front | Back |
|---|---|
| ![Front](images/02_front.png) | ![Back](images/03_back.png) |

![Spinning 3D view](images/08_spin.gif)

![Close-up](images/06_closeup.png)

*The RGB LED (D2) is missing from the 3D views because it has no 3D model yet.*

## Pinout

Seen from the front, with the USB connector at the bottom.

| Pin | Left (J2) | Right (J3) |
|---|---|---|
| 1 | 3V3 | GND |
| 2 | 3V3 | TX (IO43) |
| 3 | EN | RX (IO44) |
| 4 | IO4 | IO1 |
| 5 | IO5 | IO2 |
| 6 | IO6 | IO42 |
| 7 | IO7 | IO41 |
| 8 | IO15 | IO40 |
| 9 | IO16 | IO39 |
| 10 | IO17 | IO38 |
| 11 | IO18 | IO0 (BOOT button) |
| 12 | IO8 | IO45 |
| 13 | IO3 | IO48 (RGB LED) |
| 14 | IO46 | IO47 |
| 15 | IO9 | IO21 |
| 16 | IO10 | IO14 |
| 17 | IO11 | 5V |
| 18 | IO12 | GND |
| 19 | IO13 | GND |
| 20 | GND | GND |

**Good to know**

- IO0, IO3, IO45 and IO46 affect how the chip starts, so take care when connecting things to them.
- IO19 and IO20 are used for USB. IO35, IO36 and IO37 are used by the module's PSRAM. None of these are on the headers.
- All IO pins are 3.3 V only.

## Schematic

![Schematic](images/09_schematic.png)

## Board layers

![The four copper layers](images/07_layers.png)

| Layer | Used for |
|---|---|
| Top | Parts, signals, USB |
| Inner 1 | GND |
| Inner 2 | 3.3 V and 5 V |
| Bottom | Signals |

## Files

- [Schematic (PDF)](docs/schematic.pdf)
- [Parts list (CSV)](docs/parts_list.csv)
- [3D model (STEP)](docs/ESP32-S3-DevKit.step)
- KiCad project: `ESP32_s3_devkit.kicad_pro`, `.kicad_sch` and `.kicad_pcb`

Open `ESP32_s3_devkit.kicad_pro` in KiCad 10 to see or edit the design.
