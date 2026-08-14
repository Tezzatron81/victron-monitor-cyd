# CampMonitor V1.5.0

- Adds four selectable display themes: Light, Dark, Victron and Glass.
- Adds a Display Theme selector under the Status page.
- Theme changes apply immediately and are stored in ESP32 Preferences so they survive power loss.
- Keeps the V1.4.0 RTC, 30-day history, Victron BLE decoding, 5-minute sleep, brightness long-press and maintenance/OTA portal.
- Merges OTA status into one Status-page card to make room for the Display Theme control.
- Preserves the Freenove ST7796 inversion setting and compensates RGB565 palette values in software so theme colours appear correctly on the physical display.
