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

## Check the standalone bridge

1. Check the Docker process with `/healthz`. From the Docker host, use `--list-devices` to verify the selected platform and see the controller's IDs.
2. Confirm Lambda can resolve and reach the HTTPS origin. Check the manual URL or the DNS SRV record and confirm the certificate matches the target. For LAN discovery, browse the mDNS service on a network that permits multicast.
3. Verify the Alexa account is allowlisted and use a read-only voice command. For a first write, turn a configured light on and off under observation and compare with the panel. See [[Standalone Alexa Bridge]] for setup and signing-key configuration.

## What release testing covers

The v1.2.0 release passed its Home Assistant, Alexa, packaging, and Docker bridge checks against the tagged sources on `cormier-runners`. All five public downloads matched the release build. The bridge tests cover signed requests, replay rejection, permissions, temperature limits, and controller configuration. Physical Pentair and Echo testing is tracked on the public roadmap.

See [[Releases and Maintenance]] for the local test commands.

## Missing controls or delayed state

Check the configured alias, its source availability and the signed-in user’s read and control permissions. After a command, wait for a new panel reading. Check state before retrying. See [[Release 1.3.0]].
