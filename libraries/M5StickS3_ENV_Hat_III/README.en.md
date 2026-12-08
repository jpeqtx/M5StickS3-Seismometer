<!-- File name: README.en.md -->
# M5StickS3 ENV Hat III

[日本語](README.md) | English

An Arduino library for the M5StickS3 + ENV III HAT (SHT30 + QMP6988).
It **automatically compensates** for heat from the CPU, so you can obtain accurate air temperature, humidity, and atmospheric pressure.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## ✨ Features

- **Automatic thermal compensation**: Uses the CPU temperature sensor to dynamically compensate for the effect of exhaust heat on the ENV III
- **Thermal equilibrium detection**: Runs with a fixed offset until the temperature rise after startup settles, then switches to dynamic compensation once stable
- **NVS persistence**: Stores the offsets, the automatic compensation setting, and the reference air temperature on the device
- **Automatic calibration from the actual air temperature**: Just enter the actual air temperature measured with an accurate thermometer, and the offset is derived automatically
- **Simple API**: Everything is covered by just three calls — `begin()` / `update()` / `getTemperatureSHT()`

---

## 📦 Installation

### Method 1: Manual installation

1. Clone this repository, or download it as a ZIP file.
2. Place the `M5StickS3_ENV_Hat_III` folder in:
   - **Windows**: `Documents/Arduino/libraries/`
   - **macOS**: `~/Documents/Arduino/libraries/`
   - **Linux**: `~/Arduino/libraries/`
3. Restart the Arduino IDE.

### Method 2: Add as a ZIP library

1. Download this repository as a ZIP file.
2. In the Arduino IDE, choose Sketch → Include Library → Add .ZIP Library...

---

## 🔧 Dependencies

Install the following libraries from the Arduino IDE's Library Manager:

- **M5Unified** (0.2.12 or later)
- **M5Unit-ENV** (official M5Stack library)

---

## 🚀 Basic usage

```cpp
#include <M5Unified.h>
#include <M5StickS3_ENV_Hat_III.h>

M5StickS3_ENV_Hat_III env;

void setup() {
    M5.begin();
    if (!env.begin()) {
        Serial.println("Sensor init failed");
        while (1);
    }
}

void loop() {
    env.update();

    Serial.printf("Temp: %.1f C\n",  env.getTemperatureSHT());
    Serial.printf("Hum:  %.1f %%\n", env.getHumidity());
    Serial.printf("Press:%.1f hPa\n",env.getPressure());

    delay(1000);
}
```

---

## 📚 API Reference

### Initialization and updating

| Method | Description |
|---|---|
| `bool begin()` | Initializes the sensors and loads the settings from NVS |
| `bool update()` | Updates the sensor values and calculates the automatic compensation |

### Getting values (compensated)

| Method | Return value |
|---|---|
| `getTemperatureSHT()` | Air temperature [°C] (automatic compensation applied) |
| `getHumidity()` | Humidity [%RH] (offset applied) |
| `getPressure()` | Atmospheric pressure [hPa] (offset applied) |

### Getting values (raw)

| Method | Return value |
|---|---|
| `getRawTemperatureSHT()` | Air temperature [°C] (no compensation) |
| `getRawHumidity()` | Humidity [%RH] (no compensation) |
| `getRawPressure()` | Atmospheric pressure [hPa] (no compensation) |

### Offset settings

| Method | Description |
|---|---|
| `setBaseOffsets(t, h, p)` | Sets the air temperature, humidity, and pressure offsets together (saved to NVS) |
| `setBaseTempOffset(t)` | Sets only the air temperature offset |
| `setHumOffset(h)` | Sets only the humidity offset |
| `setPressOffset(p)` | Sets only the pressure offset |
| `getBaseTempOffset()` | Gets the air temperature offset |
| `getEffectiveTempOffset()` | Gets the effective offset currently being applied |

### Automatic compensation

| Method | Description |
|---|---|
| `enableAutoComp(bool)` | Turns automatic compensation on/off |
| `isAutoCompEnabled()` | Whether automatic compensation is enabled |
| `isThermalEquilibrium()` | Whether thermal equilibrium has been reached |
| `setActualTemp(t)` | Enters the actual air temperature and derives the offset automatically |
| `getActualTempRef()` | The reference air temperature (the actual air temperature at calibration time) |
| `getCpuEnvDiff()` | The EMA value of the CPU–ENV temperature difference |

### NVS operations

| Method | Description |
|---|---|
| `loadSettings()` | Loads the settings from NVS |
| `saveSettings()` | Saves the settings to NVS |
| `resetSettings()` | Clears NVS and restores the defaults |

---

## 🌡️ How automatic compensation works

Because the ENV III sits directly on top of the M5StickS3 as a HAT, it receives exhaust heat from the CPU, display, and battery directly. This library uses the ESP32-S3's internal temperature sensor (`temperatureRead()`) as an indicator of heat generation, and compensates as follows.

### 1. Thermal equilibrium detection

```
Update the EMA of the CPU–ENV temperature difference every second
  ↓
The change in the difference stays at or below the threshold for 1 minute
  ↓
Judged to be in thermal equilibrium (thermalEquilibrium = true)
```

### 2. Staged compensation

| Phase | Behaviour |
|---|---|
| From startup until thermal equilibrium | Applies only the fixed offset (to prevent over-compensation) |
| After thermal equilibrium | Dynamically adjusts the offset according to changes in the CPU–ENV difference |

### 3. Calibration using the actual air temperature

When you enter the actual air temperature, measured with an accurate thermometer, via `setActualTemp()`:

- `baseTempOffset = actual air temperature − raw value` is calculated automatically
- The CPU–ENV difference at that moment is recorded as the reference value
- From then on, the offset is dynamically compensated by however much the difference has moved from the reference

---

## 📝 Example: Enabling automatic compensation

```cpp
#include <M5Unified.h>
#include <M5StickS3_ENV_Hat_III.h>

M5StickS3_ENV_Hat_III env;

void setup() {
    M5.begin();
    env.begin();

    // Enable automatic compensation (enabled by default)
    env.enableAutoComp(true);

    // Enter the actual air temperature (a value measured with an accurate thermometer)
    // → baseTempOffset and refCpuEnvDiff are calculated automatically and saved to NVS
    env.setActualTemp(25.0f);
}

void loop() {
    env.update();
    Serial.printf("Temp: %.2f C (Equilibrium: %s)\n",
                  env.getTemperatureSHT(),
                  env.isThermalEquilibrium() ? "YES" : "NO");
    delay(1000);
}
```

---

## ⚠️ Notes

- **Unstable right after startup**: It takes 10–15 minutes to reach thermal equilibrium. During this time, displaying something like "Warming up..." on the screen is recommended.
- **Dependence on ambient temperature**: The optimal offset differs between mid-summer and mid-winter. Recalibration each season is recommended.
- **CPU frequency**: Reducing heat generation with `setCpuFrequencyMhz(80)` improves accuracy.
- **Screen brightness**: Suppress heat generation with a low brightness setting such as `M5.Lcd.setBrightness(20)`.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**YNGMT**

- GitHub: [@jpeqtx](https://github.com/jpeqtx)
- Repository: [M5StickS3_ENV_Hat_III](https://github.com/jpeqtx/M5StickS3_ENV_Hat_III)

---

## 🤝 Contributing

Please report bugs and suggest features via [Issues](https://github.com/jpeqtx/M5StickS3_ENV_Hat_III/issues).
Pull requests are also welcome.
