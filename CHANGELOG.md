# Changelog

All notable changes to the Cooler Monitor. The version matches `project: version` in the YAML.

## v2.18.1 — 2026-12-16

### Fixed
- The OLED's first page is titled **Cooler Monitor** (it said "Smart Cooler", left over from the original build).

### Changed
- README brought up to date: AC discharge monitoring, the SHT30 on the I2C bus, both alert limits in Settings, Diagnostics (Reset Reason, Log Level) and the OLED pages.

## v2.18.0 — 2026-12-16

### Changed
- The relay board is now a **2-channel** XL9535 board (same I2C address 0x20, relay A0 = Heater (AC), A1 = External Fans). The Relay Click Test and the relay board watchdog work on the two relays.

### Removed
- **Spare 1** and **Spare 2**: the 2-channel board has no third and fourth relay. Delete the two old switches in Home Assistant.

## v2.17.0 — 2026-12-16

### Added
- **AC Discharge Temperature** in Measurements, from the old Outside DS18B20 (`0x0e0417a116ffff28`), now clipped in the AC's outlet air. Monitoring only: it takes no part in the control loop or Sensor Fault.
- **AC Temperature Drop** in Measurements: Room minus AC Discharge while the AC runs (blank while it rests), to show whether the AC is really cooling.

## v2.16.0 — 2026-12-16

### Changed
- **Outside Temperature** now comes from an **SHT30** temperature and humidity probe on the I2C bus (0x44) instead of the third DS18B20. The entity keeps its name and ID, so Home Assistant history and the control loop carry on unchanged. A missed SHT30 reading for 15 s counts as no reading, as before.
- The I2C bus runs at 100 kHz (was 400 kHz) for the SHT30's cable.

### Added
- **Outside Humidity** in Measurements.

### Upgrading
- Wire the SHT30 to 3.3 V, GND, SDA and SCL (see the README). The Outside DS18B20 is no longer used; you can remove it from the 1-Wire bus.

## v2.15.1 — 2026-12-15

### Changed
- The SNTP clock comes from esphome-common v2.12.0 (`time.yaml`) instead of the device's own copy. Same servers, time zone and id (`sntp_time`), so nothing changes on the device. The RTC and its sync on each SNTP update stay in this file.

## v2.15.0 — 2026-12-15

### Removed
- **Test Mode** and the **Test** card (esphome-common `test_mode.yaml`). Power Switch off has been a full bench mode since v2.14.0, which covers Manual Relays; Simulated Readings was the only thing it added. Gone from Home Assistant: **Test Mode**, **Test Mode On**, **Simulated Room**, **Simulated Fins**, **Simulated Outside**.

### Changed
- **Relay Click Test**, **Play All Alert Sounds** and **Show All Display Pages** move to **Device**; **AC Rest Remaining** moves to **Diagnostics**. Relay Click Test needs the Power Switch off.
- Room Too Warm, Room Too Cold and AC Not Cooling now depend only on the Power Switch and Sensor Fault.
- `wifi: reboot_timeout: 0s` now comes from esphome-common v2.11.0 (`system.yaml`); the device's own line is removed. No change in behaviour.
- Removed `show_test_card: false` from the display (it is the default).
- The buzzer's RTTTL id is `rtttl_buzzer`, as on the other devices (was `buzzer_rtttl`).

## v2.14.1 — 2026-12-14

### Changed
- Logging comes from esphome-common v2.9.0: compiled at DEBUG and changeable while the device runs with the new **Log Level** select in Diagnostics (back to the start level at every restart). This device starts at INFO, as before, and can be raised to DEBUG.

## v2.14.0 — 2026-12-14

