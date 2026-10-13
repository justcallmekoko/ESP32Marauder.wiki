# MAC Track
MAC Track stores detected MAC addresses from WiFi and Bluetooth captures live. If GPS is enabled, captured MACs will be associated with location data based on their first detected location and their most recent detection location. MACs will be displayed in a ranked order based on number of frames captured from that MAC. MACs with a large enough delta between "first spotted" and "most recently spotted" location will be displayed at the top of the list as these are most likely to be considered "Following". Any WiFi data from a MAC address which has met the "Following" threshold will be stored in a PCAP file.

> **Privacy:** MAC Track can associate device addresses with precise first/last-seen locations and save related traffic. Censor affects supported display fields only; GPS data, serial output, and PCAP files remain uncensored. See [Privacy and Data Handling](privacy-and-data-handling).

## Menu Path
`WiFi`>`Sniffers`>`MAC Monitor`

## CLI
`mactrack`
