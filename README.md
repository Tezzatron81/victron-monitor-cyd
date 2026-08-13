# CampMonitor

CampMonitor is a standalone ESP32 touchscreen monitor for a small off-grid or camping power system using Victron Smart devices. It listens for Victron Bluetooth Low Energy advertisements, decodes configured devices locally, and presents battery, charging, load, clock and daily-energy information on a 4-inch touchscreen.

The current tested release is **v1.5.1** on the Freenove/LCDWiki-style 4-inch ESP32 display using an ST7796 TFT controller.

> CampMonitor is an independent community project and is not affiliated with or endorsed by Victron Energy.

## Features

- Victron BLE discovery with friendly device names and MAC addresses
- Browser-based entry, replacement and removal of Victron Instant Readout encryption keys
- SmartShunt battery data and SmartSolar charger data
- Home power-flow display, charge page and loads page
- DS3231 real-time clock with touchscreen date/time setting
- Daily energy accounting with a configurable day boundary, defaulting to **06:00**
- Rolling **30-day history** stored in the AT24C32 EEPROM commonly fitted to the RTC module
- Light, Dark, Victron and Glass display themes
- Two-minute screen-saver timeout and touch wake
- Touch brightness control
- Demo fallback after extended loss of live decoded data
- Temporary maintenance Wi-Fi access point
- Browser OTA firmware updates without storing property/home Wi-Fi credentials

## Hardware

The tested setup uses:

- 4-inch ESP32 display board with ST7796 TFT and resistive touch
- ESP32-WROOM/ESP32-32E class module
- DS3231 RTC module (HW-084 / similar module with AT24C32 EEPROM)
- Victron SmartShunt and/or compatible Victron SmartSolar devices broadcasting Instant Readout data

### RTC wiring

CampMonitor uses the board's external I2C connection:

| RTC | Display board |
| --- | --- |
| VCC | 3.3 V |
| GND | GND |
| SDA | GPIO 32 / SDA |
| SCL | GPIO 25 / SCL |
| 32K | Not connected |
| SQW | Not connected |

The DS3231 normally appears at I2C address `0x68`; the module EEPROM normally appears at `0x57`.

### TFT_eSPI configuration

The tested display reports:

- ST7796 driver
- MOSI GPIO 13
- MISO GPIO 12
- SCK GPIO 14
- TFT CS GPIO 15
- TFT DC GPIO 2
- Touch CS GPIO 33
- Backlight GPIO 27, active HIGH

A reference setup is included at [`extras/User_Setup_Freenove_4in.h`](extras/User_Setup_Freenove_4in.h). TFT_eSPI must be configured for the board before compiling.

## Arduino requirements

The project was developed with the Arduino ESP32 core and uses these external libraries:

- **TFT_eSPI** (tested with 2.5.43)
- **RTClib** by Adafruit

The ESP32 core supplies the BLE, Wi-Fi, WebServer, Preferences, Update, Wire and mbedTLS components used by the project.

Select an ESP32 board target appropriate for the module. CampMonitor includes `partitions.csv` with two OTA application slots; keep this file beside `CampMonitor.ino` when compiling so browser OTA remains available.

## First upload

1. Configure TFT_eSPI for the 4-inch display.
2. Install `RTClib` and `TFT_eSPI` in Arduino IDE.
3. Open `CampMonitor.ino`.
4. Compile and upload over USB.
5. Set the RTC from the Clock page if required.
6. Open the maintenance/setup portal and enter each Victron device's 32-character Instant Readout encryption key.

Encryption keys are entered at runtime and stored in ESP32 Preferences. **Do not put personal Victron keys or device secrets into source files before publishing or sharing a fork.**

## Device setup / maintenance portal

CampMonitor can create its own temporary Wi-Fi network named similar to:

`CampMonitor-XXXXXX`

Connect a phone or laptop to that network and browse to:

`http://192.168.4.1`

The maintenance page can be used to manage discovered Victron devices and their encryption keys, and to install OTA firmware.

The portal does not require CampMonitor to store the Wi-Fi credentials for your home or property network.

## OTA updates

In Arduino IDE use **Sketch -> Export Compiled Binary**. Upload the main application file through CampMonitor's maintenance page. It will normally be named similar to:

`CampMonitor.ino.bin`

Do **not** use the bootloader, partitions or merged binary for a normal browser OTA update.

After a successful update the ESP32 restarts into the new firmware.

## Daily energy history

CampMonitor's logical energy day rolls over at **06:00** by default so overnight loads remain part of the preceding camping/off-grid day rather than being split at midnight.

At rollover, the completed day's values are written into a 30-record circular history in the RTC module's EEPROM. Once 30 records exist, the oldest record is overwritten.

Daily information includes solar generation, battery charge/discharge totals and SOC information where available from the live data model.

## Themes

The Status/System interface provides four display themes:

- **Light** — light background and cards
- **Dark** — black/charcoal presentation
- **Victron** — dark blue/navy presentation
- **Glass** — dark minimal presentation with lighter outlines

The selected theme is saved in ESP32 Preferences and survives a power cycle. After selecting a theme, CampMonitor returns directly to the Home page.

## Screen behaviour

- Screen saver: **2 minutes** without touch
- Touch wakes the display
- Long-touch brightness control remains available
- Live BLE processing continues while the display is asleep
- Demo mode can appear after extended loss of decoded live data

## Repository layout

```text
CampMonitor.ino          Main application entry point
Config.h                 Build-time configuration and timeouts
DataModel.*              Shared live-data model
VictronBleScanner.*      BLE discovery and packet handling
VictronDecoder.*         Victron Instant Readout decoding
SetupPortal.*            Device provisioning and browser OTA
RtcManager.*             DS3231 clock support
EnergyManager.*          Current-day energy accounting
HistoryManager.*         30-day AT24C32 history
DisplayManager.*         TFT initialization/display control
TouchManager.*           Touch, wake and brightness handling
PageManager.*            Page navigation and UI rendering
Widgets.*                Reusable display widgets
Theme.*                  Light/Dark/Victron/Glass palettes
partitions.csv           OTA-capable partition layout
extras/                   Board/library reference configuration
```

## Privacy and security notes

Victron encryption keys stored through the portal remain in the ESP32's local NVS/Preferences storage. They are not required in this repository. The temporary maintenance access point should only be enabled when needed, particularly if the monitor is installed where other people are nearby.

## Contributing

Issues, testing reports and pull requests are welcome. When reporting a hardware problem, please include the display board model/revision, ESP32 Arduino core version, TFT_eSPI version and the complete compile error or serial output.

If adding support for another display, keep board-specific pin mappings and display/touch behavior separate from the Victron/data logic where practical.

## License

CampMonitor is released under the [MIT License](LICENSE).
