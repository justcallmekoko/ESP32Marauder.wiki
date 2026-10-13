# sniffbeacon
Sniffs and displays information on beacon frames transmitted from access points. Beacon frames contain important information about access points. The sniffing sessions can be ended with [`stopscan`](stopscan). While the `sniffbeacon` function is running, Marauder will automatically cycle through channels to capture as much traffic as possible. For more information on beacon frames, see [Beacon Frame](https://en.wikipedia.org/wiki/Beacon_frame)

> **Privacy:** Beacon output can expose SSIDs, MAC/BSSID values, security details, and proximity. Censor does not redact serial output or saved captures. See [Privacy and Data Handling](privacy-and-data-handling).

## usage
`sniffbeacon`
