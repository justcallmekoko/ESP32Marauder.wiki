# GPS

The GPS menu is available on targets with GPS support enabled. It includes:

> **Privacy:** GPS screens, NMEA streams, GPX tracks, and location-tagged scans can reveal precise locations and routes. Censor does not mask coordinates in displays, serial output, or files. See [Privacy and Data Handling](privacy-and-data-handling).

- [GPS Data](gps-data) — current receiver/fix information
- [NMEA Stream](nmea-stream) — live NMEA sentences
- [GPS Tracker](gps-tracker) — independent GPX route logging
- GPS POI — mark points of interest

GPS also supports [Wardrive](wardrive), which can include BLE observations on supported hardware, Recon location context, and wardrive exclusion zones.

## Status Indicator

- Red satellite: receiver present, no valid fix
- Green satellite: valid fix; the displayed number is the satellite count

GPS positions are estimates. Wait for a stable fix before beginning a log, and expect reduced accuracy indoors, near tall structures, or with a poorly placed antenna.
