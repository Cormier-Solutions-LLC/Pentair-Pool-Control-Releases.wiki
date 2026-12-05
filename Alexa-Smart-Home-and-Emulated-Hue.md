These routes expose Home Assistant aliases as Alexa devices. For “Alexa, ask Pool Control” commands, use [[Native Alexa Skill]].

## Home Assistant Link

1. Verify your aliases in Home Assistant.
2. In **Settings → Voice assistants**, enable Alexa. Open **Expose** and choose the aliases for lights, circuits, temperatures, or thermostats you want to expose.
3. In the Alexa app, enable **Home Assistant Smart Home** and complete account linking. Discover devices.
4. Try a direct command such as “Alexa, turn on Pool Lights.” If Alexa sees both the raw Pentair source and its alias, expose one or give the two entries different names.

[Nabu Casa Alexa setup](https://support.nabucasa.com/hc/en-us/articles/25619363899677-Configuring-Amazon-Alexa-to-work-with-Home-Assistant)

## Manual Home Assistant Smart Home skill

Use Home Assistant's official Smart Home instructions to create the Alexa skill, AWS Lambda relay, and account linking. Use an explicit entity allowlist in the existing configuration. Replace these examples with your actual Home Assistant entity IDs. Merge the filter into an existing `alexa:` block.

```yaml
alexa:
  smart_home:
    locale: en-US
    filter:
      include_entities:
        - light.pool_lights
        - switch.backyard_spa
        - sensor.pool_water
        - climate.spa_thermostat
```

After applying the configuration, link the skill and discover devices. [Home Assistant Smart Home skill instructions](https://www.home-assistant.io/integrations/alexa.smart_home/)

## Emulated Hue

Use this route for on/off on a compatible Echo that can discover the virtual bridge on the local network. Echo discovery requires the bridge to listen on local port 80. Use the installation-specific configuration in the Home Assistant guide if another service occupies the port.

```yaml
emulated_hue:
  listen_port: 80
  expose_by_default: false
  entities:
    light.pool_lights:
      hidden: false
    switch.backyard_spa:
      hidden: false
```

Apply the configuration, discover devices in Alexa, and test on/off. Temperature queries and setpoints use one of the full-featured routes in [[Alexa Options]]. [Emulated Hue configuration and troubleshooting](https://www.home-assistant.io/integrations/emulated_hue/)
