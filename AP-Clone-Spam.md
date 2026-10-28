# AP Clone Spam

AP Clone Spam broadcasts copies of retained access points with spaces appended to their SSIDs.

## Display workflow

1. Populate the AP list with **WiFi > Sniffers > Beacon Sniff** or **Scan AP/STA**.
2. Open **WiFi > Attacks > AP Clone Spam**.
3. Select one or more APs inside the guided target picker.
4. Choose **Review / Continue**, verify the scope, and choose **Start Attack**.

The function can be stopped with the target's normal scan-exit control.

> **Privacy:** This function rebroadcasts selected SSIDs with generated randomized locally administered frame addresses. Censor does not alter transmitted SSIDs or serial output. Use only with networks you are authorized to test. See [Privacy and Data Handling](privacy-and-data-handling).

See [AP Clone Spam workflow](ap-clone-spam-workflow) for CLI usage.
