# Scan AP/STA

Scans both access points and stations, retains them in their respective lists, and records observed station-to-AP relationships. Channel selection is cycled automatically. Use this combined scan before station-scoped attack profiles so Marauder knows which stations belong to each AP.

> **Privacy:** Scan lists contain uncensored network and client identifiers and may reveal observed relationships. Censor masks supported display fields only; serial and retained list data remain uncensored. See [Privacy and Data Handling](privacy-and-data-handling).

## Menu Path

**WiFi > Sniffers > Scan AP/STA**

## CLI

Use `scanall`. Stop the scan with `stopscan`.
