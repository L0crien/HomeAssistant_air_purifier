# ESP32 Smart Air Purifier

A DIY air purifier built around a repurposed HEPA/filter housing, PC case fans, and an ESP32 running [ESPHome](https://esphome.io/). It measures particulate matter, VOCs, temperature, humidity, and pressure, drives the fans via PWM, and shows live readings on an onboard TFT display. It integrates natively with Home Assistant and can also run standalone in **Manual** or **Auto** mode.

## Features

- **Air quality sensing** — Plantower PMSX003 (PM1.0 / PM2.5 / PM10) over UART, and a Bosch BME680 (temperature, humidity, pressure, gas resistance) over I2C, with a derived VOC index and an overall "Air Quality" rating (`REALLY GOOD` → `REAL BAD`).
- **PWM fan control** — LEDC-driven PC fans with 5 discrete speed steps (0/25/50/75/100%) and RPM feedback via a fan tach pulse counter.
- **Three control modes**
  - **Manual** — physical button cycles fan speed.
  - **Auto** — firmware adjusts fan speed automatically from live PM2.5/VOC readings, with hysteresis to avoid hunting.
  - **HA** — fan is under direct control from Home Assistant; any local override switches out of HA mode.
- **On-device UI** — 240×320 ST7789V TFT shows AQ status, Wi-Fi strength, current mode, last action, and detailed sensor readings, plus a 3-second popup toast on every mode/speed change.
- **Home Assistant native** — exposes all sensors, the fan, and a mode select entity via the ESPHome API; no MQTT broker required.
- **Resilient by design** — boot grace period to avoid false triggers before sensors stabilize, `restore_value` on key state (mode, fan level) across reboots, safe mode, OTA updates, and a fallback AP if Wi-Fi is unreachable.

## Hardware

| Component | Notes |
|---|---|
| ESP32 dev board | `esp32dev`, ESP-IDF framework |
| Plantower PMSX003 | Laser PM1.0/2.5/10 sensor, UART |
| Bosch BME680 | Temp / humidity / pressure / gas, I2C, address `0x76` |
| ST7789V TFT, 240×320 | SPI, custom driver model |
| PC fan(s) | PWM-controlled (4-pin recommended for tach/RPM feedback) |
| Momentary push button | Mode/speed control input |
| HEPA + optional carbon pre-filter | Physical filtration stage |

### Pinout

| Signal | GPIO | Notes |
|---|---|---|
| UART TX → PM sensor RX | 17 | 9600 baud |
| UART RX ← PM sensor TX | 16 | 9600 baud |
| I2C SDA | 23 | BME680 |
| I2C SCL | 21 | BME680 |
| SPI CLK | 18 | Display |
| SPI MOSI | 19 | Display |
| Display CS | 22 | |
| Display DC | 27 | |
| Display RESET | 26 | |
| Display BACKLIGHT | 25 | |
| Fan PWM out | 14 | LEDC, 25 kHz |
| Fan RPM (tach) in | 33 | Pulse counter, pull-up, rising-edge |
| Mode button | 4 | Pull-up, active-low |

## Firmware

Built with [ESPHome](https://esphome.io/). The full device config is in [`esphome-web-4c67cc.yaml`](./esphome-web-4c67cc.yaml).

### Prerequisites

```bash
pip install esphome
```

### Secrets

The checked-in config contains placeholder Wi-Fi credentials (`YourWIFI` / `YourWifiPASS`) and a placeholder AP fallback password. **Before flashing, move these into a `secrets.yaml`** rather than committing real credentials:

```yaml
# secrets.yaml (gitignored)
wifi_ssid: "your-network"
wifi_password: "your-password"
fallback_password: "choose-a-strong-password"
```

```yaml
# in the esphome config
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: "esphome-web-4c67cc-fallback"
    password: !secret fallback_password
```

### Flash / update

```bash
esphome run esphome-web-4c67cc.yaml
```

Subsequent updates can be pushed over OTA once the device is on the network:

```bash
esphome upload esphome-web-4c67cc.yaml
```

Logs:

```bash
esphome logs esphome-web-4c67cc.yaml
```

## Operation

### Control modes

| Mode | How fan speed is set | How to enter |
|---|---|---|
| Manual | Cycled by short button press | Short press while not already in Manual, or long-press cycle |
| Auto | Computed automatically from PM2.5 + VOC index every 10s | Long-press cycle, or default on first boot |
| HA | Set by Home Assistant fan/select calls | Automatically entered on any HA-originated fan command |

### Button controls

- **Short press (50–900 ms):** switches to Manual mode (if not already) and cycles fan speed through 0% → 25% → 50% → 75% → 100% → 0%…
- **Long press (1–5 s):** cycles control mode Manual → Auto → HA → Manual…

### Auto mode logic

Every 10 seconds, if in Auto mode, the firmware picks the higher of a PM2.5-derived level and a VOC-derived level (0–4, mapped to 0/25/50/75/100% fan speed), using a small hysteresis band so speed doesn't flap at threshold boundaries:

| Level | PM2.5 (µg/m³) | VOC index |
|---|---|---|
| 0 | < 4 | < 45 |
| 1 | < 11 | < 95 |
| 2 | < 34 | < 145 |
| 3 | < 54 | < 195 |
| 4 | ≥ 54 | ≥ 195 |

### Display

- Top bar: air quality rating, Wi-Fi signal bars, current mode.
- "Last action" line: most recent mode/speed change.
- PM1 / PM2.5 / PM10 readings, color-coded by severity.
- Temperature, humidity, pressure.
- VOC index and raw gas resistance, color-coded.
- Fan speed % and RPM (red if the fan reports near-zero RPM while commanded on — useful for spotting a stalled or disconnected fan).
- Any mode/speed change shows a 3-second full-screen popup before returning to the main view.

## Home Assistant integration

The device uses the native ESPHome API (`api:`), so it's auto-discovered by the ESPHome integration in Home Assistant — no manual YAML or MQTT setup required. Once added, you get:

- `fan.air_purifier_fans` — on/off + speed (0–100%), controllable from HA or automations.
- `select.air_purifier_mode` — Manual / Auto / HA.
- Sensors: PM1.0, PM2.5, PM10.0, temperature, humidity, pressure, air gas resistance, VOC index, fan RPM, Wi-Fi signal.
- Text sensors: Air Quality, Last Action.

Controlling the fan entity directly from Home Assistant automatically switches the device into HA mode.

## Troubleshooting

- **No PM readings after boot:** the firmware waits up to 65s on boot for the first PMSX003 reading; check UART wiring (TX/RX not swapped) and 5V supply to the sensor if it never arrives.
- **RPM reads 0 with fan commanded on:** check the tach wire on GPIO33 and that the fan is a 3/4-pin type with a tach output; 2-pin fans have no RPM signal.
- **BME680 not detected:** confirm the I2C address (`0x76` here — some breakouts use `0x77`) and check the `i2c: scan: true` boot log output.
- **Device unreachable after a bad config push:** it will fall back to the `esphome-web-4c67cc-fallback` AP; connect to that and reflash.

## License

Add a license of your choice (e.g. MIT) here.