### Changed
- **Power Switch off is now a bench mode.** The AC and fans turn off once, then all control code stops: no control loop, alerts, freeze guard or AC rest guard. Every relay can be switched by hand, and the **Relay Click Test** runs, with no rest countdown and no need for Test Mode. Only the AC/fans interlock stays. Disconnect the AC before clicking it by hand.
- **Power Switch on** turns the AC and fans off and hands them back to the control loop, which waits out the AC rest time from the last manual change. Spare 1 and Spare 2 are never touched.

## v2.13.0 — 2026-12-14

### Added
- **Spare 1** and **Spare 2** switches in Controls for the relay board's other two relays (A2, A3). Manual only: the control loop, Power Switch and Test Mode leave them alone. They start off on a new board and keep their setting across reboots.
- The **Relay Click Test** now pulses all four relays: Heater (AC), External Fans, Spare 1, Spare 2 (2 s each). The spares go back to how they were before the test.
- The relay board watchdog checks and restores all four relays after a board reset.

## v2.12.0 — 2026-12-13

### Added
- **Reset Reason** in Diagnostics (as smart-cooler v1.10.0): why the board last restarted, e.g. an over-the-air install, power loss, watchdog or crash. After an install that rolls back, it shows why the new build reset.

## v2.11.1 — 2026-12-13

### Changed
- No leading space on **Room Temperature**, **Currently Running** and **Room Status** (released with smart-cooler v1.15.0, which made the same change).

### Upgrading
- If Home Assistant shows a renamed entity as a new one, give it the old entity's ID (delete the old one first) to keep its history and every automation and dashboard that uses it.

## v2.11.0 — 2026-12-13

### Added
- **AC Rest Remaining** (Test card, under Test Mode): seconds until the AC may start again after its 3-minute rest, updated every 2 s; 0 when it may start now or is running. A Heater (AC) turn-on before it reaches 0 is refused by the AC rest guard.

### Fixed
- README: changing Test Mode only restarts the AC's rest when the AC was running.

## v2.10.0 — 2026-12-13

### Added
- **Test Mode** (esphome-common v2.7.0 `test_mode.yaml`) and a **Test** card:
  - **Manual Relays:** the control loop lets go of Heater (AC) and External Fans so you can switch them by hand. The interlock, freeze protection (AC off at fins ≤ 32 °F) and the AC rest guard stay on; probe faults don't stop a test.
  - **Simulated Readings:** the control loop runs on new **Simulated Room**, **Simulated Fins** and **Simulated Outside** numbers instead of the probes. The OLED, Room Status and freeze recovery follow the simulated values, and it works with the probes unplugged.
  - Off at every boot and after 30 minutes. Each change starts from both relays off and no deadband, and beeps if Alert Sounds is on. **Test Mode On** is in the Alerts group.
  - Room Too Warm, Room Too Cold and AC Not Cooling stay quiet while Test Mode is on.
  - Currently Running starts with **Test:**, and the OLED's second page shows **Test Mode** or **Simulated**.
- Test buttons: **Relay Click Test** (Manual Relays only: each relay for 2 s), **Play All Alert Sounds** and **Show All Display Pages**. The display stops rotating while it steps through the pages.
- **AC rest guard:** a Heater (AC) turn-on before the AC has rested `min_ac_off_s` (3 min) is turned straight back off and logged, from any source. A refused try doesn't restart the rest time. The control loop already waited, so this only catches manual switching.

### Fixed
- README version line (it still said 2.7.0).

### Upgrading
- Copy esphome-common v2.7.0's `test_mode.yaml` into each Home Assistant's `common/` folder first. The deploy script now includes it.

## v2.9.0 — 2026-12-13

### Added
- **Relay Fault** alert. Every 5 s the relay board's output and direction registers are read back. If the board doesn't answer for 3 checks in a row (15 s), Relay Fault turns on in the Alerts group, the buzzer plays its own pattern, the error is logged, and Currently Running and the OLED show **Relay Fault**. The relays stay where they were last set until the board answers again, so the AC or fans may be stuck on or off.
- **Relay restore after a power blip.** If the relay board answers but its relays don't match the switches (for example after it lost power and reset), both relays are put back as they should be and a warning is logged. The relay that should be off is always set first, so the AC and fans are never on together.

