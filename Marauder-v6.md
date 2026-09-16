# Marauder v6, v6.1, and v6.2

The v6 family is the full-size 2.4 GHz generation of official standalone Marauder hardware with a touch interface and serial CLI.

## Common Hardware

- ESP32 with Wi-Fi and Bluetooth
- 2.8-inch ILI9341 touch display
- MicroSD storage
- 18650 battery support and charging

## Revision Differences

- **v6:** original v6 SD wiring; use `_v6.bin`
- **v6.1:** revised SD wiring; use `_v6_1.bin`
- **v6.2:** v6.1-compatible firmware target with integrated GPS; use `_v6_1.bin`

Check the revision printed on the front of the PCB. A v6 binary on v6.1/v6.2 hardware—or the reverse—can leave SD storage unavailable.

## GPS

v6.2 includes GPS. v6 and v6.1 can use a compatible expansion; see [GPS Modification](gps-modification).

## Updating

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and select the printed revision, or follow [Update Firmware](update-firmware).
