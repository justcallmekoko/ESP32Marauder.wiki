# Evil Portal Workflow

The following describes configuring and executing Evil Portal. Logged usernames and passwords are stored in `evil_portal_x.log` on the SD card. Use only test credentials with explicit authorization. See [evilportal](evilportal) for requirements and CLI syntax.

## Prepare HTML

Select the HTML file through **WiFi > General > Select EP HTML File**, or place `index.html` on the SD-card root. The CLI can use `evilportal -c sethtml <file.html>` or `evilportal -c start -w <file.html>`.

## Display workflow (v1.20)

1. Open **WiFi > Attacks > Evil Portal**.
2. Choose exactly one portal name from:
   - **AP Config** — `/ap.config.txt` on SD
   - **Access Points** — one retained scanned AP
   - **User SSIDs** — one retained SSID
3. Review the selected portal scope. Scanned AP and user-SSID choices show the selected name; **AP Config** shows `Portal: AP Config`, not the SSID read from the file.
4. Choose **Start Attack**.

Entering the guided Evil Portal flow clears inherited AP selections. Choosing **Access Points** selects only that AP; **User SSIDs** and **AP Config** leave no scanned AP selected. If `EPDeauth` is enabled, only the explicitly selected scanned AP can become the deauthentication target. HTML must still be prepared before starting. The review screen checks only that a portal scope was chosen; it does not validate HTML availability or display the SSID loaded from `/ap.config.txt`.

## CLI workflow

CLI Evil Portal starts immediately and retains the legacy source priority:

1. First user SSID
2. First selected AP
3. `/ap.config.txt`

Use `sniffbeacon` or `scanall` for AP collection, stop collection with `stopscan`, use `select -a <index>` for a CLI AP target, and run `evilportal -c start` to launch. `evilportal -c setap <index>` chooses an AP name but does not clear other global AP selections.
