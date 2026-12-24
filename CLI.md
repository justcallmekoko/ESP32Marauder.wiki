# Marauder Command Line Interface

Every supported Marauder target exposes a serial CLI. It is the primary interface for headless targets and an automation/diagnostic interface for display-equipped devices.

> **Privacy:** Censor primarily protects the on-device display. The `remoteid list` command currently reuses censored labels; other CLI and serial output—including names, addresses, coordinates, scan results, portal submissions, raw `RID,` telemetry, and motion-monitor status—remains uncensored. Protect terminal recordings and logs. See [Privacy and Data Handling](privacy-and-data-handling).

## Connect

- Baud rate: `115200`
- Use the device's USB serial port or its documented UART connection
- Send `help` to display the command set compiled into that exact firmware target
- Send `info` to confirm firmware version and hardware identity

For a Flipper Zero WiFi Dev Board, connect it to the Flipper, enable the Flipper USB/UART bridge on channel 0 at 115200 baud, then open the Flipper serial port from the host.

## Command Groups

- Device/admin: `help`, `info`, `reboot`, `settings`, `led`, `update`
- Lists and selection: `list`, `select`, `clearlist`, `save`, `load`, `ssid`
- Wi-Fi scans/captures: `scanall`, `sniffbeacon`, `sniffdeauth`, `sniffpmkid`, `sniffsae`, `remoteid`, `csimotion`, `stopscan`
- Analysis: `channel`, `foxhunt`, `mactrack`, `pingscan`
- Field collection: `recon`, `wardrive`, `gpsdata`, `upload`, `wardrivestats` on supported builds
- Wi-Fi connection and portal: `join`, `evilportal`
- Bluetooth: `sniffbt`, `blespam`, `blerp`, and supported spoofing commands on Bluetooth-capable targets
- Storage: SPIFFS backup/restore and SD-backed save/load operations

Command availability is hardware-dependent. The live `help` output is authoritative for the connected device.

## Usage References

- [CLI command index](cli-usage)
- [Workflow examples](workflow-examples)
- [Headless mode](headless-mode)
- [Recon](recon)
- [Wardrive](wardrive)
- [Join WiFi](join)
- [SPIFFS Backup and Restore](spiffs-backup-and-restore)

## Safety and Automation

Wait for a command acknowledgement before sending the next state-changing instruction. Stop an active scan before starting another. Scripts should parse framed/machine responses where provided instead of assuming human-readable output will never change.
