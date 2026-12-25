# Grundfos UPM3 circulation pump → Home Assistant via PWM feedback (ESPHome)

Reads the **PWM feedback output of a Grundfos UPM3** (and similar UPM/UPML) circulation pump with an ESP8266 and
shows whether the pump is running – without touching the pump's power or control.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* "PWM frequency" – feedback frequency in Hz (~75 Hz when the pump runs)
* "Pump running" – running binary sensor (frequency > 20 Hz, with debounce)

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

## Hardware used
* **ESP8266 NodeMCU**, powered from a USB charger
* One extra wire (yellow) into the free PWM-feedback pin of the pump's signal connector, connected **directly** to the
  ESP – no optocoupler, no resistor. The UPM3 feedback output is open collector, the ESP's internal pull-up
  (`pullup: true` in the YAML) provides the 3.3 V level.

## Wiring
![Wiring schematic](docs/wiring.png)

| UPM3 signal cable | ESP (NodeMCU) |
|---|---|
| pin 3 – yellow (PWM out) | D6 (GPIO12) |
| pin 2 – blue (signal GND) | GND |
| pin 1 – brown (PWM in) | not connected |

Check the colours/pinout of your pump's signal cable in the Grundfos documentation. The signal cable is low voltage,
but the pump itself is on 230 V – work only with the pump disconnected.

### Photos
![UPM3 pump with the signal cable](docs/pump-signal-cable.jpg)
*Viessmann Vitodens boiler with a Grundfos UPM3 15-75. Left: 230 V power plug (don't touch). Right: the small black
signal connector – the yellow wire is the added PWM feedback output going to the ESP (D6).*

![Signal connector](docs/signal-connector.jpg)
*The original signal cable from the boiler uses only brown (PWM in) and blue (signal GND); the feedback pin is free.*

![Running history in Home Assistant](docs/ha-running-history.jpg)
*"Pump running" history in Home Assistant (screenshot from my HA in Czech: Běží = running, Neběží = not running) – yellow = running.*

## Code
The complete ESPHome firmware is in **[`grundfos-upm3-monitor.yaml`](grundfos-upm3-monitor.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `grundfos-upm3-monitor.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pin if needed, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## Home Assistant examples
Pump running time per day:
```yaml
sensor:
  - platform: history_stats
    name: "Pump running today"
    entity_id: binary_sensor.grundfos_upm3_monitor_pump_running
    state: "on"
    type: time
    start: "{{ today_at() }}"
    end: "{{ now() }}"
```
Dashboard card:
```yaml
type: history-graph
title: Circulation pump
hours_to_show: 24
entities:
  - binary_sensor.grundfos_upm3_monitor_pump_running
```

## Troubleshooting
* **Frequency always 0** – swap the signal wire to the other free pin; check that blue (signal GND) goes to G.
* **Pump shown as running all the time** – adjust the 20 Hz threshold in the YAML.

## ⚠️ Safety & disclaimer
* The pump and the boiler are on **230 V** – disconnect the boiler from mains before touching any connector.
* Only the low-voltage signal connector is used. **At your own risk.**

## More projects by OLAF

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