### Changed
- Relay polarity is one setting, `relay_active_low` under `substitutions:`, used by both relay pins and the restore check. Set it to `"true"` for a low-trigger board.

## v2.8.0 — 2026-12-13

### Changed
- **Relays now on an XL9535-K2V5 4-channel I2C relay board** instead of two GPIO relays. The board shares the expansion board's I2C bus with the OLED and RTC, at address 0x20: relay A0 is Heater (AC) and relay A1 is External Fans. Relays A2 and A3 are spare. D6 and D7 are free.
- The I2C bus is scanned at boot, so the log shows the relay board's address (with the OLED at 0x3C and the RTC at 0x51).

### Upgrading
- Rewire the relays as described under **Wiring → Relay board** in the README, and check the I2C voltage before connecting.
- If the relay board's address jumpers aren't all at GND, set `address:` under `xl9535:` to match.
- Before reconnecting the AC and fans, check that both relays are off at boot and that each switch clicks its own relay. If the relays are on at boot, set `inverted: true` on both relay pins.
- The entities are unchanged.

## v2.7.0 — 2026-12-12

### Changed
- Shorter entity names, so they fit on one line on the web page and in Home Assistant. Units move out of the names into the unit shown beside the value. Room Too Warm Margin (°F) → **Too Warm Margin**; Room Too Cold (°F) → **Too Cold Limit**; Enable Deadband (Manual) → **Manual Deadband**.

### Upgrading
- Each renamed entity appears in Home Assistant as a new entity. Give it the old entity's ID (delete the old one first) to keep its history and every automation and dashboard that uses it.

## v2.6.1 — 2026-12-12

### Changed
- Web page: Room Too Warm Margin (°F), Room Too Cold (°F) moved from Alerts to **Settings**. The Alerts group now holds only the alerts themselves (on/off).

## v2.6.0 — 2026-12-12

### Added
- New **Alerts** group on the web page, with Sensor Fault (moved from Measurements) and three new alerts, each beeping when Alert Sounds is on:
  - **Room Too Warm**: above Target Temperature + **Room Too Warm Margin** (default 5 °F) for 30 minutes (door left open, or the AC cannot keep up).
  - **Room Too Cold**: below **Room Too Cold** (default 32 °F) for 10 minutes (produce can freeze; the AC or bias heater may be stuck on).
  - **AC Not Cooling**: the AC has been called for 15 minutes but the fins are not at least 5 °F colder than the room (failed, iced over, or no power). Catches a failed AC before the room warms up.
- All three stay clear during a Sensor Fault and while the Power Switch is off.

## v2.5.0 — 2026-12-12

### Changed
- **Power Switch** comes from esphome-common (`power.yaml`). Off: the AC and fans stay off, the OLED goes off and the LED blinks. On: the LED goes steady and the OLED comes back if it was on. It now starts on for a new board (it used to start off) and remembers its setting. Needs esphome-common v2.6.0 (`power.yaml`).

### Upgrading
- The Power Switch is a new entity in Home Assistant (the old name started with a space). Delete the old one, and point any automation that used it at the new Power Switch.

## v2.4.0 — 2026-12-12

### Added
- **Sensor Fault** (problem) in Measurements: on when a temperature probe has had no reading for 30 s. The control loop already held the heater and fans off and beeped; this makes the fault visible in Home Assistant.
- `rtttl_play` action: Home Assistant can play any RTTTL tune on the buzzer.

### Changed
- Wi-Fi `reboot_timeout: 0s`: the cooler no longer reboots (and resets its relays) after 15 minutes without Wi-Fi. Needs esphome-common v2.5.0 for the matching Home Assistant setting.

## v2.3.1 — 2026-12-12

