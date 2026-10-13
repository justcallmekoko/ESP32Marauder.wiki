# Sniff SAE
The SAE sniffer captures WiFi traffic and filters on SAE commit frames. These frames are responsible for authentication between WPA3-enabled devices. If no access points are selected on the Marauder, all channels will by cycled during the sniffing session. If access points are selected, only the channels of the selected access points will be cycled.

> **Privacy:** SAE captures contain network identifiers and authentication material. Censor does not redact serial output or saved frames. Store and share captures only for networks you are authorized to assess. See [Privacy and Data Handling](privacy-and-data-handling).

## Menu Path
`WiFi`>`Sniffers`>`SAE Commit`

## CLI
This function is available for use via the [Marauder CLI](https://github.com/justcallmekoko/ESP32Marauder/wiki/cli). The following documentation describes command usage. The SAE Sniff function can be stopped with [stopscan](https://github.com/justcallmekoko/ESP32Marauder/wiki/stopscan).

`sniffsae`
