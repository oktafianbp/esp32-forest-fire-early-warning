# ESP32 Multi-Sensor Forest Fire Early Warning Node

[![Multi-Sensor Fusion Alarm CI](https://github.com/oktafianbp/esp32-forest-fire-early-warning/actions/workflows/ci.yml/badge.svg)](https://github.com/oktafianbp/esp32-forest-fire-early-warning/actions/workflows/ci.yml)

Standalone 3-channel fire early-warning prototype built by **Muhammad Daffa Aqil** and **Oktafian Bayu Prakosa** for our Disaster Mitigation Systems course at UII.

* **Case Study & Pinout:** [oktafianbp.github.io/projects/forest-fire-ews/](https://oktafianbp.github.io/projects/forest-fire-ews/)
* **ROC Calibration Lab (Simulation):** [Lab 05 Report](https://oktafianbp.github.io/labs/05-fire-multisensor-roc-calibration/)

## What It Does

Single-sensor fire alarms trip easily outdoors from sunlight reflections on IR flame modules or passing smoke on gas sensors. This ESP32 perfboard node combines three independent channels (**IR flame**, **MQ-135 gas/smoke**, and **DHT11 temperature**) into a 4-state local alarm (`Stage 0 Safe` through `Stage 3 Confirmed Siren`) with an **SSD1306 128x64 OLED**, 3 status LEDs, and a piezo buzzer so local warning works without Wi-Fi.

## Alarm Escalation & Pinout

| Peripheral | ESP32 Pin | Constant (`EWS_Kebakaran_Hutan.ino`) | Trigger Rule |
| :--- | :--- | :--- | :--- |
| **IR Flame Sensor (AO)** | `GPIO 34` (ADC1 input-only) | `FIRE_THRESHOLD = 2000` | Flame if ADC `< 2000` |
| **MQ-135 Gas Sensor (AO)** | `GPIO 32` (ADC1) | `GAS_THRESHOLD = 1800` | Gas/smoke if ADC `> 1800` |
| **DHT11 Temperature** | `GPIO 13` | `TEMP_THRESHOLD = 30.0` | Heat if Temp `>= 30.0 °C` |
| **SSD1306 OLED (`128x64`)** | I2C (`GPIO 21` SDA, `GPIO 22` SCL, `0x3C`) | `SCREEN_WIDTH 128`, `SCREEN_HEIGHT 64` | Live 4-line status (`500 ms` loop) |
| **LEDs & Buzzer** | `GPIO 2` (Green), `GPIO 4` (Yellow), `GPIO 15` (Red), `GPIO 23` (Buzzer) | `LED1_PIN`..`LED3_PIN`, `BUZZER_PIN` | Stage 0 Safe -> Stage 1 (1 ch, 200 ms beep) -> Stage 2 (2 ch, 500 ms beep) -> Stage 3 (3 ch, continuous siren) |

| Circuit Schematic | Assembled Bench Prototype |
| :---: | :---: |
| ![Circuit schematic](assets/schematic.jpeg) | ![Final hardware build](assets/hardware_final.jpeg) |

Annotated wiring diagram: [`docs/pinout_07_forest_fire_ews.svg`](docs/pinout_07_forest_fire_ews.svg).

## Testing & Firmware Build

```bash
python -m unittest discover -s tests -v
```

* Unit tests verify the 3-channel voting state machine in [`analysis/alarm_state_machine.py`](analysis/alarm_state_machine.py).
* GitHub Actions compiles [`firmware/EWS_Kebakaran_Hutan.ino`](firmware/EWS_Kebakaran_Hutan.ino) via `arduino-cli` (`esp32:esp32:esp32`, `Adafruit GFX Library`, `Adafruit SSD1306`, `DHT sensor library`, `Adafruit Unified Sensor`).
* Companion [Colab Lab 05](https://colab.research.google.com/github/oktafianbp/esp32-forest-fire-early-warning/blob/main/notebooks/05_multisensor_fire_fusion_roc_optimizer.ipynb) models 50,000 synthetic frames (`97.8%` sensitivity, `-89%` false alarms in **Simulation**; outdoor burn testing was not permitted on campus).

## Hardware Caveats (Next Revision)

1. **MQ-135 5 V -> 3.3 V ADC Protection:** A 5 V MQ-135 breakout can exceed ESP32's 3.3 V input ceiling on `GPIO 32` under heavy smoke. Add a `10 kOhm / 18 kOhm` resistive divider (`3.21 V <= 3.3 V`) and Schottky clamp before field deployment.
2. **Sensor & Telemetry Upgrade:** Replace DHT11 (`+/-2 °C` tolerance) with `SHT31` / `BME280` plus a shielded thermistor, and add LoRaWAN (`SX1278`) for remote forestry coverage.

## License

Released under the [MIT License](LICENSE).