### Changed
- Web page: **Power Switch** moved from the Device group to the top of the Controls group.

## v2.3.0 — 2026-12-12

### Added
- **Thermostat** climate entity (ESPHome template climate, in °F) so Home Assistant can show the cooler on its thermostat card. It is a front end only:
  - Mode **Cool** / **Off** turns the Power Switch on and off.
  - The setpoint is Target Temperature, in whole °F from 34 to 121.
  - The action shows **Cooling** while the AC runs, **Fan** while the outside-air fans run, **Idle** otherwise, and **Off** when the Power Switch is off.
  - Changes made from the web page, the board button or the existing entities show up on the thermostat within 5 s.

### Removed
- A stray file committed by mistake in v2.2.0 (a saved copy of `git diff` output).

## v2.2.0 — 2026-12-12

### Fixed
- **Fan/AC relay glitch:** the control loop read the fan relay once at the start of each 5 s check. On the check where the fans started, the AC was turned on in the same pass and the interlock shut the fans straight off. The loop now reads the relays live and decides one mode per check.
- **Dead probes went unnoticed:** `filter_out: nan` kept a failed probe's last good value, so control ran on a stale reading and the probe-fault alert could only sound before the first reading after boot. Failed reads now pass through. After 30 s with no Room or Fins reading, the heater and fans are held off, Currently Running and Room Status show **Sensor Fault**, and the OLED shows **PROBE FAULT**. A single missed reading holds the current state. An Outside probe with no reading sounds the alert but doesn't stop control; the fans just won't start.
- The DS18B20 85 °C power-on-reset value is discarded instead of being used.
- Freeze recovery no longer ends early when the fins probe has no reading.
- Currently Running and OLED page 2 show Freeze Recovery ahead of AC, Fans and Deadband (it was hidden behind Deadband).

### Added
- **Compressor protection:** the AC runs at least 120 s before a normal stop and rests at least 180 s before restarting, including after every boot. Safety stops are immediate.
- **Outside-air fan hysteresis:** fans start at outside ≤ room − 20 °F and keep running while outside ≤ room − 15 °F. Fans now cool down to the lower threshold (into deadband) instead of stopping at the upper threshold and handing over to the AC.
- `substitutions:` block with the control tunables (freeze temperature, AC minimum run and rest times, fan deltas, probe-fault delay).

### Removed
- The boot check for a missing room reading (it ran before the first reading, and the relays already start off) and the "reading above 125 °F" handlers (they only logged).

### Changed
- Room Status is now Above Target / Ok / Below Target against the `target ± hysteresis` band, plus Sensor Fault and Unknown. Its id changed from `pressure_status` to `room_status`; the entity name is unchanged.
- The control loop logs only when something changes.

### Upgrading
- Flash over the air as usual. Expect the AC to wait 3 minutes after the restart before it starts.

## v2.1.0 — 2026-12-11

### Changed
- **Fixed:** the Heater (AC) and External Fans relays are on D6 (GPIO16) and D7 (GPIO17) as documented; v2.0.0 still had the ESP32-C3 pins (GPIO4/5).
- Removed AC State, FAN State, DEADBAND State, Power State and Manual Deadband (they mirrored switches or Currently Running), and Target Temp, Hysteresis and Freeze Recovery Temp (copies of the Settings).
- The control logic reads the Settings and relays directly; the copy variables and the 5-second log line are gone.
- Needs esphome-common v2.1.0.

### Upgrading
- Removed entities stay in Home Assistant as unavailable; delete them from the device page.

## v2.0.0 — 2026-12-11

### Changed
- New hardware: Seeed Studio XIAO ESP32-C6 on the Expansion Board Base for XIAO (was ESP32-C3-DevKitM-1). ESP-IDF framework; the RF switch is set for the built-in antenna at boot.
- Pins: 1-Wire on D0 (GPIO0, Grove A0/D0), Heater (AC) relay on D6 (GPIO16), External Fans relay on D7 (GPIO17), OLED on the expansion board's I2C (GPIO22/23).
- Status LED is the XIAO's single-colour LED (GPIO15): on while running, blinking when the Power Switch is off. The RGB colour effects are gone.

