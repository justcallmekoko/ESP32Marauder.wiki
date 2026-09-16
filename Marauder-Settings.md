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

Saved Wi-Fi profiles, upload credentials, and geofences are stored in the settings database but are managed through their task-specific menus rather than as simple toggles.

Active-transmission settings can disrupt networks. Enable them only for authorized tests and return them to a safe state afterward.
