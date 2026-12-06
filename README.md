<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="ESP32 Multi-Sensor Forest Fire Early Warning System" src="assets/header-light.svg" width="880">
</picture>

# ESP32 Multi-Sensor Forest Fire Early Warning Hardware

[![Multi-Sensor Fusion Alarm CI](https://github.com/oktafianbp/esp32-forest-fire-early-warning/actions/workflows/ci.yml/badge.svg)](https://github.com/oktafianbp/esp32-forest-fire-early-warning/actions/workflows/ci.yml)
[![Interactive Portfolio](https://img.shields.io/badge/Portfolio_Case_Study-oktafianbp.github.io-047857)](https://oktafianbp.github.io/#work-forest-fire)

Standalone embedded fire early warning node built on the **ESP32** microcontroller. The hardware fuses **infrared flame detection (`GPIO 34`, `< 2000`)**, **MQ-135 combustible gas/smoke sensing (`GPIO 32`, `> 1800`)**, and **DHT11 ambient temperature (`GPIO 13`, `>= 30.0 °C`)** into a 3-stage escalation alarm with local **SSD1306 OLED** telemetry (`128x64`).

![3-Stage Multi-Sensor Fusion Escalation Matrix](docs/3stage_escalation_matrix.svg)

## Hardware Architecture & Prototype Build

![Circuit schematic](assets/schematic.jpeg)

![Final hardware build](assets/hardware_final.jpeg)

## 3-Stage Alarm & Interlock Logic

| Threat Level | Abnormal Channels | Firmware Thresholds (`EWS_Kebakaran_Hutan.ino`) | Hardware Output |
| :--- | :---: | :--- | :--- |
| **Stage 0: Normal** | `0` | `IR >= 2000`, `MQ-135 <= 1800`, `Temp < 30.0 °C` | Green LED (`GPIO 2`), OLED telemetry refresh |
| **Stage 1: Advisory** | `1` | Single anomalous sensor channel | Yellow LED (`GPIO 4`) + short buzzer pulse (`GPIO 23`) |
| **Stage 2: Pre-Alarm** | `2` | Two corroborated channels | Red LED (`GPIO 15`) + longer warning beep |
| **Stage 3: Fire Confirmed** | `3` | IR `< 2000` + Gas `> 1800` + Temp `>= 30.0 °C` | Continuous full alarm + latched OLED hazard screen |

## Repository Layout & Automated CI Verification

```text
esp32-forest-fire-early-warning/
├── .github/workflows/ci.yml
├── analysis/alarm_state_machine.py        # Sensor-fusion verification model
├── assets/
│   ├── hardware_final.jpeg
│   └── schematic.jpeg
├── docs/
│   ├── 3stage_escalation_matrix.svg
│   └── ESP32_Fire_EWS_Technical_Report.pdf
├── firmware/EWS_Kebakaran_Hutan.ino
├── tests/test_alarm_state_machine.py      # CI test suite
└── README.md
```

```bash
python -m unittest discover -s tests -v
```

## Author & Portfolio

* **Oktafian Bayu Prakosa, S.T.** ([Live Portfolio](https://oktafianbp.github.io/#work-forest-fire) · [LinkedIn](https://www.linkedin.com/in/oktafianbp/))

---

## Architecture Overview

```mermaid
flowchart LR
  SENS["IR Flame + DHT11 + MQ-135"] --> FUSE["3-Stage Voting Engine<br/>(0/1/2/3 Channels)"]
  FUSE --> OLED["SSD1306 OLED Display"]
  FUSE -->|"Stage 1..3"| ALM["3-Color LED + Piezo Interlock"]
```

## Governance, Decisions & Dual-Forge Mirror

* **Architecture Decision Record:** [ADR 0001](docs/adr/0001-architecture.md)
* **Security & Changelog:** [SECURITY.md](SECURITY.md) | [CHANGELOG.md](CHANGELOG.md)
* **GitLab Dual-Forge Profile:** [gitlab.com/oktafianbp](https://gitlab.com/oktafianbp) (automated push sync via `.github/workflows/mirror-gitlab.yml`)

<!-- DIATAXIS_V7_START -->
---

## 1. Tutorial (Quickstart)

1. Run `python -m unittest discover -s tests -v` to verify 3-stage IR flame, MQ-135 smoke, and DHT11 escalation logic.
2. Open [Colab 05 ROC Optimizer](https://colab.research.google.com/github/oktafianbp/esp32-forest-fire-early-warning/blob/main/notebooks/05_multisensor_fire_fusion_roc_optimizer.ipynb) to reproduce precision-recall curves.
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oktafianbp/esp32-forest-fire-early-warning/blob/main/notebooks/05_multisensor_fire_fusion_roc_optimizer.ipynb)

## 2. How-To Guides

- Copy `firmware/secrets.h.example` before flashing Wi-Fi telemetry nodes.
- Include calibrated `firmware/fire_fusion_thresholds.h` thresholds (`>= 30.0 C`, `MQ-135 > 1800`, `IR < 2000`).

## 3. Reference

- `firmware/fire_fusion_thresholds.h` (Colab-calibrated C99 macro header)
- `tests/test_alarm_state_machine.py`
## 4. Explanation

Single-sensor optical flame or gas modules produce frequent false alarms in outdoor air; combining 2-of-3 multi-sensor votes cuts spurious buzzer triggers while preserving fast heat escalation.
<!-- DIATAXIS_V7_END -->
