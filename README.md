# TFA SKY Receiver

Receives and decodes the 433 MHz signal of the TFA Dostmann SKY outdoor sensor (30.3195) with an
ESP8266 and a CC1101 radio module. The protocol was reverse-engineered from raw pulse recordings.

Outdoor readings and an optional BME280/BMP280 indoor sensor are written as JSON lines over USB, ready to be
processed by a server or Home Assistant. This firmware does not use WiFi.

Unofficial project, not affiliated with TFA Dostmann.

## Protocol

433.92 MHz, OOK with pulse distance coding: a fixed pulse of about 475 µs, followed by a gap of about 2 ms (bit 0) or 4 ms (bit 1).
The sensor sends about every 64 s and repeats each 36-bit frame three times, separated by gaps of about 8.5 ms.

| Bits | Content | Encoding |
| --- | --- | --- |
| 0-7 | Sensor ID | random after each battery change |
| 8 | Battery | 0 = OK |
| 9 | Unknown | |
| 10-11 | Channel | |
| 12-23 | Temperature | signed, LSB first, 0.1 °C |
| 24-29 | Humidity | LSB first, +36 % |
| 30-35 | Checksum | algorithm unknown |

As the checksum is not decoded, frames are validated by a majority vote across the repeats and a plausibility check.

## Wiring

Wemos D1 mini. Everything runs on **3.3 V**, the CC1101 does not tolerate 5 V.

| D1 mini | CC1101 | BME280/BMP280 |
| --- | --- | --- |
| 3V3 | VCC | VIN |
| GND | GND | GND |
| D1 (GPIO5) | GDO0 | |
| D2 (GPIO4) | | SDA |
| D3 (GPIO0) | | SCL |
| D5 (GPIO14) | SCK | |
| D6 (GPIO12) | MISO | |
| D7 (GPIO13) | MOSI | |
| D8 (GPIO15) | CSN | |

Keep the wires short and place a 100-470 µF and a 100 nF capacitor directly at the CC1101. Supply voltage dips can make it hang.

## Getting started

Requires [PlatformIO](https://platformio.org/), or use `nix develop`.

```sh
pio run -e d1_mini -t upload
pio device monitor -b 115200
```

## Output

One JSON object per line at 115200 baud, see [examples/serial_output.jsonl](examples/serial_output.jsonl):

```json
{"type":"outdoor","id":199,"channel":1,"battery_low":false,"temperature":2.1,"humidity":87,"rssi":-62,"repeats_agreeing":3,"repeats_total":3}
{"type":"indoor","sensor":"bme280","temperature":21.47,"humidity":45.0,"pressure":1008.58}
```

Other types are `boot`, `status` (every 60 s) and `log`. Skip lines that are not valid JSON, as the ESP8266 prints
boot messages at a different baud rate after a reset.

## Project layout

| Path | Contents |
| --- | --- |
| `lib/tfa_sky/tfa_sky_decoder.*` | Protocol decoder without hardware dependencies |
| `lib/tfa_sky/cc1101_receiver.*` | CC1101 setup and pulse capture |
| `src/main.cpp` | Firmware: radio supervision, indoor sensor, JSON output |
| `tools/` | Sketches for analysis: `self_check`, `rssi_scan`, `raw_capture` (`pio run -e <name> -t upload`) |

An earlier version as an ESPHome component with WiFi is on the [`esphome`](../../tree/esphome) branch.
