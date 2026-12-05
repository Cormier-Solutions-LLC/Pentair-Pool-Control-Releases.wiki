Home Assistant reaches Pentair equipment through one adapter per controller family. Confirm what your panel exposes before creating a named control.

| Controller | Home Assistant adapter | Connection |
|---|---|---|
| EasyTouch or IntelliTouch with a ScreenLogic gateway | Built-in **Pentair ScreenLogic** integration | Home Assistant connects to the gateway on the local network |
| IntelliCenter | Community **Pentair IntelliCenter** integration through HACS or manual installation | Home Assistant connects to the panel on the local network. The adapter normally uses TCP port 6681. |
| IntelliConnect, standalone IntelliFlo Wi-Fi pumps, and other Pentair cloud products | Outside the current adapter support | Check the model and integration before using this project's setup guide |

[ScreenLogic documentation](https://www.home-assistant.io/integrations/screenlogic/) · [IntelliCenter adapter and equipment list](https://github.com/joyfulhouse/intellicenter#supported-equipment)

## Feature grid

Equipment, firmware, and controller configuration determine which rows apply to an installation.

| Feature | IntelliCenter | EasyTouch or IntelliTouch via ScreenLogic | Pentair Pool Control |
|---|---|---|---|
| Pool and spa circuits | On/off | On/off | Named switch |
| Cleaner, blower, waterfall, and other configured circuits | On/off | On/off | Named switch |
| Pool and spa lights | On/off and supported light effects | On/off and gateway-wide color modes | On/off light. A light relay can also be mapped as a light. |
| Pool, spa, and air temperature | Read where reported | Read where reported | Read-only temperature sensor |
| Pool and spa target temperature | Writable setpoint through a climate or water-heater entity | Writable setpoint through a climate entity | Named thermostat with a configurable ceiling |
| Heater mode | Equipment-specific modes, including some solar, cooling, or hybrid modes | Off and heat with equipment-specific presets | Heat/off in Home Assistant for compatible climate sources. The native Alexa skill offers setpoints. |
| Pump speed, power, and flow | RPM, watts, and GPM where reported | RPM, watts, and GPM where reported | View through the original adapter entities |
| IntelliChem | pH and ORP if fitted | pH and ORP if fitted | View through the original adapter entities |
| Freeze protection and panel status | Read where reported | Read where reported | View through the original adapter entities |
| Schedules | Active schedule status where exposed | Manage schedules through the Pentair panel or app | Use Pentair schedules or Home Assistant automations |
| Pool cover | Position and movement on supported equipment and firmware | The built-in adapter has no cover entity | Use the IntelliCenter entity where available |

[ScreenLogic platform definitions](https://github.com/home-assistant/core/tree/2026.12.0/homeassistant/components/screenlogic) · [IntelliCenter heater behavior](https://github.com/joyfulhouse/intellicenter#heater-mode-and-activity)

Powering a pool circuit, configuring a pump's RPM, choosing a heater source, and changing a target temperature are separate operations. For example, the spa switch controls the circuit, while the thermostat changes the requested water temperature. A light effect or equipment action available in the original adapter may have a different interface than the named Alexa control.

Next, [[Install Home Assistant Integration]].
