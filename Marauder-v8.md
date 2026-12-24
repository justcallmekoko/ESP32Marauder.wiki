# Marauder v8

Marauder v8 is the official full-size dual-band generation. It combines the touch-driven Marauder interface with ESP32-C5 2.4/5 GHz Wi-Fi, Bluetooth Low Energy, SD storage, GPS, and serial CLI.

## Hardware

- ESP32-C5 with 2.4 GHz and 5 GHz Wi-Fi
- Bluetooth Low Energy
- 2.8-inch ILI9341 touch display
- MicroSD storage
- Integrated GPS
- 18650 flat-top battery support, charging, and battery gauge
- External Wi-Fi antenna connection and optional external GPS antenna installation

## Firmware

The full-size [Wardrive dashboard](wardrive) shows band totals, Flock candidates, the latest detections, channel distribution, weight status, and SD recording state. [Direct upload](wardriving-direct-upload) and [platform stats](wardrive-stats) are available through the Wi-Fi menus. Its supported resistive touch display can use [touch calibration](marauder-settings#touch-calibration).

Use the protected release asset ending in `_v8.bin`. V8 is not interchangeable with the public ESP32-C5 DevKit or Pancake binaries.

## Flash Layout

V8 uses the ESP32-C5 8 MB `default_8MB` layout with the application at `0x10000`. If the current partition layout is unknown, perform one complete installation with the correct catalog target before applying application-only updates.

## Updating

Use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and select **Marauder v8**, or follow [Update Firmware](update-firmware) with `_v8.bin`.

## Antennas

Use an antenna appropriate for the bands you intend to operate. The installed Wi-Fi path uses an external connector. The enclosure also supports an external GPS antenna arrangement when the internal ceramic antenna is disconnected and a suitable bulkhead/pigtail is installed.
