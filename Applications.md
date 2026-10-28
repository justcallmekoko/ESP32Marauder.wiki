# Firmware Features

Marauder features are grouped by task. Availability depends on the selected hardware: display and input hardware control the on-device interface; Bluetooth, GPS, SD, 5 GHz, and direct-upload functions require corresponding hardware support.

> **Privacy:** Scans, captures, logs, serial output, GPS records, and uploads can contain identifying or location-linked data. The Censor setting primarily masks supported display fields; `remoteid list` currently reuses censored labels, while raw telemetry and saved data remain uncensored. See [Privacy and Data Handling](privacy-and-data-handling).

## Recon and Field Collection

- [Recon](recon) — durable Wi-Fi or BLE collection missions with SD-card records
- [Recon Desktop Tool](recon-desktop-tool) — process and review Recon mission files
- [Fox Hunt](fox-hunt) — identify and follow Wi-Fi or BLE targets by signal strength
- [Wardrive](wardrive) — GPS-tagged AP or station collection
- [Direct Upload](wardriving-direct-upload) — send saved wardrive files to supported services

## Wi-Fi

- [Wi-Fi Sniffers](wifi-sniffers) — AP/station scans, packet capture, PMKID/EAPOL, deauthentication detection, signal and channel tools
- [Remote ID](remote-id) — passive Wi-Fi/BLE detection, enumeration, relative-position display, and focused aircraft tracking
- [Wi-Fi Scanners](wifi-scanners) — ping, ARP, port, SSH, and Telnet discovery after joining a network
- [Wi-Fi Attacks](wifi-attacks) — active transmission tools for authorized testing
- [Wi-Fi General](wifi-general) — target lists, SSIDs, MAC settings, saved Wi-Fi profiles, and Evil Portal file selection

Dual-band scanning is available only on targets marked as dual-band on [Supported Hardware](supported-hardware).

## Bluetooth Low Energy

- [Bluetooth Sniffers](bluetooth-sniffers) — BLE discovery, analysis, wardriving, AirTag/Find My, Flipper, skimmer, Flock, and Meta detection tools
- [Bluetooth Attacks](bluetooth-attacks) — BLE advertisement test generators and spoofing tools

ESP32-S2 targets do not provide Bluetooth.

## GPS

- [GPS Data](gps-data) — current fix and receiver data
- [NMEA Stream](nmea-stream) — live receiver sentences for external tools
- [GPS Tracker](gps-tracker) — route logging to GPX
- GPS POI — mark points of interest in GPS logs
- Wardrive geofences — configurable circular boundaries used to constrain logging

## Device and Storage

- [Device Info](device-info)
- [Settings](marauder-settings)
- [Update Firmware](update-firmware)
- [SPIFFS Backup and Restore](spiffs-backup-and-restore)
- [SD File Browser](sd-file-browser)
- Save/load target and SSID lists
- Display brightness on supported screens

## Interfaces

- [Display menu](menu-navigation) on screen-equipped targets
- [Serial CLI](cli) on every supported target
- [Flipper Zero companion](flipper-zero) on compatible expansion boards
