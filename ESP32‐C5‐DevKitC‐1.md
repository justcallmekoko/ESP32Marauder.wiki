# ESP32-C5-DevKitC-1 and C5 Flipper Adapter

The ESP32-C5-DevKitC-1 target provides dual-band Wi-Fi and BLE on supported ESP32-C5 development hardware, including the JustCallMeKoko C5 Flipper adapter. Its release binary ends in `_esp32c5devkitc1.bin`.

## Install Firmware

Use the [Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and select **ESP32-C5-DevKitC-1**, or follow [Update Firmware](update-firmware).

This target uses an 8 MB `default_8MB` partition layout. Application binaries begin at `0x10000`. A clean installation must use the matching ESP32-C5 bootloader and partition table; do not substitute the older `min_spiffs` layout.

For the C5 Flipper adapter, leave the 3V3 jumper installed.

## Optional GPS

See [GPS Modification](gps-modification) for supported receivers and firmware configuration.

## Optional microSD Connections

| microSD | ESP32-C5 GPIO |
| --- | --- |
| MISO | 2 |
| MOSI | 7 |
| SCK | 6 |
| CS | 10 |

Confirm the voltage and pin labels on the specific breakout before wiring it. Power off the board before changing connections.

[C5 adapter installation video](https://www.youtube.com/watch?v=rVNPAnEKGd4)
