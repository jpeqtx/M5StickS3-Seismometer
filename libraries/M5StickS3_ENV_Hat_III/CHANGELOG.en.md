<!-- File name: CHANGELOG.en.md -->
# Changelog

[日本語](CHANGELOG.md) | English

Notable changes to this project are recorded here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.2.0] - 2026-09-13

### Added
- Implemented the automatic thermal compensation function inside the library
  - Dynamic offset calculation using the CPU temperature sensor (`temperatureRead()`)
  - Thermal equilibrium detection (judging the stability of the CPU–ENV temperature difference)
  - Automatic derivation of the offset from the actual air temperature using `setActualTemp()`
- Settings storage using NVS persistence (Preferences)
  - Offset values (air temperature, humidity, pressure)
  - Automatic compensation on/off
  - Reference air temperature and reference CPU–ENV difference
- The offset currently being applied can now be obtained with `getEffectiveTempOffset()`
- NVS can be cleared with `resetSettings()`

### Changed
- Renamed the library from `StickS3_ENVIII` to `M5StickS3_ENV_Hat_III`
- Made the return value of `begin()` stricter: it now returns true only when both sensors succeed
- Changed `update()` to return a `bool`
- Initialized `_qmp_ok` / `_sht_ok` (to prevent undefined behaviour)

### Removed
- `settings.h` on the main sketch side (integrated into the library)

## [1.0.0] - 2026-08-01

### Added
- First release
- Reading of the SHT30 (temperature and humidity) + QMP6988 (pressure)
- Support for the HAT port (SDA=8, SCL=0)
- External power control (`M5.Power.setExtOutput(true)`)
