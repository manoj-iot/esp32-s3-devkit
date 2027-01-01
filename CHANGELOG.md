# Changelog

Version numbers match the one printed on the back of the PCB.
v1.0 is kept for the first version that has been built and works.

## v0.1 - 2027-01-01

First complete design. Not built or tested.

### Added

- Schematic and 4-layer PCB layout for the ESP32-S3-WROOM-1 (N16R8)
- USB-C with ESD protection and a resettable fuse
- 3.3 V regulator, BOOT and RESET buttons, power LED and RGB LED
- Version number on the back of the PCB

### Lessons learned

- **Plan the USB tracks first.** Four signals (IO3, IO12, IO13 and IO46) crossed
  the path the USB pair needed on the top layer, so they had to be deleted and
  routed again on the bottom layer. Next time, USB goes in before the other signals.

### Known limits

- There is no GND fill on the top and bottom layers yet.
- The RGB LED (D2) has no 3D model, so it is missing from the 3D views.
