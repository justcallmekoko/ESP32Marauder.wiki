# Wi-Fi Attacks

These functions actively transmit frames. Use them only on equipment and networks you own or have explicit permission to test.

> **Privacy:** Censor does not modify SSIDs, MAC/BSSID values, portal content, captured probe data, or other identifiers placed into transmitted frames or printed to serial. See [Privacy and Data Handling](privacy-and-data-handling).

- [Beacon Spam List](beacon-spam-list)
- [Beacon Spam Random](beacon-spam-random)
- [Rick Roll Beacon](rick-roll-beacon)
- [Probe Request Flood](probe-request-flood)
- [Deauth](deauth-flood)
- [AP Clone Spam](ap-clone-spam)
- [Evil Portal](evilportal)
- [Karma](karma)
- [Bad Message](bad-msg)
- [Association Sleep Attack](association-sleep-attack)
- [SAE Commit Flood](sae-commit-flood)
- [Channel Switch](channel-switch)
- [Quiet Time](quiet-time)

## Guided display workflow

In v1.20, selecting an attack from **WiFi > Attacks** opens the targets needed by that attack and then a **Review Attack** screen. The review shows the attack, target/profile count, and scope. **Start Attack** appears only when the plan is valid.

- AP-targeted modes select APs inside the workflow.
- Beacon List selects specific retained user SSIDs.
- Deauth, Bad Msg, and Assoc Sleep build per-AP station profiles.
- Evil Portal and Karma select one explicit portal SSID before review.
- Random/Funny/Rick Roll modes require no retained target list but still use review/start.

Existing selected APs may seed a new compatible profile, but the review screen is authoritative. Different APs may use different station modes in one Deauth, Bad Msg, or Assoc Sleep plan.

The serial [attack](attack) command retains its legacy selected-list behavior and does not provide the mixed per-AP review workflow.
