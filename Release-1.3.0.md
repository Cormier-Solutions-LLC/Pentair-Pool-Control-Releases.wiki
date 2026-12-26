[Download Pentair Pool Control 1.3.0](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/tag/v1.3.0)

## Changes

Pentair Pool Control 1.3.0 lists the configured aliases a Home Assistant user can read. Each entry reports availability and permitted operations. The existing authenticated control endpoint enforces the user's permissions and temperature limits.

## Upgrade

Verify the downloads against the SHA-256 file. Replace the integration files under `custom_components/pentair_pool_control` and restart Home Assistant. Keep existing mappings and credentials. Confirm that the original adapter and aliases report state. Use matching skill assets if updating Alexa.

## Known limitations

The integration requires Home Assistant 2026.12 or newer. A sent command is an acknowledgment. Confirm the reported state separately. Tests used simulated adapters. Physical controllers and Echo hardware were not tested.

[[Install Home Assistant Integration]] · [[Releases and Maintenance]]
