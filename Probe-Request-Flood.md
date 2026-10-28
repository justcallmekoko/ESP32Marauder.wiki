# Probe Request Flood

### Menu Location

**WiFi > Attacks > Probe Req Flood**

## Display workflow

1. Populate the AP list with **Beacon Sniff** or **Scan AP/STA**.
2. Open **Probe Req Flood**.
3. Select one or more APs inside the guided target picker.
4. Choose **Review / Continue**, verify the AP count/scope, and choose **Start Attack**.

The more APs selected, the less airtime each receives. Stop the operation with the target's normal scan-exit control.

## CLI

Collect APs with `sniffbeacon` or `scanall`, stop collection with `stopscan`, select them with `select -a <indices>`, and run:

`attack -t probe`

The CLI uses the global selected AP list and does not show the guided review screen.
