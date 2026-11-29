# ESP32 HeartBeat

An ESP32 **heart-rate monitor** — reads a MAX3010x optical sensor and computes BPM using the `heartRate` algorithm, reporting the pulse over serial. The core sensing routine behind the fuller [heart-rate analyser](https://github.com/MwarandusLab/HeartBeat-Analyser-with-ESP32).

---

## What it does

- Reads the **MAX3010x** over I²C and detects beats (`heartRate`), computing beats-per-minute.

## Tech stack

| | |
|---|---|
| MCU | ESP32 |
| Sensor | MAX3010x (I²C) |
| Libraries | `MAX30105`, `heartRate`, `Wire` |

## Project structure

```
ESP32_HeartBeat.ino   Sensor read + BPM over serial
```

## Getting started

1. Install the MAX3010x library, wire the sensor over I²C.
2. Upload, open the serial monitor, and rest a fingertip on the sensor.

## Notes

- A hobby/learning project, not a medical device.

---

© MwarandusLab. All rights reserved.
