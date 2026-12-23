<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="ESP32 Multi-Sensor Forest Fire Early Warning System" src="assets/header-light.svg" width="880">
</picture>

# ESP32 Multi-Sensor Forest Fire Early Warning Hardware

[![Multi-Sensor Fusion Alarm CI](https://github.com/oktafianbp/esp32-forest-fire-early-warning/actions/workflows/ci.yml/badge.svg)](https://github.com/oktafianbp/esp32-forest-fire-early-warning/actions/workflows/ci.yml)
[![Interactive Portfolio](https://img.shields.io/badge/Portfolio_Case_Study-oktafianbp.github.io-0B5D4E)](https://oktafianbp.github.io/projects/forest-fire-ews/)

**Standalone 3-Channel Corroborated Fire Early Warning Node (Team: Muhammad Daffa Aqil & Oktafian Bayu Prakosa, S.T.)**
Links: [Case Study (/projects/forest-fire-ews/)](https://oktafianbp.github.io/projects/forest-fire-ews/) · [Lab 05 ROC Report](https://oktafianbp.github.io/labs/05-fire-multisensor-roc-calibration/) · [Retrospective ADR](docs/adr/0001-architecture.md) · [LinkedIn](https://linkedin.com/in/oktafianbp)

![3-Stage Multi-Sensor Fusion Escalation Matrix](docs/3stage_escalation_matrix.svg)

---

## 1. Executive Overview

Single-sensor outdoor fire detectors suffer from frequent false alarms caused by sunlit reflections (infrared flame modules) or transient exhaust smoke (MQ-135 gas sensors). This standalone **ESP32** node fuses **IR flame (`GPIO 34`, `< 2000`)**, **MQ-135 gas/smoke (`GPIO 32`, `> 1800`)**, and **DHT11 ambient temperature (`GPIO 13`, `>= 30.0 C`)** into a deterministic 3-stage escalation alarm with a local **128x64 SSD1306 OLED** display, 3-color status LEDs, and piezo buzzer requiring zero Wi-Fi backhaul for local hazard annunciation.

---

## 2. Evidence-Tier Verification Matrix

| Verification Scope | Evidence Tier | Verified Value & Boundary |
| :--- | :---: | :--- |
| **3-Stage Hardware Alarm Escalation** | **Bench** | Stage 0 Normal (`0` channels -> Green LED), Stage 1 Advisory (`1` channel -> Yellow LED + `200 ms` beep), Stage 2 Pre-Alarm (`2` channels -> Red LED + `500 ms` beep), Stage 3 Fire Confirmed (`3` channels -> full flashing LED + continuous siren) |
| **Multi-Sensor ROC Fusion (Lab 05)** | **Simulation** | **`97.8%` sensitivity** and **`-89%` false-alarm reduction** modeled across **`50,000` synthetic Monte Carlo frames** (`notebooks/05_multisensor_fire_fusion_roc_optimizer.ipynb`) |
| **State Machine & Firmware Compilation** | **Automated CI** | `unittest` validates `analysis/alarm_state_machine.py`; `arduino-cli` compiles `firmware/EWS_Kebakaran_Hutan.ino` for `esp32:esp32:esp32` |

---

## 3. Arc42 / C4 Architecture, Pinout & Prototype Build

```mermaid
flowchart LR
  SENS["IR Flame (GPIO 34)<br/>DHT11 (GPIO 13)<br/>MQ-135 (GPIO 32)"] --> FUSE["ESP32 3-Stage Voting Engine<br/>(0 / 1 / 2 / 3 Channels)"]
  FUSE --> OLED["SSD1306 128x64 OLED (I2C 0x3C)"]
  FUSE -->|"Stage 1..3"| ALM["LED1/2/3 (GPIO 2/4/15) + Buzzer (GPIO 23)"]
```

| Circuit Schematic | Assembled Bench Hardware |
| :---: | :---: |
| ![Circuit schematic](assets/schematic.jpeg) | ![Final hardware build](assets/hardware_final.jpeg) |

### Pinout & Threshold Summary

Annotated pinout reference (`pinout_07_forest_fire_ews.svg`, also archived at `docs/pinout_07_forest_fire_ews.svg`) is published on the [Forest Fire EWS Case Study page](https://oktafianbp.github.io/projects/forest-fire-ews/?view=pinout).

| Peripheral | ESP32 Pin | Firmware Constant (`EWS_Kebakaran_Hutan.ino`) | Trigger Condition |
| :--- | :--- | :--- | :--- |
| **IR Flame Sensor (AO)** | `GPIO 34` (ADC1 input-only) | `FIRE_THRESHOLD = 2000` | Flame detected when ADC `< 2000` |
| **MQ-135 Gas Sensor (AO)** | `GPIO 32` (ADC1) | `GAS_THRESHOLD = 1800` | Elevated smoke/gas when ADC `> 1800` |
| **DHT11 Temp & Humidity** | `GPIO 13` | `TEMP_THRESHOLD = 30.0` | Elevated heat when Temp `>= 30.0 C` |
| **SSD1306 OLED (`128x64`)** | I2C (`GPIO 21` SDA / `GPIO 22` SCL, `0x3C`) | `SCREEN_WIDTH 128`, `SCREEN_HEIGHT 64` | Live 4-line sensor telemetry refresh (`500 ms`) |
| **3-Stage LEDs & Buzzer** | `GPIO 2` (Green), `GPIO 4` (Yellow), `GPIO 15` (Red), `GPIO 23` (Buzzer) | `LED1_PIN`, `LED2_PIN`, `LED3_PIN`, `BUZZER_PIN` | Deterministic local visual & acoustic annunciation |

---

## 4. Retrospective Architecture Decision Record (MADR v4.0)

* [ADR-0001 (Retrospective)](docs/adr/0001-architecture.md): 3-channel corroborated voting matrix, synthetic 50,000-frame ROC simulation boundary, and Rev B `5 V -> 3.3 V` MQ-135 ADC protection.

---

## 5. Known Limitations & Rev B Engineering Roadmap

1. **Rev B 5 V -> 3.3 V Voltage Divider on MQ-135 (`GPIO 32`):** MQ-135 breakout boards powered at `5 V` can drive their analog output above ESP32's `3.3 V` maximum GPIO rating during heavy smoke exposure. **Rev B** inserts a `10k / 20k` (or `1k / 2k`) voltage divider and Schottky clamp before `GPIO 32`.
2. **DHT11 vs Industrial Sensor Upgrade:** DHT11 has `+/-2 C` tolerance and limited high-heat survivability; **Rev B** upgrades to `SHT31` / `BME280` + shielded `NTC` thermistor and adds LoRaWAN (`SX1278`) uplink for remote forestry telemetry.
3. **Simulation vs Field Wildfire Validation:** The `97.8%` sensitivity and `-89%` false-alarm reduction figures are **Simulation** results from 50,000 synthetic frames; physical field calibration across seasonal humidity and canopy smoke remains a Rev B validation step.

---

## 6. Documentation Map (Diataxis) & Local Verification

### Tutorial (Quickstart)

1. Run the 3-stage state-machine tests locally:
   ```bash
   python -m unittest discover -s tests -v
   ```
2. Open [Colab Lab 05](https://colab.research.google.com/github/oktafianbp/esp32-forest-fire-early-warning/blob/main/notebooks/05_multisensor_fire_fusion_roc_optimizer.ipynb) to inspect the 50,000-frame synthetic ROC **Simulation**.

### How-To Guides

* Copy `firmware/secrets.h.example` locally if extending the firmware with Wi-Fi/Blynk telemetry.
* CI compiles `firmware/EWS_Kebakaran_Hutan.ino` using `arduino-cli` (`esp32:esp32:esp32`, `Adafruit GFX Library`, `Adafruit SSD1306`, `DHT sensor library`, `Adafruit Unified Sensor`).

### Reference

* [`firmware/EWS_Kebakaran_Hutan.ino`](firmware/EWS_Kebakaran_Hutan.ino) · [`firmware/fire_fusion_thresholds.h`](firmware/fire_fusion_thresholds.h) · [`analysis/alarm_state_machine.py`](analysis/alarm_state_machine.py) · [`docs/colab_05_fire_fusion_roc.svg`](docs/colab_05_fire_fusion_roc.svg)
* [SECURITY.md](SECURITY.md) · [CHANGELOG.md](CHANGELOG.md) · [GitLab Mirror](https://gitlab.com/oktafianbp)

### Explanation

Requiring corroborated excursions across optical flame, gas concentration, and ambient temperature prevents single-channel outdoor false alarms while preserving immediate local Stage 1 advisory feedback.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Muhammad Daffa Aqil & Oktafian Bayu Prakosa, S.T.
