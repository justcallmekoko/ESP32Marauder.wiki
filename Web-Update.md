# Web Update

The legacy on-device `MarauderOTA` web updater is not exposed by the v1.20.0 firmware menu or CLI. The current `update` command implements SD update only; `update -w` is not functional in v1.20.0.

For normal installation, use the [JCMK Marauder Installer](https://justcallmekoko.github.io/MarauderInstaller/) and select the exact hardware target. For an application update on a device with a compatible existing partition layout, use [SD Update](sd-update) where supported.

Do not rely on older instructions that ask you to join a `MarauderOTA` network unless you are intentionally running a legacy firmware build that still includes that standalone updater.
