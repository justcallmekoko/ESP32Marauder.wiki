# Wi-Fi General

Wi-Fi General manages the data and settings used by scanners, sniffers, attacks, uploads, and network operations.

> **Privacy:** AP, station, and SSID lists can contain uncensored identifiers, while saved network profiles contain credentials. Censor affects supported display fields only and does not sanitize files, serial output, commands, or transmitted data. See [Privacy and Data Handling](privacy-and-data-handling).

- [Add SSID](add-ssid), [Generate SSIDs](generate-ssids), and [Clear SSIDs](clear-ssids)
- Save/load SSID and AP lists
- [Clear APs](clear-aps)
- [Select APs](select-aps), [Select Stations](select-stations), and [View AP Info](view-ap-info)
- [Set MACs](set-macs)
- [Select Evil Portal HTML](select-ep-html-file)
- [Join WiFi](join) and manage saved Wi-Fi profiles
- [Upload Wardrive Logs](wardriving-direct-upload) and [Wardrive Stats](wardrive-stats) on direct-upload builds

Beginning with v1.17.0, Marauder can keep multiple Wi-Fi profiles. When reconnecting, it scans first and prioritizes a saved network that is currently visible, then falls back through the remaining saved profiles. Profiles can be viewed, replaced, or deleted from the saved-network menu.
