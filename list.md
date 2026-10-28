# list

Display retained target and observation lists. Access points, user SSIDs, and stations marked `(selected)` are available to compatible CLI operations. The guided display attack workflow maintains its own per-AP plan and review screen.

> **Privacy:** Lists can print uncensored SSIDs, device addresses, and captured identifiers to serial. Censor does not generally redact CLI output; `remoteid list` is the current exception because it reuses censored display labels. See [Privacy and Data Handling](privacy-and-data-handling).

## Usage

`list -a/-s/-c/-t/-i/-p/-b/-f/-x/-m`

| Argument | List |
| --- | --- |
| `-a` | Access points |
| `-s` | User SSIDs |
| `-c` | Stations/clients |
| `-t` | AirTags/Find My records |
| `-i` | Discovered IP addresses |
| `-p` | Retained probe-request SSIDs |
| `-b` | BLE devices |
| `-f` | Detected Flippers |
| `-x` | Detected WiFi Pineapples |
| `-m` | Detected MultiSSID devices |
