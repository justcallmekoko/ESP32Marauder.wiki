# Device Menu

The Device menu contains firmware, storage, configuration, and maintenance functions. Items appear only when the target has the required hardware.

- [Update Firmware](update-firmware)
- [Device Info](device-info)
- [Settings](marauder-settings)
- Display brightness
- Save/load files
- [SPIFFS Backup and Restore](spiffs-backup-and-restore)
- [SD File Browser](sd-file-browser)
- Wardrive geofences

## Geofences

Beginning with v1.17.0, GPS/SD-capable targets can configure circular wardrive geofences. Each slot stores a center point, radius, and enabled state. The wardrive display shows when geofencing is active and logging is constrained by the configured boundary.

Geofences are operational filters, not safety boundaries. GPS error, poor satellite geometry, and receiver drift can move a reported point across the configured radius.
