# Cooler Monitor

Controls the temperature in a cold storage room with a heater (an AC unit) and external fans. Three DS18B20 probes (room, fins, outside) drive the control logic, with freeze recovery, a manual deadband, an OLED status display, alert sounds and a status LED. Runs on a Seeed Studio XIAO ESP32-C6 on the Expansion Board Base for XIAO.

**Version 2.1.0** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer · In development: runs on one Home Assistant until it moves to its permanent one.

## Features

- **3× DS18B20** Dallas 1-Wire digital temperature sensors (Room, Fins, Outside)
- **SSD1306 OLED** 128×64 display with 8 rotating status pages
- **SNTP** time sync (America/New_York), kept in the expansion board's **PCF8563 RTC** so the clock and logic have the time without Wi-Fi
- **Built-in web interface** (v3) with grouped, sortable controls
- **Home Assistant API** integration with encrypted connection
- **Heater + External Fan** relay control with interlock
- **Freeze Recovery** mode — pauses cooling when fins ≤ 32 °F until fins warm above recovery threshold
- **Manual Deadband** switch — forces heater and fans off for scheduled/manual override
- **Runtime-configurable** target temperature, hysteresis range, and freeze-recovery margin
- **Status LED** (the XIAO's user LED): on while running, blinking when the Power Switch is off
- **Alert sounds** on the expansion board's buzzer: freeze recovery starting, a temperature probe with no reading; **Alert Sounds** switch to mute, **Test Alert Sound** button
- **Board button**: short press wakes the display and shows the next page; hold 3 s to toggle the Power Switch
- **Safe boot** — relays disabled on boot if room sensor reads NaN
- **Encrypted OTA updates** and a password-protected web UI

## Hardware

| Component | Details |
|---|---|
| Microcontroller | Seeed Studio XIAO ESP32-C6 (built-in antenna) |
| Carrier | Seeed Studio Expansion Board Base for XIAO: SSD1306 OLED 128×64, PCF8563 RTC, passive buzzer, user button |
| Temperature Sensors | DS18B20 Dallas 1-Wire × 3 (Room, Fins, Outside), 4.7 kΩ pull-up to 3.3 V |
| Relay Board | 2-Channel GPIO relay (Heater AC + External Fans) |
| AC Sensor Bias Resistors | 2× 10Ω 5W Axial Ceramic Cement resistors wired in parallel (5Ω / 5W combined), powered by 5V DC, switched by the Heater (AC) Relay |

## Wiring

| Signal | XIAO pin | GPIO | Where on the expansion board |
|---|---|---|---|
| 1-Wire Bus (DS18B20) | D0 | GPIO0 | Grove A0/D0 port |
| Heater (AC) Relay | D6 | GPIO16 | Grove UART port |
| External Fans Relay | D7 | GPIO17 | Grove UART port |
| User button | D1 | GPIO1 | on board |
| Buzzer | D3 (A3) | GPIO21 | on board |
| I2C SDA / SCL (OLED, RTC) | D4 / D5 | GPIO22 / GPIO23 | on board |
| Status LED | — | GPIO15 | on the XIAO |

Fit a CR1220 coin cell in the expansion board so the RTC keeps time through power cuts.

## Getting Started

1. Copy `cooler-monitor.yaml` into your ESPHome config folder (`/config/esphome/` on Home Assistant), and the shared files from [esphome-common](https://github.com/jcamm3/esphome-common) into its `common/` folder (once per Home Assistant). Fonts are downloaded from Google Fonts when it compiles.
2. Add the keys from [`secrets.example.yaml`](secrets.example.yaml) to that Home Assistant's `secrets.yaml`.
3. Install from the ESPHome dashboard (USB the first time, then over the air).

   **Upgrading from the ESP32-C3 build (1.x):** the XIAO is a new board, so flash it over USB and adopt it in Home Assistant as a new device. Its entities come back with the same names; remove the old Cooler Monitor device, which stays unavailable.
4. Open `http://<device-ip>` (digest login with `web_user` / `web_pass`) or adopt the device in Home Assistant. If Wi-Fi fails, the device starts a fallback hotspot named **Cooler Fallback Hotspot**.
5. Update the DS18B20 addresses in `cooler-monitor.yaml` to match your sensors (see **Sensor Addresses**).

## Control Logic

The main interval (5 s) evaluates these conditions in order:

1. **Power off** → all relays off, all state flags cleared.
2. **Manual Deadband active** → heater and fans forced off regardless of temperature.
3. **Fins ≤ 32 °F and recovery not already running** → trigger Freeze Recovery script (heater + fans off for 60 s, then wait until fins > `32 + margin` before resuming normal control).
4. **External cooling available** (`outside ≤ room − 20 °F`) and room above upper threshold → fans on, heater off.
5. **Deadband active** and room ≥ upper threshold and fans not running → exit deadband, turn heater on.
6. **Room above target** (no deadband, no freeze recovery, fans not running) → heater on.
7. **Room at or below lower threshold** → heater off, enter deadband.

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
| 2 | Currently Running (AC / FANS / DEADBAND / FREEZE / OFF / MANUAL DB) |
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