### Added
- PCF8563 RTC on the expansion board: sets the clock at boot and is updated on every SNTP sync, so the time is right without Wi-Fi.
- Buzzer alerts: freeze recovery starting, a temperature probe with no reading. **Alert Sounds** switch (on by default) and **Test Alert Sound** button, both under Device.
- **Board Button**: short press wakes the display and shows the next page; hold 3 s to toggle the Power Switch.

### Upgrading
- Flash over USB and adopt as a new device in Home Assistant, then remove the old Cooler Monitor device.

## v1.4.0 — 2026-12-11

### Changed
- Web page uses the esphome-common v2.0.0 core groups: Measurements, Controls, Settings, Device, Board I/O, Diagnostics (empty ones are not shown). No device groups. The old device-specific groups and the System group are gone; Restart and Safe Mode are under Device.
- The top card shows the main readings first.
- Requires esphome-common v2.0.0: copy its `system.yaml` into `common/` together with this file.

## v1.3.8 — 2026-12-11

### Changed
- Web page groups follow the esphome-common layout (v1.5.0): device groups, then Settings, Device, System. Power Switch, OLED Display and Onboard LED are in the shared **Device** group (OLED Display and Onboard LED had no group, so they showed in a second Settings card).

## v1.3.7 — 2026-12-11

### Changed
- Shorter device comment (the web page subtitle): `Cooler controller`.

## v1.3.6 — 2026-12-11

### Changed
- Web page section headers have no emoji icons (for example `Settings` instead of `⚙️ Settings`), matching every jcamm3 ESPHome device.

## v1.3.5 — 2026-12-11

### Changed
- Web page: uses the shared esphome-common page (`ui/`, esphome-common v1.3.0). `esphome: comment:` starts with `ui:cold`, which picks the device drawing.

## v1.3.4 — 2026-12-08

### Changed
- OTA migration finished: updates are encrypted with the device's API key; the temporary `password` / `allow_plaintext_upload` lines and their secret are removed.
- Browser upload enabled (`ota: platform: web_server`), protected by the web login.

## v1.3.3 — 2026-12-08

### Changed
- Secrets use the names the ESPHome dashboard writes: `cooler_monitor__encryption_key` and `cooler_monitor__ota_password`.

## v1.3.2 — 2026-12-08

### Changed
- The API key comes from this device's own secret, `cooler_monitor_api_key`, instead of the shared `api_encryption_key`. OTA updates are encrypted with the same key.
- The OTA password secret is renamed `cooler_monitor_ota_password` (was `cooler_ota_password`), so every secret starts with the device name.

## v1.3.1 — 2026-12-08

