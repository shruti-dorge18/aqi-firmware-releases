# AQI firmware releases

Finished firmware files for the AQI sensor boxes (ESP32). The boxes download their
updates from here over the internet (OTA).

**[Latest release](../../releases/latest)** · [All releases](../../releases)

## Files

Each release has one file:

| Item | Format | Example |
|---|---|---|
| Tag | `vMAJOR.MINOR.PATCH` | `v1.3.0` |
| File | `aqi_firmware_MAJOR.MINOR.PATCH.bin` | `aqi_firmware_1.3.0.bin` |

Download link of a file:

    https://github.com/shruti-dorge18/aqi-firmware-releases/releases/download/v1.3.0/aqi_firmware_1.3.0.bin

## Version numbers

| Part | Raised when |
|---|---|
| MAJOR | Boxes or laptop scripts must be changed by hand for this version |
| MINOR | A new function was added |
| PATCH | Only problems were fixed |

## How a box installs an update

1. It receives the link, version and SHA-256 checksum over MQTT.
2. It downloads the file and compares the checksum.
3. It restarts with the new version and checks the connection and the dust sensor.
4. If the check fails, it goes back to the previous version by itself.

Settings, calibration and stored readings stay on the box.

## Rules

- A published file is never replaced. Every change gets a new version.
- This repository holds no source code, passwords, Wi-Fi names or device settings.
- The files are only for AQI boxes with ESP32, PMS5003, SHT20 and SD card.
