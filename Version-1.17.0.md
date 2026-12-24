# v1.17.0 Changes

This page records the v1.17.0 changes. For later firmware changes, see [v1.22.0](version-1.22.0) and the [published releases](https://github.com/justcallmekoko/ESP32Marauder/releases).

## Saved Wi-Fi Profiles

- Stores multiple Wi-Fi profiles rather than one credential pair
- Adds profile viewing, replacement, and deletion
- Scans before reconnecting and prioritizes a saved network that is currently visible
- Falls back through other saved profiles when necessary

See [Join WiFi and Saved Profiles](join).

## Wardrive Geofences

- Adds configurable circular geofence slots
- Supports center, radius, and enabled-state management
- Pauses wardrive scanning and logging while inside an enabled exclusion zone
- Shows a responsive geofence status badge during wardriving
- Includes compact-screen menu and redraw fixes

See [Device Menu](device) and [Wardrive](wardrive).

## GPS and Upload Reliability

- Corrects GPS Data and GPS Tracker display behavior
- Prevents large direct-upload response data from overflowing task stack storage
- Refreshes the live settings cache after SPIFFS restore/write operations

## Hardware Assets

- Adds the BFFB v2 enclosure faceplate model

For exact code history, compare [`v1.16.0...master`](https://github.com/justcallmekoko/ESP32Marauder/compare/v1.16.0...master).
