# CampMonitor V1.3.0

- Removed the compile-time DS3231 adjustment during startup. Cold boots no longer overwrite the user-set time.
- Added read-back verification after saving the date and time from the Clock page.
- Reduced Clock page flicker by refreshing only the live RTC line once per second.
- Added rolling 30-day history in the AT24C32 EEPROM at I2C address 0x57.
- A completed day's solar generated, battery charged, battery used, start SOC and end SOC are archived at the configured 06:00 rollover.
- Added a History navigation page showing six records per page; tap the list to advance through up to 30 days.
- Preserved all existing pages and project files from V1.2.3.
