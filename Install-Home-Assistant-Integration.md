## Install the Pentair adapter

Use Home Assistant **2026.12 or newer**. Add the hardware adapter in **Settings → Devices & services**.

- **EasyTouch or IntelliTouch with a ScreenLogic gateway.** Add **Pentair ScreenLogic**. Accept discovery or follow the adapter's manual setup. [ScreenLogic documentation](https://www.home-assistant.io/integrations/screenlogic/)
- **IntelliCenter.** Install the community adapter with HACS or the adapter's manual instructions. Restart Home Assistant and add **Pentair IntelliCenter**. [IntelliCenter installation guide](https://github.com/joyfulhouse/intellicenter/blob/main/INSTALL.md)

Open the adapter in **Devices & services** and check that the equipment and readings you intend to use appear and respond.

## Install Pentair Pool Control

1. Download `pentair_pool_control-<version>.zip` from [GitHub Releases](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/latest).
2. Extract it into the Home Assistant configuration directory, alongside `configuration.yaml`. The manifest should be at `custom_components/pentair_pool_control/manifest.json` beneath that directory.
3. Restart Home Assistant. Go to **Settings → Devices & services → Add integration → Pentair Pool Control**.
4. Pick a control type, give it a distinct name, and select the source entity from the adapter. Add one entry for each control you want.
5. Open the new entity in Home Assistant and compare its readings or state with the original source. Record the actual entity ID if you plan to configure Alexa.

| Control type | Select an adapter entity | Example voice-friendly name |
|---|---|---|
| Circuit switch | A switch for a configured circuit | Backyard Spa |
| Pool light | A light or a switch that drives a light relay | Pool Lights |
| Read-only temperature | A temperature sensor, climate entity, or water heater | Pool Water |
| Thermostat with a maximum setpoint | A climate or water-heater entity that reports a writable single setpoint | Spa Thermostat |

## Set temperature limits

Enter the maximum request you want the thermostat to accept, in the unit displayed by Home Assistant. The integration takes the lower of that maximum and the source's operating maximum, with an absolute project ceiling of 104 °F (40 °C). The source also supplies the minimum. Use the setpoint appropriate to your equipment and installation. A water-heater source exposes setpoint control through the alias. Heater selection stays with the hardware adapter. [CDC hot tub temperature guidance](https://www.cdc.gov/healthy-swimming/safety/what-you-can-do-to-stay-healthy-in-hot-tubs.html)

The ceiling covers actions through this alias. Pentair still manages physical interlocks, equipment sequencing, freeze protection, and its own schedules. Changes made directly through Pentair or another Home Assistant entity can have different limits.

## Update or repair a control

Use **Reconfigure** on the Pentair Pool Control entry to edit its display name, source, or thermostat ceiling. The existing alias keeps its Home Assistant entity ID unless you change that ID in the entity settings. A source renamed through the entity registry is followed automatically. If the adapter deletes and recreates its source as a new registry entity, select the new one through **Reconfigure**.

To upgrade the integration, keep a Home Assistant backup and replace the project folder with the one from the new matching release ZIP. Restart Home Assistant and verify the original adapter and one alias before testing voice control. Keep the integration and the AWS Lambda assets on compatible versions. The native Alexa HTTP endpoint was introduced in v1.1.0.

Next, choose your [[Alexa Options]] or use [[Troubleshooting and Verification]].

## Verify control discovery after upgrading

Version 1.3.0 adds the authenticated `list_controls` operation to the existing Pentair endpoint. Check the result with a user who can read your aliases. Disabled aliases and original adapter entities should be absent. Read-only users should see no write actions. See [[Release 1.3.0]].
