# Remote ID

> **Development status:** Remote ID detection is under active development in [PR #1579](https://github.com/justcallmekoko/ESP32Marauder/pull/1579). It is not included in the v1.17.0 release. Use test firmware only on the exact hardware target named by the artifact.

Marauder can passively receive ASTM/OpenDroneID broadcasts from nearby aircraft and Remote ID modules. It does not transmit Remote ID data or query a network service.

## Supported Transports

- Wi-Fi Beacon
- Wi-Fi NAN / Wi-Fi Aware
- Bluetooth LE service data
- BLE 5 extended advertisements on supported NimBLE 2 targets

The scanner prioritizes Wi-Fi NAN channel 6 and, on dual-band ESP32-C5 hardware, channel 149. It also visits other supported Wi-Fi channels to discover Beacon transmitters. Focused tracking revisits the selected device's last observed Wi-Fi channel.

Older ESP32, ESP32-S2, and ESP32-S3 targets cannot receive 5 GHz broadcasts. Marauder v8 and Marauder Mini v3 use ESP32-C5 and can scan both 2.4 and 5 GHz.

## Global Detector

Open **Wi-Fi > Sniffers > Remote ID Scan** to collect all detected Remote ID devices.

Each device row shows:

- RSSI
- UAS ID, or transmitter MAC when no UAS ID has been decoded
- Distance in kilometers when both the aircraft location and a valid Marauder GPS fix are available

Records from multiple transports and rotating transmitter MAC addresses are reconciled by UAS ID when possible. A device is marked stale after 30 seconds without an update and normally expires after 120 seconds.

### Large Displays

Displays measuring at least 320x240 pixels use a split layout:

- The upper section lists detected devices.
- The lower section plots relative positions on a north-up, automatically scaling grid.
- Green marks Marauder's GPS position, cyan marks aircraft, and magenta marks reported operator locations.
- The `R` scale label uses meters below 1,000 m and switches to kilometers at 1 km and above.

The grid is a relative-position display, not a street or terrain map. It requires a valid Marauder GPS fix. Smaller screens, including Marauder Mini v3, use a compact list-only layout.

## Focused Tracking

After collecting devices, open **Remote ID Devices** and select an entry. The target screen follows that identity and displays available fields including:

- UAS ID, operator ID, and Self ID description
- RSSI, packet count, last Wi-Fi channel, age, and lost status
- Aircraft latitude, longitude, geometric altitude, height, speed, and heading
- Operator latitude and longitude
- Range and bearing from Marauder when GPS is available

Not every transmitter supplies every field. Missing data remains omitted rather than estimated.

## Logging

On targets with an SD card, a scan creates a CSV log containing the decoded identity, transport mask, Wi-Fi channel, RSSI, packet count, aircraft position and motion data, and operator position. Decoded observations are also printed to serial with an `RID,` prefix.

## Command Line

```text
remoteid scan
remoteid list
remoteid track <index>
remoteid clear
```

- `scan` starts global collection.
- `list` prints the current device table and indexes.
- `track <index>` starts focused tracking for a listed device.
- `clear` removes the current device table.

Use `stopscan` or the hardware's normal scan-exit control to stop collection and return to the menu.

## Current Limitations

- Field and transport support is still being qualified against additional real aircraft, Remote ID modules, and captured frames.
- Detection range depends on transmitter power, band, antenna, interference, obstructions, channel dwell time, and receiver placement.
- Authentication and some less common ASTM message details are not yet presented.
- Region-aware channel-plan validation and the full supported-hardware qualification matrix remain in progress.
- Legacy targets with limited application space may require a reduced feature set or a partition-layout migration.

Release-quality follow-up work is tracked in [issue #1587](https://github.com/justcallmekoko/ESP32Marauder/issues/1587).
