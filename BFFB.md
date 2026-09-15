# BFFB

BFFB is an official Flipper Zero expansion platform combining an ESP32 Marauder, GPS, SD storage, dual CC1101 radios, and an amplified nRF24 module.

## Marauder Subsystem

The ESP32 provides 2.4 GHz Wi-Fi and Bluetooth Marauder functions through the Flipper companion or serial CLI. It uses the release asset ending in `_marauder_dev_board_pro.bin`.

The GPS is connected to the ESP32 for GPS logging and wardriving; it is not a direct Flipper GPS peripheral. The MicroSD card belongs to the Marauder subsystem.

## Flipper RF Subsystems

- CC1101 paths are tuned for the 400 MHz and 900 MHz regions
- The Ebyte nRF24 module supports compatible Flipper nRF24 applications
- These radios are connected to the Flipper SPI bus, not controlled by Marauder firmware

## Module Switches

Only one shared SPI module can be active at a time. Use the lower switch to select the nRF24 or ESP32 path and the upper switch to select the 400/900 MHz CC1101 path. Follow the markings on the hardware revision; do not change routing while an application is actively using a module.

## Antenna Order

From left to right, the documented antenna order is: `2.4/5 GHz-rated`, `400 MHz`, `900 MHz`, `GPS`, `2.4/5 GHz-rated`. The Marauder and nRF24 subsystems on this hardware operate in the 2.4 GHz band; the included outer antennas are rated for both 2.4 and 5 GHz.

## Updating

Update the ESP32 Marauder subsystem with the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/), a compatible Flipper/USB flasher, or [SD Update](sd-update). Select **Dev Board Pro/BFFB** and verify `_marauder_dev_board_pro.bin`.

The v2 enclosure faceplate model is included in the ESP32Marauder repository hardware files.
