# Probe Request Attack workflow

## Display workflow

1. Populate the AP list with **WiFi > Sniffers > Beacon Sniff** or **Scan AP/STA**.
2. Open **WiFi > Attacks > Probe Req Flood**.
3. Select one or more APs inside the attack.
4. Choose **Review / Continue**, confirm the scope, and choose **Start Attack**.

## CLI workflow

1. Run `sniffbeacon` or `scanall`, then stop collection with `stopscan` before continuing.
2. Review `list -a`.
3. Select authorized APs with `select -a <indices>`.
4. Run `attack -t probe`.

The CLI starts from the global selected AP list and does not show the display review screen.
