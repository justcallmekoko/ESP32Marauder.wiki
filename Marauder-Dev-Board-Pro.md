# Marauder Dev Board Pro

The Marauder Dev Board Pro is an official Flipper Zero expansion board built around an ESP32 running Marauder.

## Hardware and Interface

- ESP32 with 2.4 GHz Wi-Fi and Bluetooth
- MicroSD storage
- Operational status LED
- Optional GPS expansion
- Control through the [Flipper Marauder Companion](https://github.com/0xchocolate/flipperzero-wifi-marauder/releases) or serial CLI

Blue status indicates a scanning/sniffing operation; red indicates active transmission. The LED can be disabled in [Settings](marauder-settings).

## Firmware

Use the release asset ending in `_marauder_dev_board_pro.bin`. The legacy BFFB uses this same target. BFFB v2 is ESP32-C5 hardware and instead uses `_esp32c5devkitc1.bin`; never substitute the Dev Board Pro binary on BFFB v2.

## GPS

The board does not include GPS by default. See [Dev Board Pro GPS Expansion](dev-board-pro-gps-expansion-installation) or [GPS Modification](gps-modification).

## Updating

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/), Flipper ESP flasher support for the correct ESP32 target, or [SD Update](sd-update).
