# Beads archive: ryanmaule/epicweatherbox

Every record in this register when beads was retired on 2026-11-15 (49 closed, 4 open, 1 in_progress). Open issues moved to GitHub; the GitHub column links them.

| ID | Status | Type | Title | Created | Closed | GitHub | Close reason |
|---|---|---|---|---|---|---|---|
| `smalltv-custom-pl7` | closed | epic | Phase 0: Development Environment Setup | 2025-12-18 | 2025-12-18 |  | Development environment set up - PlatformIO configured, build verified |
| `smalltv-custom-xau` | closed | epic | Phase 1: Minimal Safe Firmware (OTA-capable) | 2025-12-18 | 2025-12-18 |  | Phase 1 complete - OTA (ArduinoOTA + Web), WiFiManager, watchdog, LittleFS. Build: v0.2.0-dev, RAM 42.9%, Flash 38.9% |
| `smalltv-custom-dmr` | closed | epic | Phase 2: Display Driver | 2025-12-18 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-148` | closed | epic | Phase 3: WiFi & Web Server | 2025-12-18 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-5fi` | closed | epic | Phase 4: Time & NTP | 2025-12-18 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-pv1` | closed | epic | Phase 5: Weather API Integration | 2025-12-18 | 2025-12-22 |  | Superseded by Phase A: Weather API Integration (smalltv-custom-1p2) |
| `smalltv-custom-13n` | closed | epic | Phase 6: Dual Location Support | 2025-12-18 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-w72` | closed | epic | Phase 7: Web Configuration Interface | 2025-12-18 | 2025-12-22 |  | Superseded by Phase B: Web Admin with Display Preview (smalltv-custom-3j9) |
| `smalltv-custom-coq` | closed | epic | Phase 8: Polish & Optimization | 2025-12-18 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-dmr.2` | closed | task | Verify TFT_eSPI build flags in platformio.ini | 2025-12-18 | 2025-12-23 |  | Completed: TFT_eSPI configured with BGR color order, display tested successfully with weather screens, backlight PWM working via GPIO5 |
| `smalltv-custom-dmr.3` | closed | task | Create display.h interface | 2025-12-18 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-dmr.4` | closed | task | Create display.cpp with TFT_eSPI wrapper | 2025-12-18 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-dmr.5` | closed | task | Test display with color bar pattern | 2025-12-18 | 2025-12-23 |  | Completed: TFT_eSPI configured with BGR color order, display tested successfully with weather screens, backlight PWM working via GPIO5 |
| `smalltv-custom-dmr.6` | closed | task | Implement backlight PWM control on GPIO5 | 2025-12-18 | 2025-12-23 |  | Completed: TFT_eSPI configured with BGR color order, display tested successfully with weather screens, backlight PWM working via GPIO5 |
| `smalltv-custom-4rw` | closed | task | Hardware test: Flash to NodeMCU and verify OTA | 2025-12-18 | 2025-12-22 |  | Successfully flashed via USB, connected to AP, configured WiFi, tested OTA 3+ times (all successful) |
| `smalltv-custom-1p2` | closed | epic | Phase A: Weather API Integration (Open-Meteo) | 2025-12-22 | 2025-12-22 |  | Phase A complete - weather.h/cpp with Open-Meteo integration, 7-day forecast, dual location, caching, and API endpoints |
| `smalltv-custom-3j9` | closed | epic | Phase B: Web Admin with Display Preview | 2025-12-22 | 2025-12-22 |  | Phase B complete: minimal admin panel with location config implemented |
| `smalltv-custom-m6a` | closed | epic | Phase C: Display Abstraction Layer | 2025-12-22 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-2jn` | closed | epic | Phase D: SmallTV Deployment | 2025-12-22 | 2025-12-23 |  | Completed in v1.0 release |
| `smalltv-custom-1p2.1` | closed | task | Create weather.h interface with WeatherData and ForecastDay structs | 2025-12-22 | 2025-12-22 |  | Created weather.h with WeatherData, ForecastDay, CurrentWeather structs and function declarations |
| `smalltv-custom-3j9.1` | closed | task | Create admin.html page with responsive layout | 2025-12-22 | 2025-12-22 |  | Implemented minimal admin with embedded location config |
| `smalltv-custom-1p2.2` | closed | task | Implement weather.cpp with Open-Meteo HTTP client | 2025-12-22 | 2025-12-22 |  | Implemented weather.cpp with Open-Meteo client, JSON parsing, and 20-min caching |
| `smalltv-custom-3j9.2` | closed | task | Implement 240x240 canvas preview component | 2025-12-22 | 2025-12-22 |  | Deferred: canvas preview not needed for production firmware |
| `smalltv-custom-1p2.3` | closed | task | Add JSON parsing for weather response | 2025-12-22 | 2025-12-22 |  | Implemented weather.cpp with Open-Meteo client, JSON parsing, and 20-min caching |
| `smalltv-custom-3j9.3` | closed | task | Add location configuration UI with geocoding | 2025-12-22 | 2025-12-22 |  | Implemented minimal admin with embedded location config |
| `smalltv-custom-1p2.4` | closed | task | Implement weather caching (20-min interval) | 2025-12-22 | 2025-12-22 |  | Implemented weather.cpp with Open-Meteo client, JSON parsing, and 20-min caching |
| `smalltv-custom-3j9.4` | closed | task | Add display settings UI (brightness, units, intervals) | 2025-12-22 | 2025-12-22 |  | Deferred: canvas preview not needed for production firmware |
| `smalltv-custom-1p2.5` | closed | task | Add /api/weather endpoint returning JSON | 2025-12-22 | 2025-12-22 |  | Added /api/weather and /api/weather/refresh endpoints |
| `smalltv-custom-3j9.5` | closed | task | Create /api/preview endpoint for canvas data | 2025-12-22 | 2025-12-22 |  | Deferred: canvas preview not needed for production firmware |
| `smalltv-custom-3j9.6` | closed | task | Implement /api/config endpoint for settings persistence | 2025-12-22 | 2025-12-22 |  | Implemented minimal admin with embedded location config |
| `smalltv-custom-dmr.7` | closed | task | Enable FreeSans smooth fonts in TFT display | 2025-12-23 | 2025-12-23 |  | Enabled FreeSans smooth fonts (9/12/18/24pt regular and bold). Updated boot screen, current weather, and forecast screens to use smooth font |
| `smalltv-custom-dmr.8` | closed | task | Create procedural pixel-art weather icons (from reference image) | 2025-12-23 | 2025-12-23 |  | Created procedural pixel-art weather icons using fillRect(). Icons for: sun, moon, cloud, rain, snow, fog, thunderstorm, and combo variants. |
| `smalltv-custom-dmr.9` | closed | task | Refine screen layouts with fonts and icons | 2025-12-23 | 2025-12-23 |  | Refined screen layouts: boot screen uses 18pt fonts, current weather has two-column layout (icon left, temp right), forecast cards have impr |
| `smalltv-custom-dmr.10` | closed | task | Add GIF playback support (line-by-line decoding) | 2025-12-23 | 2025-12-23 |  | GIF support disabled due to memory constraints |
| `smalltv-custom-xc4` | closed | feature | v1.1: Custom Screen Feature | 2025-12-23 | 2025-12-23 |  | Implemented custom text screen with header/body/footer, admin panel tab, and display preview |
| `smalltv-custom-oha` | open | feature | Make admin preview match TFT screen rendering | 2025-12-23 |  | [#1](https://github.com/ryanmaule/epicweatherbox/issues/1) |  |
| `smalltv-custom-no0` | closed | task | Make custom screen footer bar same height as main screen | 2025-12-23 | 2025-12-23 |  | Fixed in v1.3.1 |
| `smalltv-custom-c5p` | closed | task | Remove forecast screen count text from Carousel section | 2025-12-23 | 2025-12-23 |  | Fixed in v1.3.1 |
| `smalltv-custom-972` | closed | feature | Add GitHub release update notification to System tab | 2025-12-23 | 2025-12-24 |  | Closed |
| `smalltv-custom-oj4` | closed | task | Remove main page, make /admin the default | 2025-12-23 | 2025-12-24 |  | Closed |
| `smalltv-custom-6ma` | closed | task | Remove /preview endpoint completely | 2025-12-23 | 2025-12-23 |  | Fixed in v1.3.1 |
| `smalltv-custom-1q0` | closed | task | Add Factory Reset link to footer | 2025-12-23 | 2025-12-24 |  | Closed |
| `smalltv-custom-oax` | closed | feature | Create project-manager agent | 2025-12-23 | 2025-12-23 |  | Created comprehensive project-manager.md agent with beads integration, session planning, release coordination, and work management capabilit |
| `smalltv-custom-igu` | closed | feature | Create documentation agent | 2025-12-23 | 2025-12-23 |  | Created comprehensive documentation.md agent with templates for README.md, CLAUDE.md updates, version consistency checks, and integration wi |
| `smalltv-custom-fto` | closed | feature | Add agentic workflow instructions to Claude | 2025-12-23 | 2025-12-23 |  | Added comprehensive AI Agents section to CLAUDE.md with project-manager, release-manager, documentation, and esp8266-developer agents. Creat |
| `smalltv-custom-fau` | closed | task | Audit and cleanup project files | 2025-12-23 | 2025-12-24 |  | Removed ~350 lines of dead code (handleAdminLegacy function), updated config.h comments |
| `smalltv-custom-6yj` | closed | bug | Carousel dots don't progress on location sub-screens | 2025-12-23 | 2025-12-23 |  | Fixed in v1.3.1 |
| `smalltv-custom-apn` | closed | feature | Create arduino-developer agent | 2025-12-23 | 2025-12-23 |  | Created comprehensive esp8266-developer.md agent with hardware context, memory management, watchdog handling, coding standards, and integrat |
| `smalltv-custom-hk1` | closed | feature | Add configurable accent colors via admin panel | 2025-12-24 | 2025-12-24 |  | Implemented full theme system with 3 themes (Classic, Sunset, Custom) and admin UI with 14 color pickers for custom theme customization |
| `smalltv-custom-9e2` | closed | task | Train agents: increment version for admin.html changes | 2025-12-24 | 2025-12-24 |  | All agents now include admin.html version increment guidance: Release Manager (Phase 4 check #9), Project Manager (Section 6 + workflow), Do |
| `smalltv-custom-8zn` | open | task | Memory optimization audit and improvements | 2025-12-24 |  | [#2](https://github.com/ryanmaule/epicweatherbox/issues/2) |  |
| `smalltv-custom-rio` | open | task | Code audit and cleanup | 2025-12-24 |  | [#3](https://github.com/ryanmaule/epicweatherbox/issues/3) |  |
| `smalltv-custom-25y` | open | task | Documentation audit and cleanup | 2025-12-24 |  | [#4](https://github.com/ryanmaule/epicweatherbox/issues/4) |  |
| `smalltv-custom-ng9` | in_progress | feature | Add YouTube Stats screen feature (v1.6.0) | 2025-12-24 |  | [#5](https://github.com/ryanmaule/epicweatherbox/issues/5) |  |
