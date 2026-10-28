# Scan APs
<p align="left">
  <img alt="ESP32 WROOM-32U" src="https://github.com/justcallmekoko/ESP32Marauder/blob/master/pictures/icons/beacon_sniff_22.bmp?raw=true" width="100">
</p>

In v1.20, use **WiFi > Sniffers > Beacon Sniff** for an AP-only scan. Unique BSSIDs are retained in the access-point list for later viewing and authorized AP-targeted operations.

AP-only scanning is sufficient for AP or broadcast target modes. Use [Scan AP/STA](scan-all) when a workflow needs discovered stations or station-to-AP relationships.

> **Privacy:** AP scans expose SSIDs, MAC/BSSID values, security details, and proximity. Censor masks supported display fields only; PCAP, list, and serial data remain uncensored. See [Privacy and Data Handling](privacy-and-data-handling).

The CLI equivalent for AP-only collection is `sniffbeacon`; the old `scanap` command is not present in v1.20. Stop collection with `stopscan`.
