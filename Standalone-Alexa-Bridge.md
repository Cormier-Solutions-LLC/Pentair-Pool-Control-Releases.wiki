Pentair Pool Control is adding a standalone Alexa option for households that run a local Docker host. Home Assistant remains an available installation path. The current [v1.1.1 downloads](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/tag/v1.1.1) use Home Assistant for Alexa requests.

| Platform | Local controller connection |
|---|---|
| ScreenLogic | ScreenLogic protocol adapter on the pool LAN |
| IntelliCenter | IntelliCenter panel on the pool LAN using TCP or WebSocket |

The Alexa custom skill can use a manually configured HTTPS address or discover the bridge from a DNS SRV record. The Docker bridge can also advertise a local DNS-SD service on a multicast-capable LAN. The Alexa Lambda reaches the bridge over HTTPS and the bridge communicates with the panel.

Physical checks for both controller types and an Echo are tracked on the [public roadmap](https://github.com/orgs/Cormier-Solutions-LLC/projects/9).
