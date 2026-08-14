# CampMonitor 1.2.0

- Added DS3231 support on GPIO32 SDA and GPIO25 SCL.
- Added touchscreen Clock Settings page; no internet or stored Wi-Fi required.
- Added configurable energy-day rollover, defaulting to 06:00.
- Added Energy Today page with solar generated, battery charged, battery used,
  battery net and starting SOC.
- Added live-current integration and Preferences persistence.
- Demo/search/lost readings are excluded from energy totals.
- Expanded bottom navigation for Energy and Clock pages.
# Version 1.1

- Restored animated demo fallback after five minutes without decoded live data.
- Added SEARCHING, LIVE, LOST, and DEMO status indications.
- Reduced display sleep timeout to five minutes.
- Enlarged SOC using the same TFT font at 2x scale.
- Corrected Total Consumption to use SmartShunt discharge only, avoiding
  double-counting SmartSolar load output.

# Alpha 10

- Added five-band battery SOC colours.
- Added charging bolt and low-SOC flash.
- Restyled SOC number and percent sign.
- Changed Used Ah and Time Left to two decimal places.
- Updated splash/version branding for the Alpha 10 field trial.

# CampMonitor Freenove 4-inch Alpha 8

- Integrated proven GPIO27 backlight PWM control.
- Attach LEDC only after TFT_eSPI display initialization.
- Added true backlight-off sleep and PWM brightness levels.
- Suspended page redraws while the screen is asleep.
- Added reliable two-second long-press detection with release grace period.
- Added fresh-touch wake gating and full page redraw after wake.
- Retained rotation 3 and mirrored X touch correction.
- Victron BLE and setup/key logic remain unchanged.

## 0.9.0 Alpha 9
- Added multi-device Victron discovery and MAC-specific key provisioning.
- Added friendly BLE names, RSSI, per-device state, key replacement and removal.
- Enabled active BLE scans for scan-response names.
- Added migration for Alpha 8 shortened-MAC preference keys.
- Disabled demo data during normal operation and added a waiting-for-live-data dashboard.
- Expanded on-device BLE diagnostics.

## Alpha 9.1
- Fixed Victron record type extraction: the type is manufacturer-data byte 6, not byte 3.
- Added record type, packet length, and key-identifier diagnostics to the setup portal.
- Reduced BLE inter-scan pause to improve display freshness.

## Alpha 9.2
- Redesigned Home power-flow labels to place solar W/A between sun and battery.
- Displayed total inferred house W/A between battery and house.
- Stopped using SmartSolar load-output data as the house total.
- Added SmartSolar load-output amps to the Charge page.
- Corrected Victron charger state mapping, including Bulk/Absorption/Float.

## Alpha 9.3
- Corrected the home-page house-current estimate.
- SmartShunt current remains the signed NET battery current on the battery card.
- House watts are calculated from charger power minus net battery power.
- House amps are now derived from house watts divided by SmartShunt voltage,
  avoiding cross-device current rounding discrepancies.


## Alpha 9.4
- Removed inferred house-load calculation.
- Home red flow values now total SmartShunt discharge plus SmartSolar load outputs.
- Added Camp Shunt as a source on Loads page.
- Loads footer totals direct source readings.
- Chargers footer now reports total input amps and watts.

## V1.5.0
- Added persistent Light, Dark, Victron and Glass themes with a touchscreen selector on Status.
