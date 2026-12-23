# ADR-0001: 3-Channel Corroborated Alarm Escalation to Suppress Outdoor False Trips (Retrospective ADR)

- **Status:** Accepted with Rev B Electrical Hardening Note (Retrospective ADR, updated 2026-12-22)
- **Authors:** Muhammad Daffa Aqil & Oktafian Bayu Prakosa, S.T.

## Context & Decision

Require corroborated threshold excursions across IR flame (`GPIO 34`, `< 2000`), ambient temperature (`DHT11`, `GPIO 13`, `>= 30.0 C`), and combustible gas/smoke (`MQ-135`, `GPIO 32`, `> 1800`) before escalating from Stage 1 Advisory (1 channel) to Stage 2 Pre-Alarm (2 channels) and Stage 3 Fire Confirmed (3 channels).

## Simulation Evidence & Rev B Hardware Mitigation

- **ROC Sensitivity & False-Alarm Reduction (Simulation):** The `97.8%` sensitivity and `-89%` false-alarm reduction metrics in Lab 05 come from a **50,000-frame synthetic Monte Carlo simulation**, separate from physical bench hardware tests.
- **Rev B 5 V -> 3.3 V ADC Protection:** MQ-135 analog modules powered from `5 V` can exceed the `3.3 V` maximum input rating of ESP32 `GPIO 32` under dense gas exposure. **Rev B** adds a resistive voltage divider (`10k / 20k` or `1k / 2k`) or clamps `GPIO 32` to `3.3 V`.

## Consequences

Prevents isolated sunlight spikes or brief smoke wisps from triggering full emergency sirens while documenting Rev B ADC input protection clearly.
