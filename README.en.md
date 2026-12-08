# M5StickS3 Seismometer

[日本語](README.md) | English

A high-precision seismometer using the M5StickS3 + ENV III Hat.
It implements real-time seismic intensity calculation compliant with the Japan Meteorological Agency (JMA) method for calculating measured seismic intensity.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Arduino](https://img.shields.io/badge/Arduino-2.x-blue.svg)](https://www.arduino.cc/)
[![M5Stack](https://img.shields.io/badge/M5Stack-StickS3-red.svg)](https://m5stack.com/)

---

## Features

- Implements the Kunugi (2012) filter
  - An approximation filter used in the JMA's measured seismic intensity calculation
  - Reference: Kunugi, T. et al. (2013)
- The 0.3-second rule (noise removal compliant with the JMA method)
- Discrimination between everyday noise and seismic waves by FFT frequency analysis
- 4-vote majority decision (STA/LTA + FFT + PGA + measured seismic intensity)
- Automatic thermal compensation for the ENV III Hat (dynamic compensation based on CPU temperature)
- Wi-Fi (AP+STA) + Web UI (configurable from a smartphone)
- BEEP + WAV audio alerts (by seismic intensity)
- Deterministic sampling using FreeRTOS on both cores

---

## Hardware Requirements

| Component | Model |
|---|---|
| MCU | M5StickS3 (ESP32-S3) |
| Environmental sensor | ENV III Hat (SHT30 + QMP6988) |
| Speaker | Built into the M5StickS3, or externally connected |

---

## Software Requirements

### Arduino IDE

- Arduino IDE 2.3.6 or later

### Board Package

- M5Stack board package (version 3.3.9 or later)

### Libraries

| Library | Version | Purpose |
|---|---|---|
| M5Unified | 0.2.21 or later | M5StickS3 control |
| M5GFX | 0.2.28 or later | Display drawing |
| M5Unit-ENV | 1.7.1 or later | ENV III control |
| arduinoFFT (Enrique Condes) | 2.x | FFT analysis |

### Bundled Library

This repository bundles a custom library for the ENV III Hat, M5StickS3_ENV_Hat_III, in the `libraries/` folder.

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/jpeqtx/M5StickS3-Seismometer.git
```

### 2. Install the bundled library

1. Copy the `libraries/M5StickS3_ENV_Hat_III/` folder.
2. Paste it into the Arduino libraries folder for your system:
   - Windows: `Documents/Arduino/libraries/`
   - macOS: `~/Documents/Arduino/libraries/`
   - Linux: `~/Arduino/libraries/`
3. Restart the Arduino IDE.

### 3. Upload the sketch

1. Open `M5StickS3_20260913_Seismometer.ino` in the Arduino IDE.
2. Select M5StickS3 as the board.
3. Compile and upload.

### 4. Upload the WAV files (LittleFS)

1. Install the arduino-littlefs-upload plugin.
   - Release page: https://github.com/earlephilhower/arduino-littlefs-upload/releases
2. Press Ctrl + Shift + P and run "Upload LittleFS to Pico/ESP8266/ESP32".
   (The contents of the `data/` folder in the sketch folder are written to LittleFS.)

---

## Usage

### First start

1. Turn on the M5StickS3.
2. The screen shows `AP: M5Seismo  URL: 192.168.4.1`.
3. Connect to `M5Seismo` in your smartphone's Wi-Fi settings (password: `seismo1234`).
4. Open http://192.168.4.1 in a browser.
5. Set your home Wi-Fi under "Home WiFi Setting".
6. Set the current time under "Manual Time Setting" (when NTP is not connected).
7. Under "Environmental Calibration", enter the actual air temperature, then choose Save & Reboot.

### Everyday use

- At rest: seismic intensity 0 is displayed.
- When an earthquake is detected: the screen lights up + BEEP + WAV playback.
- Pause: short-press the blue button (BtnA) to pause the alert sound temporarily (it resumes automatically after 5 minutes).

### Screen display

```text
+---------------------+
|  2026/09/13 (Sat)   |
|       14:30         |
|=====================|
| 25.3C  74%  1013    |
| TEMP   HUM  hPa     |
|                     |
|  +-------------+    |
|  |  INTENSITY  |    |
|  |      0      |    |
|  |  Meas 0.00  |    |
|  +-------------+    |
|  +- MONITOR 0/4 -+  |
|  +---------------+  |
|    PGA 0.5 gal      |
|      WiFi OK        |
+---------------------+
```
---

## Technical Specifications

### Measured seismic intensity calculation

- Filter: Kunugi (2012) filter (six second-order stages)
- 0.3-second rule: 100-sample ring buffer and sorting
- Sampling: 100 Hz (pinned to FreeRTOS Core 0)

### Detectors (4-vote majority)

| # | Detector | Criterion |
|---|---|---|
| 1 | STA/LTA | Short-term average / long-term average > 3.0 |
| 2 | FFT band | Energy from 0.5 to 10 Hz > threshold |
| 3 | PGA | Peak ground acceleration > 5.0 gal |
| 4 | Measured seismic intensity | > 1.0 |

An earthquake is confirmed with 2 or more votes.

### Audio alerts

| Seismic intensity | BEEP | WAV |
|---|---|---|
| 2 | Two short beeps | i2.wav |
| 3 | Three short beeps | i3.wav |
| 4 | Four short beeps | i4.wav |
| 5 or higher | Continuous for 2 seconds | i5.wav, twice |

---

## References

- Kunugi, T., Aoi, S., Nakamura, H., Suzuki, W., Morikawa, N., & Fujiwara, H. (2013). Improvement of an approximation filter used for real-time calculation of seismic intensity. *Zisin (Journal of the Seismological Society of Japan, 2nd series)*, 65, 223–230. https://doi.org/10.4294/zisin.65.223 (in Japanese)
- Kunugi, T., Aoi, S., Nakamura, H., Fujiwara, H., & Morikawa, N. (2008). A real-time calculation method for seismic intensity. *Zisin (Journal of the Seismological Society of Japan, 2nd series)*, 60, 243–252. (in Japanese)
- Japan Meteorological Agency, "How measured seismic intensity is calculated" (in Japanese): https://www.jma.go.jp/jma/kishou/know/jishin/kyoshin/kaisetsu/calc_sindo.html

---

## Disclaimer

- Do not use this device for any purpose on which human life depends.
- This is not an official JMA seismometer.
- It is intended for hobby and research use.
- The author accepts no responsibility whatsoever for any damage arising from the use of this software.

---

## License

MIT License — see the `LICENSE` file for details.

---

## Author

YNGMT

- GitHub: https://github.com/jpeqtx

---

## Contributing

Please report bugs and suggest features via [Issues](https://github.com/jpeqtx/M5StickS3-Seismometer/issues).
Pull requests are also welcome.
