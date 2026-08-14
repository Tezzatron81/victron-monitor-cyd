# CampMonitor 1.2.2

Compile fix for Adafruit RTClib 2.1.4:

- Changed `RtcManager::now()` from a `const` member function to a normal member function.
- RTClib's `RTC_DS3231::now()` is not declared `const`, so calling it through a const-qualified wrapper caused compilation to fail.
- No functional behaviour was changed.
