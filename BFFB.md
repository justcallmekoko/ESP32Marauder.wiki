# BFFB

BFFB is an official Flipper Zero expansion platform combining an ESP32 Marauder subsystem, GPS, SD storage, dual CC1101 radios, and an amplified nRF24 module. The original BFFB and BFFB v2 use different Marauder targets and must not share firmware binaries.

## Marauder Subsystem

### Legacy BFFB

Legacy BFFB hardware uses an ESP32 with 2.4 GHz Wi-Fi and Bluetooth. Select **Dev Board Pro / BFFB** and use the release asset ending in `_marauder_dev_board_pro.bin`.

### BFFB v2

BFFB v2 uses an ESP32-C5-WROOM-U with dual-band Wi-Fi and Bluetooth. Select **BFFB v2** or the catalog's ESP32-C5 DevKit-compatible target and verify the release asset ends in `_esp32c5devkitc1.bin`.

Never substitute the legacy Dev Board Pro binary on BFFB v2.

The GPS is connected to the Marauder subsystem for GPS logging and wardriving; it is not a direct Flipper GPS peripheral. The MicroSD card also belongs to the Marauder subsystem.

## Flipper RF Subsystems

- CC1101 paths are tuned for the 400 MHz and 900 MHz regions
- The Ebyte nRF24 module supports compatible Flipper nRF24 applications
- These radios are connected to the Flipper SPI bus, not controlled by Marauder firmware

## Module Switches

Only one shared SPI module can be active at a time. Use the lower switch to select the nRF24 or ESP32 path and the upper switch to select the 400/900 MHz CC1101 path. Follow the markings on the hardware revision; do not change routing while an application is actively using a module.

## Antenna Order

From left to right, the documented antenna order is: `2.4/5 GHz-rated`, `400 MHz`, `900 MHz`, `GPS`, `2.4/5 GHz-rated`. The outer antennas are rated for 2.4 and 5 GHz; actual band support depends on the installed BFFB revision.

## Updating

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) whenever possible and select the exact BFFB revision. Confirm the processor and binary suffix before flashing.

The v2 enclosure faceplate model is included in the ESP32Marauder repository hardware files.
