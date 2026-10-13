# Join WiFi and Saved Profiles

Join WiFi connects Marauder to an authorized network for network scanners and direct wardrive upload.

### Menu Path

`WiFi` > `General` > `Join WiFi`

Scan for APs first, select the desired network, then enter its password. Beginning with v1.17.0, Marauder stores multiple profiles instead of a single credential pair. The saved-network menu can view, replace, and delete profiles.

When an automatic connection is needed, Marauder scans first and prioritizes a saved network that is currently visible. If none is visible, it falls back through the remaining saved profiles.

### CLI

```text
join -a <ap_index> -p <password>
```

| Argument | Required | Description |
| --- | --- | --- |
| `-a` | Yes | AP index from the current scan list |
| `-p` | Yes | Network password |

> **Privacy:** Stored credentials are sensitive, and Censor does not protect them in profiles, backups, commands, or serial output. Remove profiles before transferring or disposing of a device, and avoid exposing serial output while entering credentials. See [Privacy and Data Handling](privacy-and-data-handling).
