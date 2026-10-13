# Marauder Settings

Settings are available through `Device` > `Settings` and through the [`settings`](settings-cmd) CLI command.

| Name | Default | Description |
| --- | --- | --- |
| `ForcePMKID` | `false` | Send deauthentication frames when configured during PMKID capture |
| `ForceProbe` | `false` | Actively stimulate configured probe-capture behavior |
| `SavePCAP` | `true` | Save compatible captures as PCAP files when SD storage is available |
| `EnableLED` | `true` | Enable the status LED on hardware that provides one |
| `EPDeauth` | `false` | Allow Evil Portal to deauthenticate selected AP targets |
| `ChanHop` | `false` | Hop channels automatically during compatible sniffing modes |
| `Censor` | `false` | Mask Wi-Fi and Bluetooth identifiers shown on the display |

Saved Wi-Fi profiles, upload credentials, and geofences are stored in the settings database but are managed through their task-specific menus rather than as simple toggles.

Active-transmission settings can disrupt networks. Enable them only for authorized tests and return them to a safe state afterward.

## Censor

`Censor` is intended for screenshots and recordings where nearby device identifiers should not be exposed. The change takes effect immediately when the setting is enabled or disabled; a reboot is not required.

When enabled:

- Wi-Fi names, Bluetooth names, and other displayed device names keep their first three characters and replace the remainder with `X`.
- MAC addresses and BSSIDs keep their first two bytes and replace the remaining bytes with `XX`.

Examples:

```text
ExampleNetwork  -> ExaXXXXXXXXXXX
AA:BB:CC:DD:EE:FF -> AA:BB:XX:XX:XX:XX
```

Censor is a display-safety feature, not a data-redaction mode. It does **not** change underlying scan records, target selection, serial output, saved PCAP files, wardriving logs, uploads, or other stored/exported data. Review the entire frame before publishing a recording because channels, signal levels, location data, and other context may still reveal information. See [Privacy and Data Handling](privacy-and-data-handling) for the full data-handling guidance.
