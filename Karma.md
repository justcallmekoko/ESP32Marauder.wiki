# Karma

Karma creates an Evil Portal whose AP name is selected from retained probe-request SSIDs. Prepare an Evil Portal HTML file and collect probe requests first.

## Display workflow (v1.20)

1. Run **WiFi > Sniffers > Probe Request Sniff**.
2. Prepare/select the Evil Portal HTML file.
3. Open **WiFi > Attacks > Karma**.
4. Choose one retained probe-request SSID.
5. Review the portal name and choose **Start Attack**.

Entering the guided Karma flow clears inherited AP selections, so old `EPDeauth` targets are not carried into the new plan.

## CLI

`karma -p <index>` starts immediately using the retained probe-request SSID at that index. The CLI does not show the guided review screen.

> **Privacy:** This function rebroadcasts an SSID learned from probe traffic and can collect portal submissions. Censor does not alter the transmitted SSID or protect submissions, logs, or serial output. Use only with explicit authorization and test credentials. See [Privacy and Data Handling](privacy-and-data-handling).
