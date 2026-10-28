# Scan Stations

v1.20 does not provide a separate station-scan menu or `scansta` CLI command. Use **WiFi > Sniffers > Scan AP/STA** so Marauder can collect APs, stations, and their observed relationships in one pass. The CLI equivalent is `scanall`.

Station-aware attack modes depend on those relationships. A station that has not been associated with a retained AP cannot be assigned to that AP's profile.

> **Privacy:** Station scans expose client MAC addresses and may reveal relationships to access points. Censor masks supported display fields only; serial and retained list data remain uncensored. See [Privacy and Data Handling](privacy-and-data-handling).
