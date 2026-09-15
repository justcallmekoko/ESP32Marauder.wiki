# v1.17.0 Changes

v1.17.0 is the current backward-compatible release candidate built from `master` commit `17aa51bc9f1084f3d16b4e78d56cf1de6c4d10ce`. This page will remain the release summary when the audited draft is published.

## Saved Wi-Fi Profiles

- Stores multiple Wi-Fi profiles rather than one credential pair
- Adds profile viewing, replacement, and deletion
- Scans before reconnecting and prioritizes a saved network that is currently visible
- Falls back through other saved profiles when necessary

See [Join WiFi and Saved Profiles](join).

## Wardrive Geofences

- Adds configurable circular geofence slots
- Supports center, radius, and enabled-state management
- Constrains wardrive logging using the active boundary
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
