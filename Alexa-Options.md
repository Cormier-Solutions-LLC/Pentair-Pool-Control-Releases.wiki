The Home Assistant custom integration and its ScreenLogic and IntelliCenter adapters have no project subscription fee. Choose an Alexa route based on the commands you need and how you want to host it.

| Route | Voice example | Capabilities | Cost and requirements |
|---|---|---|---|
| **Native Alexa Custom Skill** | “Alexa, ask Pool Control if the spa is on.” | Spoken pool-specific commands for power, status, current temperature, and heater setpoints | No Home Assistant Link subscription. Requires Alexa Developer Console, AWS Lambda, and a reachable HTTPS Home Assistant origin. Standard AWS pricing applies. |
| **Home Assistant Link** | “Alexa, turn on Pool Lights.” | Alexa device discovery and normal Smart Home controls for exposed lights, circuits, and temperature entities | Optional Nabu Casa subscription. U.S. pricing checked December 4, 2026 was $6.50/month or $65/year before tax. |
| **Manual Home Assistant Smart Home skill** | “Alexa, set Spa Thermostat to 98 degrees.” | Alexa device discovery and normal Smart Home controls using a skill you provision | No Home Assistant Link subscription. Requires Alexa and AWS accounts and a reachable HTTPS Home Assistant endpoint. Standard AWS pricing applies. |
| **Emulated Hue** | “Alexa, turn on Pool Lights.” | On/off for explicitly exposed lights and circuits through compatible Echo discovery | No subscription. Requires compatible local-network discovery and port 80. |

[AWS Lambda pricing and free tier](https://aws.amazon.com/lambda/pricing/) · [Nabu Casa regional pricing](https://www.nabucasa.com/pricing/) · [Home Assistant Alexa options](https://www.home-assistant.io/integrations/alexa/) · [Emulated Hue documentation](https://www.home-assistant.io/integrations/emulated_hue/)

The native custom skill uses the `pool control` invocation and an explicit map of spoken devices to Home Assistant entities. The Smart Home options make selected aliases discoverable as devices in Alexa. Emulated Hue is useful for on/off when local discovery works and the installation needs no Alexa temperature access.

For pool-specific voice responses, follow [[Native Alexa Skill]]. For discovery and direct device commands, follow [[Alexa Smart Home and Emulated Hue]].
