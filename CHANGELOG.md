# Changelog

## v1.5.1

- Reduced screen-saver timeout from five minutes to two minutes.
- Theme selection now returns directly to the Home/Dashboard page.
- Removed the redundant Back to Status action from the theme selector.
- Prepared the source tree for public GitHub distribution.

## v1.5.0

- Added persistent Light, Dark, Victron and Glass themes.
- Added touchscreen theme selection from the Status/System interface.

## v1.4.0

- Added larger clock/date presentation.
- Added temporary maintenance Wi-Fi access point and browser OTA firmware upload.
- Kept maintenance operation independent of property/home Wi-Fi credentials.

## v1.3.0

- Added rolling 30-day daily-energy history using the RTC module's AT24C32 EEPROM.
- Added automatic history save at the configured 06:00 energy-day rollover.
- Improved RTC handling so manually set time is not overwritten by a compile timestamp after cold boot.
- Reduced unnecessary clock-page redraws.

## v1.2.x

- Added DS3231 RTC support on SDA GPIO32 / SCL GPIO25.
- Added touchscreen clock setting and configurable energy-day rollover.
- Added Energy Today accounting and Preferences persistence.
- Added the header clock and subsequent RTC/compile fixes.

## v1.1 / Alpha development

Earlier development established the Freenove 4-inch display port, reliable touch and screen sleep, Victron BLE discovery and key provisioning, SmartShunt/SmartSolar pages, direct-source load/charge presentation, demo fallback and the five-band battery presentation.
