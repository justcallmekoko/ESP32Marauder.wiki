# v1.16.0 Changes

This page records the user-facing changes in v1.16.0 compared with v1.15.1. See the [published releases](https://github.com/justcallmekoko/ESP32Marauder/releases) for current firmware.

## New and Expanded Features

- [Recon](recon) adds WiFi and BLE collection missions, live activity intelligence, durable SD-card records, and later analysis with the [Recon Desktop Tool](recon-desktop-tool).
- [SPIFFS Backup and Restore](spiffs-backup-and-restore) preserves compatible internal files and settings on an SD card, with both menu and CLI workflows.
- [SD File Browser](sd-file-browser) can traverse nested directories and select one or more files for deletion.
- [Packet Monitor](packet-monitor) gains a graphical Mini v3 and Cardputer dashboard with live counters and stacked traffic graphs.
- [GPS Tracker](gps-tracker) gains session distance, speed, elapsed time, point count, fix state, satellite count, and responsive compact/full-size layouts.
- [Fox Hunt](fox-hunt) target lists gain stable sorting, filtering, refresh controls, and support for long scrolling labels.
- [Menu Navigation](menu-navigation) gains held Up/Down repeat while preserving single-step taps.
- Supported hardware receives a responsive JCMK boot splash sized for its display and available application space.
- LowKey C5 adapter enclosure STL files are available from the [3D Printed Enclosure](3d-printed-enclosure) page.

## Firmware and Storage Safety

- [SD Update](sd-update) validates embedded firmware metadata and the intended hardware target before flashing.
- 8 MB ESP32-C5 development builds use the `default_8MB` partition layout documented on the [ESP32-C5 DevKitC-1](ESP32‐C5‐DevKitC‐1) page.
- Installer-oriented SPIFFS migration commands provide framed, transaction-aware machine responses in addition to normal human-readable CLI output.

## Fixes and Compatibility

- Restores the complete Marauder v8 CLI help and retained ARP/SPIFFS menu features.
- Corrects full IPv4 subnet-range scanning.
- Fixes PMKID mode handling, Evil Portal behavior, and SD update regressions.
- Fixes BLE Recon builds on legacy targets and preserves BLE target routing from the SD browser.
- Fixes Mini v3 Recon and Packet Monitor layouts.
- Fixes display regressions on CYD 3.5-inch and M5Cardputer hardware.
- Fixes Marauder v8 center-button Select handling while retaining held menu navigation.
- Adds center-button configuration for Marauder Pancake hardware.

For exact code history, compare [`v1.15.1...develop`](https://github.com/justcallmekoko/ESP32Marauder/compare/v1.15.1...develop).
