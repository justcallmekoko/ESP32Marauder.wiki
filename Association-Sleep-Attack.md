# Association Sleep Attack

In an association sleep attack, a forged Association Request uses a station's MAC address and sets the power-management sleep bit. See the linked [research](https://papers.mathyvanhoef.com/wisec2022.pdf) for protocol details and affected implementations.

## Display workflow

Open **WiFi > Attacks > Assoc Sleep**. For each AP, choose:

- **All Stations** — every discovered station associated with that AP
- **Pick Stations** — only selected stations associated with that AP

Different APs can use different modes in one plan. **All Stations** requires discovered stations; **Pick Stations** requires at least one selected station. Verify the complete scope on **Review Attack** before choosing **Start Attack**. This attack never uses a broadcast profile.

Run [Scan AP/STA](scan-all) before building station profiles.

## CLI Usage

`attack -t sleep [-c]`

| Argument | Description |
| --- | --- |
| no `-c` | Target all discovered stations associated with selected APs |
| `-c` | Target selected stations across all retained AP/station relationships; AP selection is not required for this mode |

The CLI does not support mixed per-AP profile modes.
