# Marauder Mini

The original Marauder Mini is an official compact ESP32 Marauder with a 1.44-inch display and 5-way tactile control. It supports the on-device menu and the serial CLI.

## Hardware

- ESP32, 2.4 GHz Wi-Fi, and Bluetooth
- Compact display with Up, Down, Left, Right, and Center controls
- MicroSD storage
- Integrated GPS with provision for an external antenna
- LiPo battery management
- External 2.4 GHz antenna connection

## Firmware

Use the release asset ending in `_mini.bin`. Do not install Mini v3 or Dual Mini C5 firmware on the original Mini.

## Navigation

Use Up/Down to move through menu items, Center to select, and Left to return or exit where supported. See [Menu Navigation](menu-navigation).

## Storage and GPS

The SD card supports PCAP, wardrive, Recon, GPX, update, and backup workflows. GPS enables [GPS Tracker](gps-tracker), [Wardrive](wardrive), POI capture, and location-aware functions.

## Updating

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and choose **Marauder Mini**, or follow [Update Firmware](update-firmware) with `_mini.bin`.
