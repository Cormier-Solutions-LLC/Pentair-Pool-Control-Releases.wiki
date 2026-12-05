Start at the panel and check each layer separately.

1. Check the equipment in the Pentair panel or app. Confirm it is in the expected operational mode and that its interlocks permit the requested behavior.
2. In Home Assistant, open the original ScreenLogic or IntelliCenter entity. Verify the source reading and, when appropriate, exercise an existing light.
3. Open its Pentair Pool Control alias. Confirm the entity is available and check the actual entity ID, kind, state, and any configured temperature ceiling.
4. Use the selected Alexa route. For a first write test, turn a light on and off under observation. Check the result in Home Assistant and at the pool. For a thermostat, choose an approved setpoint within the displayed limits.
5. If a command was sent but the panel state did not change, record the command, timestamp and time zone, alias state, upstream entity state, adapter family, and installed versions. Include relevant Home Assistant or CloudWatch log excerpts with account information and credentials removed.

| Symptom | Inspect |
|---|---|
| Pentair Pool Control is missing from **Add integration** | Confirm the extracted manifest path, supported Home Assistant version, and restart. Inspect **Settings → System → Logs** for loading errors. |
| No eligible source appears | Confirm that the supported adapter is installed and the source entity is enabled. A thermostat also needs an online source with a writable single setpoint. |
| Alias is unavailable | Check the original Pentair entity. If its integration was replaced and a new entity was created, use **Reconfigure** to bind the alias to the new source. |
| Circuit or light says the request was sent but shows the old state | Check the original entity and panel. The alias follows upstream state updates. Pentair may delay or decline a command because of a schedule, service mode, or interlock. |
| Alexa asks you to link again | Recheck Alexa Account Linking, the Home Assistant URL and certificate, and the linked user's access. Enable the development skill in the Amazon account used by the Echo. |
| Native Alexa skill cannot reach Home Assistant | Check Lambda's ability to reach the configured HTTPS origin, including its certificate and any reverse proxy rules. Lambda rejects redirects. Check AWS logs and Home Assistant logs around the same time. |
| Native Alexa skill does not recognize a device | Check that the interaction model built successfully, the spoken name resolves to one slot ID, and that ID is present in `POOL_DEVICES` with the current alias entity ID. |
| A read-only user gets a control error | Use a linked Home Assistant user that has control permission if writes are intended. |
| Alexa rejects a setpoint | Check both the source range and the configured ceiling, and confirm the spoken unit or Lambda's default. The error reports the bounds in Home Assistant's display unit. |
| Alexa Smart Home or Hue lists duplicate devices | Compare Alexa's devices with the configured exposure list. Keep a single exposure or distinct names for controls you intentionally expose through multiple routes. |
| Emulated Hue discovery finds nothing | Verify the Echo and bridge can reach one another on the local network, the bridge listens on port 80, and the selected entity is marked visible in the YAML. |

## What release testing covers

The v1.1.1 release passed its Home Assistant and Node.js checks against the tagged sources on `cormier-runners`. All four public downloads matched the release build. Tests cover Home Assistant configuration, entity updates, OAuth bearer permissions at the HTTP endpoint, Alexa request handling, source outages, and temperature validation with simulated Pentair equipment. A live Alexa account-linking session and operation of your physical Echo and Pentair panel are field checks for the installation.

See [[Releases and Maintenance]] for the local test commands.
