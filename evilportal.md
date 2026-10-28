# evilportal

Evil Portal creates a rogue access point and web server. Clients that connect are redirected to the selected HTML page. Submitted values can appear on the screen, serial output, and `evil_portal_x.log`. Stop it with `stopscan` or the target's normal scan-exit control.

> **Privacy:** Censor does not protect submitted credentials, portal logs, serial output, HTML content, or configuration files. Use only test credentials with explicit authorization and remove collected data securely. See [Privacy and Data Handling](privacy-and-data-handling).

## Requirements

Evil Portal requires:

- An AP name from `/ap.config.txt`, one retained AP, or one user SSID
- An HTML file on the SD card, normally `/index.html` or one selected with **Select EP HTML File**/`sethtml`

## Display workflow (v1.20)

Open **WiFi > Attacks > Evil Portal**, choose **AP Config**, **Access Points**, or **User SSIDs**, review the selected portal scope, and choose **Start Attack**. Scanned AP and user-SSID choices show the selected name; **AP Config** shows `Portal: AP Config` rather than the SSID loaded from the file. Entering this flow clears inherited AP selections. If `EPDeauth` is enabled, only an AP explicitly chosen through **Access Points** can be used as the deauthentication target.

See [Evil Portal Workflow](evil-portal-workflow) for the complete sequence.

## CLI behavior

CLI startup retains this AP-name priority:

1. First user SSID
2. First selected AP
3. `/ap.config.txt`

Collect APs with `sniffbeacon` or `scanall`, then stop collection with `stopscan`. The CLI starts immediately and does not show the display review screen.

### Usage

`evilportal [-c start [-w <html.html>]/sethtml <html.html>/setap <ap index>]`

| Argument | Description |
| --- | --- |
| `-c start` | Start with the configured AP name and default/selected HTML |
| `-c sethtml <file>` | Select an SD-card HTML file |
| `-c setap <index>` | Use the AP at the retained-list index as the rogue AP name |
| `-w <file>` | Select HTML while starting |

Examples:

- `evilportal -c start`
- `evilportal -c sethtml apple.html`
- `evilportal -c start -w CoxWifi.html`
- `evilportal -c setap 2`