### Changed
- File renamed to `cooler-monitor.yaml`, and the device name set to `cooler-monitor` / "Cooler Monitor", to match Home Assistant. The repo, the device and the file now share one name.
- Web UI settings come from `common/web_ui.yaml` and the diagnostics from `common/system.yaml` ([esphome-common](https://github.com/jcamm3/esphome-common)) instead of a copy inside this file. Same entities as before, plus a **Safe Mode** button.

## v1.3.0 — 2026-12-06

### Security
- API key, fallback-AP password and web UI login come from `secrets.yaml`; the web UI uses digest authentication.
- OTA uses encryption with the API key (ESPHome 2026.9+). See README for the two-step migration.

### Changed (shared layout for all jcamm3 ESPHome projects)
- `cooler.yaml` moved from `.esphome/` to the repository root.
- Fonts come from Google Fonts at compile time (Arimo replaces Arial), so no font files are needed.
- Diagnostics are one identical **📊 System** block: Status, Restart, Uptime, Uptime (formatted), WiFi Signal, Internal Temperature, IP Address, Connected SSID, ESPHome Version.
- File header, section names and web UI groups follow the shared layout; `secrets.example.yaml` lists the secrets.

### Home Assistant entity changes
- **Restart** is now a button. The old restart switch shows as unavailable and can be deleted.
- **WiFi Signal** is new.

### Removed
- Unused fonts (Open Sans, Silkscreen, extra Roboto/Arial sizes).

## v1.2.1 — 2025-06-28

### Fixed
- Freeze Recovery script was never triggered — added `freeze_recovery_script.execute()` call to the main 5s control loop when fins ≤ 32 °F and recovery is not already active.
- Heater activation conditions now check `fan_state` to prevent `ac_state` and `fan_state` flags both being set to true in the same evaluation tick (relay interlock prevented physical conflict, but state flags were inconsistent).
- `Currently Running` text sensor now correctly surfaces `Manual Deadband` as the highest-priority status, matching OLED page 2 behavior.
- `show_test_card` set to `false` — removes the test pattern flash on every reboot.
- Corrected stale log message from `"15s interval logic executed"` to `"5s interval logic executed"`.

### Documentation
- Added AC Sensor Bias Resistors to hardware table and dedicated notes section: 2× 10Ω 5W ceramic cement resistors wired in parallel (5Ω / 5W combined), powered by 5V DC, switched by the Heater (AC) Relay, wrapped around the AC unit's internal temperature sensor to prevent false low-temperature shutdowns.

## v1.2.0 — 2025-06-18

### Changed
- Bumped version to 1.2.0 in file header.

## v1.1.2 — 2025-06-27

### Fixed
- Manual Deadband now forcibly disables heater and fans when active, regardless of temperature logic state.

## v1.1.1 — 2025-06-22

### Added
- `manual_deadband_state` global variable and `Enable Deadband (Manual)` template switch.
- Manual Deadband binary sensor and OLED page 2 status label ("MANUAL DB").
- Manual deadband override block in main 5 s control loop.

### Changed
- OLED page 2 "Currently Running" now surfaces MANUAL DB as the highest-priority status.

## v1.1.0 — 2025-06-18

### Added
- Freeze Recovery script: pauses cooling when fins ≤ 32 °F, waits until fins warm above `32 + safety_margin` before resuming.
- `freeze_recovery` global and `Freeze Recovery` binary sensor.
- `Freeze Recovery Margin` number control (runtime-settable, 0–4 °F added to 32 °F floor).
- `Freeze Recovery Temp` template sensor reflecting current recovery threshold.
- OLED pages 7 (Hysteresis) and 8 (Recovery Margin).
- Web server v3 with sorting groups: Relays, Environment, Config, Status.
- Manual `OLED Display` template switch.
- ` Power Switch` template switch with LED feedback (green on / red off).
- Sensor error handler: readings above 125 °F log an error and retry after 30 s.
- Safe boot: relays disabled if room sensor is NaN at startup.

### Changed
- Board updated from Seeed XIAO ESP32-C3 to **ESP32-C3-DevKitM-1**.
- Temperature sensors changed from SHT30 (I2C temp/humidity) to **3× DS18B20** (1-Wire: Room, Fins, Outside).
- GPIO assignments revised to match DevKitM-1 layout (see README).
- LED driver changed from `neopixelbus` to `esp32_rmt_led_strip` (WS2811 GRB).
- I2C SDA/SCL updated to GPIO9/GPIO7.
- NTP timezone set to `America/New_York`.
- Heater and fan relays configured with `interlock` to prevent simultaneous activation.

## v1.0.0 — 2025-06-09

### Added
- Initial release for Smart Cooler.
- Core logic for relay / temperature / fan control.
- OLED status display with multi-page info.
- Web server & Home Assistant integration.
- Runtime configuration for setpoint, hysteresis, and margin.
- Secure OTA and API integration.
