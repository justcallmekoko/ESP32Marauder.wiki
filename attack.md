# attack

Transmit Wi-Fi frames using the CLI's global retained/selected lists. This page documents the serial command. The v1.20 display interface uses a separate guided target and **Review Attack** workflow; see [Wi-Fi Attacks](wifi-attacks).

## Usage

`attack -t <type> [options]`

| Argument | Description |
| --- | --- |
| `-t beacon` | Beacon spam; requires `-l`, `-r`, or `-a` |
| `-t deauth` | Deauthentication; optionally use `-c`, `-s`, and `-d` |
| `-t probe` | Probe-request flood against selected APs |
| `-t rickroll` | Rick Roll beacon set |
| `-t badmsg` | Bad Message station attack; optionally `-c` |
| `-t sleep` | Association Sleep station attack; optionally `-c` |
| `-t sae` | SAE Commit flood against selected APs |
| `-t csa` | Channel Switch against selected APs |
| `-t quiet` | Quiet Time against selected APs |

## Beacon modes

- `attack -t beacon -l` — selected user SSIDs from the SSID list
- `attack -t beacon -r` — random SSIDs
- `attack -t beacon -a` — copies of selected retained APs

Create SSIDs with [ssid](ssid). Collect APs with `sniffbeacon` or `scanall`, stop collection with `stopscan`, then use [list](list) and [select](select).

## Deauthentication modes

- `attack -t deauth` — selected APs with a broadcast destination
- `attack -t deauth -c` — selected stations associated with selected APs
- `attack -t deauth -s AA:BB:CC:DD:EE:FF -d FF:FF:FF:FF:FF:FF` — manually specified source/destination

Use `scanall` before station targeting so AP/station relationships are retained. Selecting a station also selects its associated AP when known.

See [Deauthentication Attack Workflow](deauthentication-attack-workflow).

## Probe request flood

Collect APs with `sniffbeacon` or `scanall`, stop collection with `stopscan`, select targets with `select -a <indices>`, then run:

`attack -t probe`

All active operations can be ended with `stopscan`.
