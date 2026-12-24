# Device Menu

The Device menu contains firmware, storage, configuration, and maintenance functions. Items appear only when the target has the required hardware.

- [Update Firmware](update-firmware)
- [Device Info](device-info)
- [Settings](marauder-settings)
- [Touch calibration](marauder-settings#touch-calibration) on supported resistive-touch displays
- Display brightness
- Save/load files
- [SPIFFS Backup and Restore](spiffs-backup-and-restore)
- [SD File Browser](sd-file-browser)
- Wardrive geofences

## Geofences

Beginning with v1.17.0, GPS/SD-capable targets can configure circular wardrive exclusion zones. Each slot stores a center point, radius, and enabled state. Wi-Fi/BLE scanning and logging pause inside any enabled zone and resume outside. The wardrive badge shows **GF: IN name** in red or **GF: CLEAR** in green.

Geofences are operational filters, not safety boundaries. GPS error, poor satellite geometry, and receiver drift can move a reported point across the configured radius.
