Run this Docker container on a computer that can reach the pool controller over the local network. The US English **Pool Control** Alexa Custom Skill sends signed requests from AWS Lambda to the bridge. The bridge talks directly to the controller. The same Alexa Lambda and voice model also support the Home Assistant integration.

| Controller | Bridge platform | Local connection |
|---|---|---|
| EasyTouch or IntelliTouch with a ScreenLogic protocol adapter | `screenlogic` | Adapter LAN IP, TCP 80 by default |
| IntelliCenter | `intellicenter` | Controller LAN IP, TCP 6681 or WebSocket 6680 depending on firmware and panel configuration |

Choose one controller per container. The supported commands are circuit or light on/off and status, last reported water temperature, heating setpoint read, and bounded heating setpoint write. Names and available controls depend on the equipment. Setpoint writes use whole degrees in the panel's native unit. For control, test a light under observation and compare its state with the panel.

## Download v1.3.0

- [Standalone Docker bridge ZIP](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/download/v1.3.0/pentair-alexa-bridge-1.3.0.zip)
- [Alexa Lambda ZIP](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/download/v1.3.0/pentair-alexa-lambda-1.3.0.zip)
- [Alexa US English interaction model](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/download/v1.3.0/pentair-alexa-en-US-1.3.0.json)
- [SHA-256 checksums](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/download/v1.3.0/pentair-pool-control-1.3.0-sha256.txt)

Use matching versions and follow [[Releases and Maintenance]] to verify the files.

## Run the local container

1. Extract the bridge ZIP and open the extracted folder. Build from this directory with `docker build -t pentair-alexa-bridge .`. The image builds for Linux AMD64 and ARM64. Use Linux containers on Docker Desktop for macOS or Windows. Keep a copy of the selected example as `pentair.json` and set the correct controller address and transport. The example addresses and equipment IDs are placeholders.
2. To list the connected panel's circuit and body IDs, run `docker run --rm --mount "type=bind,src=<absolute path to pentair.json>,dst=/config/pentair.json,readonly" pentair-alexa-bridge --list-devices`. Keep only the Alexa aliases you intend to expose. Use `write: true` for each device intended to accept writes. A writable body also needs the actual panel unit, minimum and maximum. Confirm the limits at the panel. The bridge caps the configured maximum at 104°F or 40°C.
3. Generate a 32-byte random key, for example with `openssl rand -hex 32`. Store it as `PENTAIR_BRIDGE_KEY` in both Lambda and a local `bridge.env` file outside any published source. Keep the JSON and environment file private.
4. Run the container. Point an HTTPS reverse proxy or private network ingress at its port 8080. Expose `POST /alexa` to the Lambda over HTTPS with a trusted certificate. Keep native controller ports on the LAN. This example binds the bridge to the Docker host's loopback for a reverse proxy running on the same host.

```sh
docker run -d --name pentair-alexa-bridge --restart unless-stopped \
  --env-file bridge.env -p 127.0.0.1:8080:8080 \
  --mount "type=bind,src=<absolute path to pentair.json>,dst=/config/pentair.json,readonly" \
  pentair-alexa-bridge
```

Check `http://127.0.0.1:8080/healthz` for process health, and use `--list-devices` for a controller connection check. Keep a single bridge replica per controller for replay protection and ordered commands. Use a host with synchronized time.

## Add or discover the bridge

| Setup | How it works |
|---|---|
| **Manual** | Set Lambda's `PENTAIR_BRIDGE_URL` to the HTTPS origin, for example `https://pool.example.com`. Lambda supplies the fixed `/alexa` path. A manually entered origin takes precedence. |
| **DNS discovery** | Set Lambda's `PENTAIR_BRIDGE_DISCOVERY_DOMAIN` to your DNS zone, for example `example.com`. Publish exactly one `_pentair-pool._tcp.example.com.` SRV record to `pool.example.com.` on port 443. The target must be in that zone, resolvable by Lambda, and have a trusted certificate for its hostname. |
| **Local discovery** | Set `PENTAIR_MDNS_ADDRESS` to the LAN IPv4 address of the HTTPS frontend and `PENTAIR_MDNS_HOST` to its HTTPS certificate hostname. The container advertises `_pentair-pool._tcp.local.` on port 443. Confirm it from the LAN with `dns-sd -B _pentair-pool._tcp local.` or `avahi-browse -rt _pentair-pool._tcp`. Use host networking on Linux or a network that forwards multicast to the LAN. Standard Docker Desktop networking may not publish LAN multicast. Manual entry and DNS discovery work independently of mDNS. |

For Linux host networking, replace the `-p` option with `--network host` and set `PENTAIR_BIND_ADDRESS=127.0.0.1` when the proxy runs on the same host. The bridge can advertise by mDNS while the HTTP backend stays on loopback. The Echo reaches this bridge through the custom skill's HTTPS endpoint. Thread is a separate IPv6 network transport. [Thread Group overview](https://www.threadgroup.org/What-is-Thread/Overview)

## Set up the Alexa Custom Skill

1. Create an English (US) Custom Skill in the Alexa Developer Console. Import `pentair-alexa-en-US-<version>.json` and build the model. Create a Node.js 24 AWS Lambda in the Alexa region with `index.handler` and a timeout of at least eight seconds. Upload the matching `pentair-alexa-lambda-<version>.zip`. Enable **Skill ID verification** on its Alexa Skills Kit trigger, and set the skill endpoint to the Lambda ARN. [Amazon's Lambda setup](https://developer.amazon.com/en-US/docs/alexa/custom-skills/host-a-custom-skill-as-an-aws-lambda-function.html)
2. Set `ALEXA_SKILL_ID`, `PENTAIR_BRIDGE_KEY`, and either the manual URL or the DNS discovery domain. `DEFAULT_TEMPERATURE_UNIT` accepts `fahrenheit` or `celsius`. Leave Alexa Account Linking disabled for the standalone setup.
3. Enroll the intended Alexa account. Temporarily set `PENTAIR_LOG_ALEXA_USER_ID=1` and launch your own development skill while signed into the intended account. In the Lambda's private CloudWatch log, find the enrollment message and copy the Alexa user ID into `PENTAIR_ALEXA_USERS`. Disable enrollment logging by removing `PENTAIR_LOG_ALEXA_USER_ID`. For more than one authorized account, list explicitly approved IDs separated by commas. Treat account IDs as private.
4. Test in **Development** with the intended account. Start with “Alexa, ask Pool Control if the pool lights are on.” The interaction model also includes aliases such as `spa`, `spa_water` and `spa_heater`. Configure an alias in the bridge before using it. The skill blocks equipment requests from accounts outside its allowlist. The bridge verifies each signed command and rejects stale or repeated request IDs.

This distribution is for an individually configured development skill. Physical controller and Echo validation are tracked on the [public roadmap](https://github.com/orgs/Cormier-Solutions-LLC/projects/9).
