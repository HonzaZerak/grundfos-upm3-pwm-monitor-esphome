# Grundfos UPM3 circulation pump monitor via PWM feedback (ESPHome)

Reads the **PWM feedback output of a Grundfos UPM3** (and similar UPM/UPML) circulation pump with an ESP8266 and
shows whether the pump is running – without touching the pump's power or control. Optional **DS18B20** temperatures
(e.g. hot water tank and boiler room) on two one-wire buses.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* "UPM3 PWM frekvence" – feedback frequency in Hz (~75 Hz when the pump runs)
* "UPM3 čerpadlo běží" – running binary sensor (frequency > 20 Hz, with debounce)
* Optional: two DS18B20 probes (remove the `one_wire` and `dallas_temp` blocks if you don't need them)

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities from my installation (entity names in Czech).*

## Hardware used
* **ESP8266 NodeMCU**, powered from a USB charger
* One extra wire (yellow) into the free PWM-feedback pin of the pump's signal connector, connected **directly** to the
  ESP – no optocoupler, no resistor. The UPM3 feedback output is open collector, the ESP's internal pull-up
  (`pullup: true` in the YAML) provides the 3.3 V level.
* Optional: DS18B20 probes + 4k7 pull-up

## Wiring
| UPM3 signal cable | ESP (NodeMCU) |
|---|---|
| pin 3 – yellow (PWM out) | D6 (GPIO12) |
| pin 2 – blue (signal GND) | GND |
| pin 1 – brown (PWM in) | not connected |
| DS18B20 bus 1 / 2 (optional) | D1 (GPIO5) / D2 (GPIO4), 4k7 pull-up |

Check the colours/pinout of your pump's signal cable in the Grundfos documentation. The signal cable is low voltage,
but the pump itself is on 230 V – work only with the pump disconnected.
Each DS18B20 has its own bus, so no address is needed – it works as is. Entity names are in Czech.

### Photos
![UPM3 pump with the signal cable](docs/pump-signal-cable.jpg)
*Viessmann Vitodens boiler with a Grundfos UPM3 15-75. Left: 230 V power plug (don't touch). Right: the small black
signal connector – the yellow wire is the added PWM feedback output going to the ESP (D6).*

![Signal connector](docs/signal-connector.jpg)
*The original signal cable from the boiler uses only brown (PWM in) and blue (signal GND); the feedback pin is free.*

![Running history in Home Assistant](docs/ha-running-history.jpg)
*"UPM3 čerpadlo běží" (pump running) history in Home Assistant – yellow = running.*

## Code
The complete ESPHome firmware is in **[`grundfos-upm3-monitor.yaml`](grundfos-upm3-monitor.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `grundfos-upm3-monitor.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## More projects by ZetorX

* [bosch-oven-dbus-esphome](https://github.com/HonzaZerak/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/HonzaZerak/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/HonzaZerak/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [acer-projector-rs232-esphome](https://github.com/HonzaZerak/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [opentherm-boiler-esphome](https://github.com/HonzaZerak/opentherm-boiler-esphome) – OpenTherm gas boiler control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/HonzaZerak/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/HonzaZerak/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/HonzaZerak/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/HonzaZerak/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Sledování oběhového čerpadla Grundfos UPM3 přes PWM zpětnou vazbu (běží / neběží, frekvence) + volitelně teploty DS18B20.
