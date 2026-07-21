# FindMy Sound
FindMy Sound allows a Marauder device to connect to a device that supports the Apple FindMy Network service. If the device is in a separated status (away from its owner device for greater than 15 minutes), an alert sound can be trigger from the device. Before a device can be targeted for sound alert, a [FindMy scan](https://github.com/justcallmekoko/ESP32Marauder/wiki/airtag-sniff) must be conducted to build a list of targetable devices.

## Menu Path
`Bluetooth`>`Attacks`>`FindMy Sound`

## CLI
This function is available for use via the [Marauder CLI](https://github.com/justcallmekoko/ESP32Marauder/wiki/cli). The following documentation describes command usage. The Airtag Sniff function can be stopped with [stopscan](https://github.com/justcallmekoko/ESP32Marauder/wiki/stopscan).

### Usage
`findmy -t <index>`