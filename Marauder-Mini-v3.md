# Marauder Mini v3

Marauder Mini v3 is the dual-band ESP32-C5 generation of the compact Marauder. It has its own firmware target and must not be treated as an original Mini.

## Hardware and Firmware Capabilities

- ESP32-C5 with 2.4 GHz and 5 GHz Wi-Fi
- Bluetooth Low Energy support
- 128x128 compact display
- 5-way tactile navigation
- MicroSD storage
- Integrated multi-constellation GPS
- LiPo battery connection and onboard charging
- Direct wardrive upload support
- Saved WiGLE and WDGWars stats with a compact [stats screen](wardrive-stats)
- Serial CLI

Use the release asset ending in `_mini_v3.bin`.

## Display Behavior

Compact screens use responsive layouts for Recon, GPS Tracker, Fox Hunt, Packet Monitor, [Wardrive](wardrive), [Direct Upload](wardriving-direct-upload), and Wardrive Stats. Packet Monitor presents the compact graphical dashboard introduced in v1.16.0.

## Flash Layout

Mini v3 uses the ESP32-C5 8 MB `default_8MB` layout. The application begins at `0x10000`. Perform one catalog/installer clean installation before using application-only updates on a device with an unknown or different partition table.

## Updating

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and select **Marauder Mini v3**, or follow [Update Firmware](update-firmware) with `_mini_v3.bin`.
