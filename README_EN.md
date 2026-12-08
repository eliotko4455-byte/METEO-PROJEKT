# METEO – Wi-Fi Weather Station

[🇸🇰 Slovensky (SK)](README.md) | **🇬🇧 English (EN)**

A custom weather station built on a **Raspberry Pi**, featuring a 7-inch touchscreen and a separate outdoor sensor module. The current **METEO246** version uses an **800 × 480 px** interface, readable static weather icons and revised information panels on the clock screen.

## Hardware

- **Raspberry Pi** – main unit for processing sensor readings, weather forecasts and touchscreen interaction.
- **Official 7" Raspberry Pi touchscreen** – displays clocks, weather measurements and settings.
- **Indoor BME280 sensor** – measures temperature, relative humidity and atmospheric pressure; connected over **I²C** (address `0x77`) with regular sampling.
- **Outdoor ESP32-C6 + BME280 module** – independently measures temperature, humidity and pressure and sends the readings over **2.4 GHz Wi-Fi**.
- **TP-Link 5 GHz Wi-Fi adapter** – connects the main unit to the home network and provides signal-strength indication.

## Features and Screen Navigation

### 1. Main Weather Screen

- Current indoor and outdoor **temperature, humidity and atmospheric pressure**.
- Date, time and current weather conditions. **Weather icons are static on every screen** and change to reflect updated observations or forecasts.
- A forecast for the next **5 hours**, tomorrow's forecast and a separate **7-day forecast**.
- A daily temperature trend chart and a dedicated graph screen with a time axis.
- Feels-like temperature, wind, precipitation and UV index when available from the weather data source.
- Moon phase, solar information, sunrise and sunset times.
- Access to the **Settings, Charts, Map, Radar and 7 Days** screens.
- Forecast data from **SHMÚ ALADIN**, with **Open-Meteo** as a fallback when SHMÚ data is unavailable.
- **Foreca** supplies icons for current conditions, the next 5 hours and the 7-day forecast; the original weather sources remain available if Foreca cannot be reached.
- The status line indicates weather-data freshness and when Foreca icons are used.

### 2. Analog Clock Screen

- Large analog clock face with updating hands.
- Current date, indoor and outdoor temperature and humidity, atmospheric pressure and its 3-hour trend according to the available forecast.
- Current weather with a static icon and daily minimum/maximum temperatures, without displaying the multi-day forecast or radar map on the clock face.
- Signal indicators for the home **5 GHz Wi-Fi** network and the outdoor sensor module.
- Indicators for **display brightness**, **Raspberry Pi CPU temperature** and the current **CPU frequency in MHz**.
- A **Foreca** panel showing feels-like temperature, wind gusts and a precipitation onset/intensity forecast for up to 60 minutes, where the service provides minute-resolution data for the location. Unavailable or stale values are shown as `--`.
- Revised CPU, brightness, Foreca and Wi-Fi panels. The clock appears first during startup; other data loads afterward.
- Touching the clock screen opens the main weather screen; touching an unused area of the main screen returns to the clock.

### 3. SETUP – Weather Station Settings

- **BACK LIGHT:** manual configuration of daytime/nighttime brightness and schedule, with an immediate brightness preview.
- **SUN AUTO:** automatic brightness control based on sunrise and sunset with a smooth **30-minute transition**.
- **SLNKO (Sun):** separate adjustment of automatic switching times relative to sunrise and sunset, within ±120 minutes in 10-minute steps; without changing forecast data.
- **KOREKCIA (Correction):** calibration of the temperature and humidity values displayed from the indoor BME280 sensor.
- **WiFi:** selection and configuration of the home wireless network using an on-screen keyboard.
- **ESP32:** configuration of the outdoor module's connection to the 2.4 GHz network.
- **FARBY (Colors):** independent, persistently saved display colors for indoor and outdoor temperature.
- Settings can be saved or canceled.

## Radar and Additional Features

- **SHMÚ ZMAX Radar:** full-screen radar with actual **5-minute radar observations**, animation, timeline and approximately **50 minutes of history**.
- **Background radar history:** the available 50-minute SHMÚ history is refreshed approximately every 4 minutes, including while the clock or another screen is displayed. Cached frames are reused, and the radar screen is not rendered while hidden.
- The **“Precipitation Nearby”** status is based on actual radar observations; unavailable or stale readings are indicated.
- **Map:** **OpenStreetMap** mapping data.
- Wireless reception of outdoor readings with checks for data freshness.
- Remote viewing and control from a mobile phone.
- **Efficiency improvements:** redundant main-screen redraws are suppressed while SETUP is open, and the screen refreshes after SETUP closes. Internet connectivity checks prioritize successfully received weather data over additional test requests. Static weather icons do not require periodic animation redraws.

## Installation

The prepared password-protected **METEO246** package contains the current program, Raspberry Pi installer and helper scripts, the original ESP32-C6 firmware and **POSTUP_INSTALACIE.txt** installation instructions in Slovak. The installer and launch configuration use version 246; location, outdoor module IP address and Wi-Fi adapter MAC are read from the user's local configuration.

**Ver246 is currently a draft release.** Publicly published packages are available under [Releases](https://github.com/eliotko4455-byte/METEO-PROJEKT/releases). Use the new-installation procedure for a new station and the upgrade procedure for an existing installation, preserving settings and the previous version.

Foreca features require your own API key in `~/.foreca_api_key` with `0600` permissions; no key is included. Alternative data sources remain available if the service cannot be used. The package is not an offline SD card image: OS preparation, dependencies and weather services require internet access.

Seven checks of scripts, configuration, backups and restoration passed during packaging. The encrypted archive was fully extracted and its files verified against checksums. A full installation and operation on the target Raspberry Pi, display and sensors still require hardware validation.

## Photos of the Actual Screens

These screenshots were captured directly from the running weather station; the saved images may not show every change in the latest version. The **PUBLIC FOTO** macro can update them under the same filenames without changing this documentation.

<!-- METEO PUBLIC FOTO START -->

### Main screen
![Main weather screen](METEO_HLAVNA.png)

### Settings
![Settings screen](METEO_NASTAVENIA.png)

### Clock
![Analog clock screen](METEO_HODINY.png)

<!-- METEO PUBLIC FOTO END -->

## Source Code and Contact

The project's source code is not publicly available.

For source-code inquiries or technical information, contact me by email: **eligo2233@gmail.com**.

This project showcases a custom-built weather station.
