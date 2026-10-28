# Wi-Fi Sniffers

Sniffers observe Wi-Fi management/data activity and can save compatible captures to SD as PCAP files when storage is available.

> **Privacy:** Wi-Fi observations can expose SSIDs, MAC/BSSID values, probe activity, relationships, and packet contents. Censor masks supported identifiers on the display. The `remoteid list` CLI currently reuses censored labels, but other serial output and PCAP/log files remain uncensored. See [Privacy and Data Handling](privacy-and-data-handling).

- [Scan APs](scan-aps), [Scan Stations](scan-stations), and [Scan All](scan-all)
- [Probe Request Sniff](probe-request-sniff) and [Beacon Sniff](beacon-sniff)
- [Raw Sniff](raw-sniff)
- [Deauth Sniff](deauth-sniff)
- [EAPOL/PMKID Scan](eapol-pmkid-scan)
- [Channel Analyzer](channel-analyzer)
- [Packet Count](packet-count) and [Packet Monitor](packet-monitor)
- [Signal Monitor](signal-monitor)
- [Fox Hunt](fox-hunt)
- [Detect Pwnagotchi](detect-pwnagotchi)
- [SAE Commit capture](sniffsae)
- [Remote ID](remote-id) detection and focused tracking
- [CSI Motion Monitor](csi-motion-monitor) for passive, calibrated motion sensing from Wi-Fi channel changes

For durable multi-radio survey sessions rather than a single capture, use [Recon](recon). For location-tagged AP/station logs, use [Wardrive](wardrive).
