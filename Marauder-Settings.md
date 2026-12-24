# Marauder Settings

Settings are available through `Device` > `Settings` and through the [`settings`](settings-cmd) CLI command.

| Name | Default | Description |
| --- | --- | --- |
| `ForcePMKID` | `false` | Send deauthentication frames when configured during PMKID capture |
| `ForceProbe` | `false` | Actively stimulate configured probe-capture behavior |
| `SavePCAP` | `true` | Enable compatible SD captures and wardrive saving; disabling it shows `SD OFF` on the full-size wardrive dashboard |
| `EnableLED` | `true` | Enable the status LED on hardware that provides one |
| `EPDeauth` | `false` | Allow Evil Portal to deauthenticate selected AP targets |
| `ChanHop` | `false` | Hop channels automatically during compatible sniffing modes |
| `Censor` | `false` | Mask supported Wi-Fi, Bluetooth, and Remote ID identifiers shown on the display |

Saved Wi-Fi profiles, upload credentials, and geofences are stored in the settings database but are managed through their task-specific menus rather than as simple toggles.

## Touch calibration

On supported resistive ILI9341 touch displays, select **Device > Settings > Calibrate Touch** and follow the on-screen corner prompts. A success or failure message remains visible briefly after the prompts. The measured values are saved in NVS for the current screen orientation and applied immediately. Portrait and landscape values are stored separately.

This option is not shown on capacitive-touch or CYD-touch targets. If no valid saved calibration exists, the firmware uses the built-in calibration values for that hardware and orientation. A failed calibration also falls back to those values. Re-run the menu option if touch positions drift or after changing the display assembly.

Active-transmission settings can disrupt networks. Enable them only for authorized tests and return them to a safe state afterward.

## Censor

`Censor` is intended for screenshots and recordings where nearby device identifiers should not be exposed. The change takes effect immediately when the setting is enabled or disabled; a reboot is not required.

When enabled:

- Wi-Fi names, Bluetooth names, and other displayed device names keep their first three characters and replace the remainder with `X`.
- MAC addresses and BSSIDs keep their first two bytes and replace the remaining bytes with `XX`.
- Remote ID UAS IDs and operator IDs are masked as names; fallback transmitter MAC addresses are masked as MACs. Self ID descriptions and coordinates remain visible.

Examples:

```text
ExampleNetwork  -> ExaXXXXXXXXXXX
AA:BB:CC:DD:EE:FF -> AA:BB:XX:XX:XX:XX
```

Censor is a display-safety feature, not a data-redaction mode. It does **not** change underlying scan records, target selection, saved PCAP files, wardriving logs, uploads, or other stored/exported data. Most serial and CLI output remains uncensored; `remoteid list` is the current exception because it reuses the censored display label. Raw `RID,` telemetry and Remote ID log/GPX files remain uncensored. Review the entire frame before publishing a recording because channels, signal levels, location data, and other context may still reveal information. See [Privacy and Data Handling](privacy-and-data-handling) for the full data-handling guidance.
