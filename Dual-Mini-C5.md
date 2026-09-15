# Dual Mini C5

Dual Mini C5 is an ESP32-C5 compact Marauder variant with a dedicated button layout and protected firmware build. It shares the compact dual-band feature base with Mini v3 but is a separate firmware target.

## Hardware and Firmware Capabilities

- ESP32-C5 with 2.4 GHz and 5 GHz Wi-Fi
- Bluetooth Low Energy support
- 128x128 compact display
- Dedicated 5-way tactile control mapping
- MicroSD storage
- GPS support
- Direct wardrive upload support
- Serial CLI

Use the release asset ending in `_dual_mini_c5.bin`. Do not substitute `_mini_v3.bin`; the control mappings differ.

## Flash Layout

Dual Mini C5 uses the ESP32-C5 8 MB `default_8MB` layout. The application begins at `0x10000`. Perform one catalog/installer clean installation before application-only updates when the installed partition layout is unknown.

## Updating

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and select **Dual Mini C5**, or follow [Update Firmware](update-firmware) with `_dual_mini_c5.bin`.
