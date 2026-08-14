# CampMonitor Version 1.2.2

- Added a live DS3231 time display to the top header.
- Time is shown as `HH:MM:SS` beside the page title and before the BLE/Wi-Fi indicators.
- The clock refreshes once per second using a small bounded redraw to minimise flicker.
- Shows `--:--:--` if the RTC is unavailable.
- Uses the warning colour until the RTC has been manually set after a lost-power event.
