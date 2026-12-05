**Pool Control** is a native Alexa Custom Skill for English (US). Alexa runs the project's Node.js handler in AWS Lambda. Lambda forwards a permitted request to Home Assistant over HTTPS using the linked user's access token. Home Assistant checks the alias and user permissions, then the Pentair adapter communicates with the panel.

For the direct ScreenLogic or IntelliCenter connection with Docker, see [[Standalone Alexa Bridge]].

## Prepare Home Assistant

1. Complete [[Install Home Assistant Integration]] with **v1.1.0 or later**. Confirm the actual entity IDs of the aliases you want the skill to use.
2. Use the external HTTPS origin of your Home Assistant instance, such as `https://home.example.com`, reachable by Alexa's account linking service and AWS Lambda with a publicly trusted certificate.
3. Use a dedicated non-administrator Home Assistant user to link the skill. A read-only user can query equipment. Writes require control permission.

## Create the development skill and Lambda function

1. In the [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask), create an **English (US)** skill named **Pool Control**. Choose **Custom → Provision your own → Start from scratch**. Copy the skill ID.
2. Open the skill's **JSON Editor** and load `pentair-alexa-en-US-<version>.json` from [GitHub Releases](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/latest). Save and build the model. The invocation name is `pool control`.
3. For a US installation, create a Lambda function in `us-east-1`. Choose **Node.js 24**, set the handler to `index.handler`, use an execution role with basic CloudWatch Logs access, and set a timeout of at least 8 seconds. Upload `pentair-alexa-lambda-<version>.zip` as the function code.
4. Configure the environment variables below. Add an **Alexa Skills Kit** trigger with **Skill ID verification** for your skill. In the Alexa Developer Console, set the default skill endpoint to the function ARN.

[Amazon's Lambda setup for Alexa custom skills](https://developer.amazon.com/en-US/docs/alexa/custom-skills/host-a-custom-skill-as-an-aws-lambda-function.html) · [AWS Node.js Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html)

| Variable | Example or purpose |
|---|---|
| `ALEXA_SKILL_ID` | The ID from the Alexa Developer Console |
| `HOME_ASSISTANT_URL` | The HTTPS origin. Use the scheme and host with no credentials, query string, or path. |
| `POOL_DEVICES` | A JSON object from Alexa slot IDs to actual Pentair Pool Control entity IDs |
| `DEFAULT_TEMPERATURE_UNIT` | Optional `fahrenheit` (the default) or `celsius` when a request omits the unit |

Set `POOL_DEVICES` on one line, using your own aliases.

```json
{"pool_lights":"light.pool_lights","spa":"switch.backyard_spa","pool_water":"sensor.pool_water","spa_water":"sensor.spa_water","spa_heater":"climate.spa_thermostat"}
```

The model also recognizes `spa_lights`, `pool`, `pool_cleaner`, `spa_blower`, `waterfall`, and `pool_heater`. A recognized device needs a corresponding mapping to work. To add a synonym, update the `PoolDevice` slot in the interaction model and rebuild it without changing the mapped ID.

## Account linking

In the Alexa developer console, enable account linking and select **Authorization Code Grant**.

| Setting | Value |
|---|---|
| Authorization URI | `https://home.example.com/auth/authorize` |
| Access token URI | `https://home.example.com/auth/token` |
| Client ID for en-US | `https://pitangui.amazon.com/` including the trailing slash |
| Client secret | Supply a unique placeholder value in the console |
| Authentication scheme | **Credentials in request body** |
| Scope | `smart_home` |

Use the same Home Assistant origin in these settings and the Lambda environment. In the console, set the test stage to **Development**. In the Alexa app under **Your Skills → Dev**, enable the skill and link the Home Assistant account. Use the same Amazon account for the development skill, Alexa app, and Echo test.

[AWS and Alexa account-linking setup in Home Assistant](https://www.home-assistant.io/integrations/alexa.smart_home/#account-linking) · [Amazon authorization code grant](https://developer.amazon.com/docs/alexaplus/account-linking/configure-authorization-code-grant)

## Voice commands

| Example | Required mapping |
|---|---|
| “Alexa, ask Pool Control to turn on the pool lights.” | `pool_lights` to a light or switch alias |
| “Alexa, ask Pool Control if the spa is on.” | `spa` to a switch alias |
| “Alexa, ask Pool Control what the spa water temperature is.” | `spa_water` to a temperature or thermostat alias |
| “Alexa, ask Pool Control what the spa heater is set to.” | `spa_heater` to a thermostat alias |
| “Alexa, ask Pool Control to set the spa heater to 98 degrees Fahrenheit.” | `spa_heater` to a thermostat alias with an appropriate ceiling |

Alexa confirms that the request was sent. Check Home Assistant or ask for the device state to see what the hardware adapter reports. The native skill does not need a Home Assistant long-lived token or an `alexa:` YAML block. The API uses the short-lived linked token and only routes the supported operations to aliases owned by Pentair Pool Control.

Continue with [[Troubleshooting and Verification]] after enabling the skill.
