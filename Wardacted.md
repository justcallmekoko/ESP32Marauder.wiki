# Wardacted

[Wardacted](https://justcallmekoko.github.io/Wardacted/) is a free browser-based tool for sanitizing wardrive logs before sharing or publishing them. It supports WiGLE CSV files, other coordinate-bearing CSV files, JSON arrays, and ZIP batches.

Use Wardacted to:

- Draw polygon or circle geofences and remove records inside them.
- Apply optional exact SSID, exact MAC address, or regular-expression rules.
- Preview retained and removed record counts before downloading the result.
- Process a single log or a ZIP batch and download sanitized output.

## Basic workflow

1. Copy or download the wardrive log from the device or SD card.
2. Open [Wardacted](https://justcallmekoko.github.io/Wardacted/) in a modern browser.
3. Select the log or ZIP batch.
4. Draw the areas to redact and optionally add advanced rules.
5. Review the removal summary, then download the sanitized file or archive.

## Privacy

Log contents, geofences, filter rules, filenames, network identifiers, and output files remain in the browser. Wardacted sends only the aggregate number of redacted records to its counter. Map tiles are loaded from OpenStreetMap, so the viewed map area is disclosed to that tile service.

Wardacted does not change the original file. Keep the original private until you have reviewed the sanitized output.
