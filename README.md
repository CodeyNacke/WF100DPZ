# WF100DPZ Arduino Library

Public Arduino library for the WF100DPZ pressure sensor.

## Features
- 3-wire SPI support (bit-bang and ESP-IDF backend on ESP32)
- Blocking reads (`readTemp`, `readPressure`, `readCombined`)
- Non-blocking one-shot reads (`start`, `ready`, `getResult`)
- Continuous reads (`startContinuous`, `continuousReady`, `getContinuousResult`)
- Sample-interval configuration (`setSampleInterval`)

## Quick Start
See `examples/QuickStart/QuickStart.ino`.

## Documentation
See `docs/API.md`.
