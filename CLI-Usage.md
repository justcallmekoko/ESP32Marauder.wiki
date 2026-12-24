# CLI Command Index

Run `help` on the connected Marauder for the exact command and option set compiled for that target. The links below provide task-specific documentation for commonly used commands.

## Device and Storage

- [help](help), [info](info), [reboot](reboot-cmd), [settings](settings-cmd), [led](led)
- [save](save-cmd), [load](load-cmd), [SPIFFS backup/restore](spiffs-backup-and-restore)

## Wi-Fi and Network

- `scanall`, [sniffbeacon](sniffbeacon), [select](select), [list](list), [clearlist](clearlist). The old `scanap` and `scansta` commands are not present in v1.20.
- [channel](channel), [foxhunt](fox-hunt), [mactrack](mactrack)
- [sniffbeacon](sniffbeacon), [sniffdeauth](sniffdeauth), [sniffpmkid](sniffpmkid), [sniffsae](sniffsae), [stopscan](stopscan)
- [remoteid](remote-id) `scan`, `list`, `track`, and `clear`
- [csimotion](csi-motion-monitor#headless-and-serial-use) `start`, `status`, and `recalibrate`; use `stopscan` to exit
- [attack](attack), [evilportal](evilportal), [join](join), [pingscan](pingscan)

## Field Collection and Bluetooth

- [recon](recon), [wardrive](wardrive), [gpsdata](gpsdata), [upload](wardriving-direct-upload), [wardrivestats](wardrive-stats)
- [sniffbt](sniffbt)
- [blerp](blerp-check) `[-t <index>|-s]` on Bluetooth-capable targets
- `blespam -t <sourapple/applejuice/google/samsung/windows/flipper/all>` and [spoofat](spoof-airtag). The old standalone BLE-spam commands and `btwardrive` are not present in v1.20.
