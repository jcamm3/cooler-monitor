# Cooler Monitor

Controls the temperature in a cold storage room with a heater (an AC unit) and external fans. Three DS18B20 probes (room, fins, outside) drive the control logic, with freeze recovery, a manual deadband, an OLED status display, alert sounds and a status LED. Runs on a Seeed Studio XIAO ESP32-C6 on the Expansion Board Base for XIAO.

**Version 2.14.0** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer · In development: runs on one Home Assistant until it moves to its permanent one.

![Web page](docs/web-ui.png)

**How to use it:** see the [how-to guide](docs/HOWTO.md) for the web page, settings, alerts and troubleshooting.

## Features

- **3× DS18B20** Dallas 1-Wire digital temperature sensors (Room, Fins, Outside)
- **SSD1306 OLED** 128×64 display with 8 rotating status pages
- **SNTP** time sync (America/New_York), kept in the expansion board's **PCF8563 RTC** so the clock and logic have the time without Wi-Fi
- **Built-in web interface** (v3) with grouped, sortable controls
- **Home Assistant API** integration with encrypted connection
- **Thermostat entity** for Home Assistant's thermostat card: Cool/Off switches the Power Switch, the setpoint is Target Temperature (34–121 °F), and the action shows Cooling (AC), Fan (outside-air fans), Idle or Off. It runs no logic of its own; the control loop below does the work.
- **Heater + External Fan** relay control with interlock
- **Spare 1 / Spare 2**: the board's other two relays (A2, A3), switched by hand only from the web page or Home Assistant (Controls). The control loop, Power Switch and Test Mode leave them alone, and they keep their setting across reboots
- **Freeze Recovery** mode — pauses cooling when fins ≤ 32 °F until fins warm above recovery threshold
- **Manual Deadband** switch — forces heater and fans off for scheduled/manual override
- **Compressor protection** — the AC runs at least 2 minutes and rests at least 3 minutes between runs, including after a reboot or power cut
- **Outside-air fan hysteresis** — fans start when outside is 20 °F colder than the room and keep going while it stays 15 °F colder, so fans and AC don't keep swapping
- **Runtime-configurable** target temperature, hysteresis range, and freeze-recovery margin
- **Power Switch off = bench mode**: the AC and fans turn off once, then all control code stops (control loop, alerts, freeze guard and the AC rest guard), so every relay can be switched by hand or clicked with the Relay Click Test without waiting for the AC rest countdown. Only the AC/fans interlock stays. Turning it back on turns the AC and fans off and hands them back to the control loop, which waits out the AC rest time from the last manual change. Disconnect the AC before clicking it by hand: nothing stops short-cycling while the Power Switch is off
- **Status LED** (the XIAO's user LED): on while running, blinking when the Power Switch is off
- **Alerts** for Home Assistant: **Room Too Warm** (above target + a margin for 30 min), **Room Too Cold** (below a floor for 10 min), **AC Not Cooling** (AC called 15 min but the fins aren't colder than the room) **Sensor Fault** and **Relay Fault** (relay board not answering on I2C for 15 s) in the Alerts group, with their limits in Settings
- **Alert sounds** on the expansion board's buzzer: each alert, freeze recovery starting, a temperature probe with no reading for 30 s; **Alert Sounds** switch to mute, **Test Alert Sound** button
- **Board button**: short press wakes the display and shows the next page; hold 3 s to toggle the Power Switch
- **Relay board watchdog** — every 5 s the relay board is read back. If it stops answering for 15 s, **Relay Fault** turns on, the buzzer sounds and Currently Running shows **Relay Fault** (the relays stay where they were last set until it answers). If the board resets after a power blip, all four relays are put back as they should be.
- **Probe-fault fail-safe** — if the Room or Fins probe has no reading for 30 s, the heater and fans are held off and Currently Running shows **Sensor Fault**. A single missed reading is ignored, and the DS18B20's 85 °C power-on glitch value is discarded.
- **Encrypted OTA updates** and a password-protected web UI

## Hardware

| Component | Details |
|---|---|
| Microcontroller | Seeed Studio XIAO ESP32-C6 (built-in antenna) |
| Carrier | Seeed Studio Expansion Board Base for XIAO: SSD1306 OLED 128×64, PCF8563 RTC, passive buzzer, user button |
| Temperature Sensors | DS18B20 Dallas 1-Wire × 3 (Room, Fins, Outside), 4.7 kΩ pull-up to 3.3 V |
| Relay Board | XL9535-K2V5 4-channel I2C relay board (5 V, 10 A contacts), I2C address 0x20: relay A0 = Heater (AC), A1 = External Fans, A2 = Spare 1, A3 = Spare 2 |
| AC Sensor Bias Resistors | 2× 10Ω 5W Axial Ceramic Cement resistors wired in parallel (5Ω / 5W combined), powered by 5V DC, switched by the Heater (AC) Relay |

## Wiring

| Signal | XIAO pin | GPIO | Where on the expansion board |
|---|---|---|---|
| 1-Wire Bus (DS18B20) | D0 | GPIO0 | Grove A0/D0 port |
| User button | D1 | GPIO1 | on board |
| Buzzer | D3 (A3) | GPIO21 | on board |
| I2C SDA / SCL (OLED, RTC, relay board) | D4 / D5 | GPIO22 / GPIO23 | on board; relay board on a Grove IIC port's SDA-4 / SCL-5 pins |
| Status LED | — | GPIO15 | on the XIAO |

Fit a CR1220 coin cell in the expansion board so the RTC keeps time through power cuts.

### Relay board

| Relay board | Expansion board |
|---|---|
| SDA | SDA-4 (Grove IIC port) |
| SCL | SCL-5 (Grove IIC port) |
| GND | GND |
| VCC (5 V) | 5V on the right-hand header |

- Use the PH2.0-to-Dupont lead that comes with the relay board. Its 4-pin connector is the same size as a Grove connector, but the pins are in a different order, so a Grove cable would cross the wires.
- **Check the I2C voltage before connecting it.** Power the relay board from 5 V alone and measure SDA to GND. At about 3.3 V or less it is safe to connect. At about 5 V, its pull-ups would put 5 V on the XIAO, OLED and RTC: run the relay board's logic side from 3.3 V with the relays on their own 5 V (if the board has a separate input), or fit an I2C level shifter.
- **The relays need a real 5 V.** The coils draw about 70–90 mA each and will not pull in reliably on 3.3 V or a sagging 5 V: the relay's LED lights but the relay doesn't click, on a different relay each time. Measure VCC at the relay board with a relay on; it should stay at 4.75 V or more. If it doesn't, feed the board from its own 5 V supply (1 A or more) with its GND tied to the XIAO's GND.
- The A0, A1 and A2 address jumpers set the I2C address (all to GND = 0x20). If you change them, change `address:` under `xl9535:` to match. The boot log lists every I2C address found.
- At first power-up, with the AC and fans disconnected, check that all four relays are off and that each one clicks for its own switch. If the relays are on at boot, the board is low-trigger: set `relay_active_low: "true"` under `substitutions:`.

## Getting Started

1. Copy `cooler-monitor.yaml` into your ESPHome config folder (`/config/esphome/` on Home Assistant), and the shared files from [esphome-common](https://github.com/jcamm3/esphome-common) into its `common/` folder (once per Home Assistant). Fonts are downloaded from Google Fonts when it compiles.
2. Add the keys from [`secrets.example.yaml`](secrets.example.yaml) to that Home Assistant's `secrets.yaml`.
3. Install from the ESPHome dashboard (USB the first time, then over the air).

   **Upgrading from the ESP32-C3 build (1.x):** the XIAO is a new board, so flash it over USB and adopt it in Home Assistant as a new device. Its entities come back with the same names; remove the old Cooler Monitor device, which stays unavailable.
4. Open `http://<device-ip>` (digest login with `web_user` / `web_pass`) or adopt the device in Home Assistant. If Wi-Fi fails, the device starts a fallback hotspot named **Cooler Fallback Hotspot**.
5. Update the DS18B20 addresses in `cooler-monitor.yaml` to match your sensors (see **Sensor Addresses**).

## Control Logic

The main interval (5 s) runs a state machine. Higher items win:

1. **Power off** (bench mode) → no automatic control: the AC and fans were turned off once when the Power Switch went off, and after that the relays are left to manual switching and the Relay Click Test; deadband and manual deadband cleared.
2. **Probe fault** (Room or Fins with no reading for 30 s) → heater and fans off until the probe reads again.
3. **Manual Deadband** → heater and fans off.
4. **Freeze Recovery** (fins ≤ 32 °F) → heater and fans off for at least 60 s, then until the fins read above `32 + margin`.
5. **Band control** around `target ± hysteresis`:
   - **Deadband:** idle until the room reaches the upper threshold.
   - **Room at or below the lower threshold:** stop cooling and enter deadband.
   - **Idle and room above target:** start the outside-air fans if outside ≤ room − 20 °F, otherwise the AC.
   - **Fans running:** keep running down to the lower threshold while outside ≤ room − 15 °F; otherwise switch to the AC.
   - **AC running:** hand over to the fans when the room is above the upper threshold and outside ≤ room − 20 °F.

The AC (bias-resistor relay) always gets its minimum run time (120 s) and rest time (180 s), except for safety stops (power off, probe fault, manual deadband, freeze recovery), which turn it off at once. The 180 s rest also applies after every boot. The tunables are in the `substitutions:` block at the top of `cooler-monitor.yaml`.

## Test Mode

The **Test** card (from esphome-common's `test_mode.yaml`) is for bench tests. **Test Mode** has three settings:

| Setting | What happens |
|---|---|
| **Off** | Normal control. |
| **Manual Relays** | The control loop leaves Heater (AC) and External Fans alone, so you switch them by hand. |
| **Simulated Readings** | The control loop runs as normal, on **Simulated Room**, **Simulated Fins** and **Simulated Outside** instead of the probes. The OLED, Room Status and freeze recovery use the simulated values too. It works with the probes unplugged. |

- Every change of Test Mode, including back to Off, starts with both relays off and no deadband. Test Mode is **Off after every reboot** and turns itself **Off after 30 minutes**.
- While Test Mode is on, Currently Running starts with **Test:** and the OLED's second page shows **Test Mode** or **Simulated**. Entering and leaving beeps (rising = on, falling = off) if Alert Sounds is on. **Test Mode On** is in the Alerts group, and Room Too Warm, Room Too Cold and AC Not Cooling stay quiet during tests.
- Still active in Manual Relays: the interlock (the AC and fans are never on together), freeze protection (the AC turns off if the fins reach 32 °F) and the **AC rest guard**. Not active: probe faults, so you can test with probes unplugged.
- **AC rest guard (always on):** a Heater (AC) turn-on before the AC has rested 3 minutes is turned straight back off and logged, whoever asked for it. **AC Rest Remaining** on the Test card counts down the seconds until the AC may start (0 = it may start now). Entering or leaving Test Mode turns the AC off if it was running, which starts a new rest.

Test buttons:

- **Relay Click Test** (Power Switch off, or Test Mode: Manual Relays) pulses the Heater (AC), External Fans, Spare 1 and Spare 2 relays in turn, 2 s each. Disconnect the AC, fans and anything on the spares first; the spares go back to how they were afterwards. The 2 s AC pulse is let through the rest guard.
- **Play All Alert Sounds** plays every buzzer pattern in turn, 1 s apart, even with Alert Sounds off.
- **Show All Display Pages** shows each OLED page for 2 s.

Example bench test in Simulated Readings: set Simulated Room to 40 and Simulated Outside to 70, and the AC starts (after its 3-minute rest); set Simulated Outside to 15, and the fans take over; set Simulated Fins to 30, and freeze recovery starts.

## Settings

| Parameter | Default | Range |
|---|---|---|
| Target Temperature | 34 °F | 34 – 121 °F |
| Hysteresis Range | 0.5 °F | 0 – 2 °F |
| Freeze Recovery Margin | 4 °F | 0 – 4 °F (added to 32 °F) |

## OLED Display Pages

The display cycles through 8 pages every 10 seconds:

| Page | Content |
|---|---|
| 1 | Clock + Room Temp + Target Temp |
| 2 | Currently Running (PROBE FAULT / MANUAL DB / FREEZE / AC / FANS / DEADBAND / OFF) |
| 3 | Target Temperature |
| 4 | Room Temperature |
| 5 | Fins Temperature |
| 6 | Outside Temperature |
| 7 | Hysteresis Range |
| 8 | Freeze Recovery Margin |

## AC Sensor Bias Resistors

The two 10Ω 5W ceramic cement resistors are wired in parallel (5Ω combined) and powered from a 5V DC supply switched by the Heater (AC) Relay. They are wrapped around the AC unit's internal temperature sensor.

**Purpose:** When the heater (AC unit) is running, the resistors generate a small amount of heat (~5W) directly against the AC sensor. This prevents the AC unit's own sensor from reading the cold room air and triggering a false low-temperature shutdown or short-cycle, allowing the AC to run continuously under the ESPHome control logic.

**Electrical characteristics at 5V:**
- Each resistor: 10Ω, 0.5A, 2.5W
- Combined (parallel): 5Ω, 1A, 5W
- Both resistors operate well within their 5W rating

## Sensor Addresses (DS18B20)

Update these in `cooler-monitor.yaml` to match your physical sensors:

| Sensor | 1-Wire Address |
|---|---|
| Room | `0x690417a1115aff28` |
| Fins | `0x990417a10ca3ff28` |
| Outside | `0x0e0417a116ffff28` |

## Moving to another Home Assistant

The device keeps its own API key, so the move needs no re-keying:

1. Copy `cooler-monitor.yaml` to the new Home Assistant's ESPHome folder, and copy the `cooler_monitor__encryption_key` line from the old Home Assistant's `secrets.yaml` to the new Home Assistant's.
2. Install from the new Home Assistant's ESPHome dashboard and adopt the device in the new Home Assistant, using the same key.
3. Remove the device from the old Home Assistant and ESPHome dashboard.

## License

MIT — see [LICENSE](LICENSE). © 2025–2026 John Camm
