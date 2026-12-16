# Cooler Monitor: how to use it

Keeps a cold storage room at its target temperature with an AC unit and outside-air fans, using two temperature probes (Room, and Fins on the AC) and an SHT30 temperature and humidity probe in the outside air.

This guide covers everyday use and fixing problems. For the parts list, wiring and first install, see the [README](../README.md).

![Web page](web-ui.png)

## Open the web page

1. Find the device's address: in Home Assistant open the device's page (**Settings → Devices & services → ESPHome**) and look at **IP Address** under Diagnostics.
2. Open `http://<IP address>` in a browser on the same network.
3. Log in with the web user name and password (`web_user` / `web_pass` in Home Assistant's `secrets.yaml`).

The top card shows the device's main readings in large tiles with short live charts. Below it, one card per group (Measurements, Alerts, Controls, Settings, Device, Diagnostics and any of the device's own groups), then **Firmware update** and **Log**, which open when you click their titles.

- The dot next to the name in the header is **green** while the page is receiving live updates and **red** when the connection drops. It reconnects by itself; reload the page if it stays red.
- Everything on the page is also on the device's page in Home Assistant, with history, so you can use either.
- If the device can't join Wi-Fi it starts its own hotspot, **Cooler Fallback Hotspot**. Connect to it with a phone, and a page opens (or browse to `http://192.168.4.1`) where you can pick the Wi-Fi network and enter its password.

## What's on the page

| Card | What it shows |
|---|---|
| Top card | **Room Status** (Above Target, Ok, Below Target), the Room, Fins and Outside temperatures and **Outside Humidity** |
| **Measurements** | **Currently Running** (AC, Fans, Deadband, Freeze Recovery, Sensor Fault, Off…) and **Freeze Recovery** |
| **Alerts** | Sensor Fault, Relay Fault, Room Too Warm, Room Too Cold, AC Not Cooling |
| **Controls** | Power Switch, Heater (AC), External Fans, Spare 1, Spare 2, Manual Deadband and the Thermostat |
| **Settings** | Target Temperature, Hysteresis Range, Freeze Recovery Margin and the alert limits |
| **Device** | Board Button, Onboard LED, OLED Display, Alert Sounds, Restart, Safe Mode, Test Alert Sound, Relay Click Test, Play All Alert Sounds, Show All Display Pages |
| **Diagnostics** | Status, Uptime, WiFi Signal, Internal Temperature, IP Address, Version, Reset Reason, AC Rest Remaining, Log Level |

## Everyday use

**Set the temperature.** Change **Target Temperature** in Settings, or the setpoint on the Thermostat card in Home Assistant. The device cools when the room rises above the target and stops when it falls below it, within **Hysteresis Range** (default 0.5 °F) either side.

**How it cools.** When outside air is at least 20 °F colder than the room, it runs the **External Fans** instead of the AC; they keep running while outside stays at least 15 °F colder. Otherwise it runs the AC (**Heater (AC)** is the relay that powers the bias resistors on the AC's own sensor, so the AC keeps cooling). The AC always runs at least 2 minutes and rests at least 3 minutes between runs, also after a restart or power cut.

**Hold everything off for a while.** Turn on **Manual Deadband**: the AC and fans stay off until you turn it off.

**Is the AC really cooling?** **AC Discharge Temperature** is the air coming out of the AC, and **AC Temperature Drop** is how much colder that air is than the room, shown only while the AC runs. Note the drop your AC gives when it's working well; if it shrinks over time, clean the filter and check for ice before it gets bad enough to trip AC Not Cooling.

**Spare 1 and Spare 2** are the relay board's other two relays. Switch them by hand; nothing on the device changes them, and they keep their setting through restarts.

**The OLED** cycles through 8 pages every 10 seconds (clock, what's running, target, the three temperatures, hysteresis, freeze margin). A short press of the board button wakes it and shows the next page. **OLED Display** turns it off.

**Thermostat in Home Assistant.** Cool turns the Power Switch on, Off turns it off; the setpoint is Target Temperature. It shows Cooling (AC), Fan (outside-air fans), Idle or Off.

## Power Switch

The **Power Switch** is the first row of **Controls**. It pauses the device without unplugging it, and it remembers its setting through restarts and power cuts. Readings keep updating while it is off, so Home Assistant's history has no gaps.

With the Power Switch **off**, the device is in bench mode:

- The AC and fans turn off once, then all automatic control stops: no control loop, alerts, freeze guard or AC rest countdown.
- You can switch every relay by hand, and **Relay Click Test** runs.
- Only the interlock stays (the AC and fans are never on together). **Disconnect the AC before switching it by hand**: nothing stops it short-cycling.
- The OLED goes off and the LED blinks.

Turning it back **on** turns the AC and fans off and hands them back to the control loop, which waits out the AC's 3-minute rest from your last change. Holding the board button for 3 s, or setting the Thermostat to Off, also toggles it.

## Alerts

Each alert is an on/off sensor in the **Alerts** card that Home Assistant can notify on. The buzzer sounds when an alert turns on, unless **Alert Sounds** is off. **Test Alert Sound** plays one beep.

| Alert | Turns on when | What to do |
|---|---|---|
| **Room Too Warm** | The room is above Target + **Too Warm Margin** (default 5 °F) for 30 minutes | Check the door is shut and the AC is running. |
| **Room Too Cold** | The room is below **Too Cold Limit** (default 32 °F) for 10 minutes | Produce can freeze. Check the AC or heater isn't stuck on, and the setpoint. |
| **AC Not Cooling** | The AC has been on 15 minutes but the fins aren't at least 5 °F colder than the room | Check AC power, ice on the fins, and the bias resistors. |
| **Sensor Fault** | The Room or Fins probe has no reading for 30 s | See Troubleshooting. The AC and fans are held off meanwhile. |
| **Relay Fault** | The relay board hasn't answered for 15 s | Check the relay board's power and I2C lead. The relays stay where they were until it answers. |

Room Too Warm, Room Too Cold and AC Not Cooling stay off while the Power Switch is off, and during a Sensor Fault.

## Settings

| Setting | Default | Range | Meaning |
|---|---|---|---|
| Target Temperature | 34 °F | 34–121 °F | Room temperature to hold |
| Hysteresis Range | 0.5 °F | 0–2 °F | How far above and below target before it starts or stops |
| Freeze Recovery Margin | 4 °F | 0–4 °F | After a freeze stop, the fins must warm to 32 °F + this before cooling resumes |
| Too Warm Margin | 5 °F | 2–20 °F | Room Too Warm limit, above target |
| Too Cold Limit | 32 °F | 25–40 °F | Room Too Cold limit |

## Testing on the bench

Turn the **Power Switch** off first (see above), and disconnect the loads. Then, in **Device**: **Relay Click Test** clicks Heater (AC), External Fans, Spare 1 and Spare 2 in turn, 2 s each. **Play All Alert Sounds** plays every buzzer pattern. **Show All Display Pages** steps through the OLED pages. **AC Rest Remaining** in Diagnostics counts down until the AC may start again.

## Device and Diagnostics

- **Restart** reboots the device. Settings are kept.
- **Safe Mode** reboots into a minimal mode that only keeps Wi-Fi and updates running. Use it when the device keeps restarting or is too busy to take an update, then install the firmware again from Home Assistant.
- **Board Button**, **Onboard LED**, **OLED Display** and **Alert Sounds** are the board's own button, LED, screen and buzzer mute.
- **Diagnostics** shows **Status** (connected to Home Assistant), **Uptime** since the last restart, **WiFi Signal**, the board's **Internal Temperature**, **IP Address** and the firmware **Version**.
- **Log Level** in Diagnostics sets how much the **Log** card (and the ESPHome dashboard's Logs) shows: INFO after every restart. Raise it to DEBUG while you chase a problem; it goes back to INFO at the next restart. It shows only the levels built into the firmware, so to see every sensor reading, that version needs logging set to VERBOSE in its YAML.

## Updating the firmware

Install new versions from the ESPHome dashboard in Home Assistant (**Install → Wirelessly**). The **Firmware update** card on the web page can also take a `.bin` file built for this device.

If a new version doesn't start properly, the board goes back to the version it was running before (rollback), and **Version** in Diagnostics still shows the old number. Check the Version after every install. After an install, **Reset Reason** in Diagnostics shows why the board last restarted: an update shows a reboot request from OTA, a power cut shows a power-on event.

## Troubleshooting

| Problem | What to do |
|---|---|
| **Sensor Fault** is on, and Currently Running shows Sensor Fault | The Room or Fins probe has given no reading for 30 s. The AC and fans are held off until it reads again. Check the probe plugs and wiring. If the Log shows **1-wire bus is held low**, the data wire is shorted to ground, a probe is wired backwards (it feels warm; unplug it straight away) or the 4.7 kΩ resistor goes to GND instead of 3.3 V. Unplug the probes and add them back one at a time to find the bad one. |
| Room and Fins read exactly 32.0 °F and never move | Same cause as "held low": the bus is stuck and the reads come back as zero. Treat it as a wiring fault, as above. |
| **Outside Temperature** or **Outside Humidity** shows a dash | The SHT30 isn't answering on I2C. Check its four wires, that VCC is on 3.3 V, and that the cable hasn't been extended. The fans won't start without an Outside reading; the AC still runs. |
| A temperature shows a dash but the others are fine | That probe's address in the YAML doesn't match the probe. The Log lists every probe found on the bus at start-up; put the right address in the YAML and install again. |
| **Freeze Recovery** is on and nothing runs | The fins reached 32 °F, so cooling stops for at least a minute and until the fins warm to 32 °F + **Freeze Recovery Margin**. This is normal after long AC runs; if it happens often, check the AC unit and the airflow over the fins. |
| The room stays warm and **AC Not Cooling** is on | The AC has been on for 15 minutes and the fins are not at least 5 °F colder than the room. Check the AC has power, isn't iced over, and that the bias resistors are still against its sensor. |
| The AC won't start when you switch it on | The AC must rest 3 minutes between runs, including after a restart. Wait, or see the AC rest notes above. |
| Fans and AC never run together | That's by design: the two relays are interlocked. |
| **Relay Fault** is on | The relay board stopped answering on I2C. Check its 4-pin lead and power. If it lost power and comes back, the device puts all four relays back as they should be. |
| A relay's LED lights but the relay doesn't click | The relay board isn't getting a steady 5 V. Measure VCC at the board with a relay on: it should stay at 4.75 V or more. Feed it from its own 5 V supply (1 A or more) with GND tied to the XIAO's GND. |
| **AC Temperature Drop** is small or near 0 while the AC runs | The AC is moving air but not cooling it: dirty filter, ice on the coil, or a refrigerant problem. If the drop is fine but the room still warms, check the door and the AC's size for the room. |
| Heater (AC) turns itself straight back off when you switch it on | The AC rest guard: the AC rested less than 3 minutes. The Log says how long it has rested. Wait, or turn the Power Switch off for bench work. |
| The web page won't open | Check the device has power and that you're on the same network. In Home Assistant, **Status** off means it's offline. If it can't reach Wi-Fi it starts its fallback hotspot (see [Open the web page](#open-the-web-page)). |
| The page loads but values don't change, or the dot is red | The device takes only a few page connections at a time. Close other tabs showing it and reload. |
| **WiFi Signal** is below about −75 dBm, or the device drops off now and then | Move the device or its antenna, or bring the access point closer. |
| The device keeps restarting | Open the **Log** card (or **Logs** in the ESPHome dashboard) and look for the last lines before the restart. Press **Safe Mode**, then install the firmware again. |
| After an install, **Version** still shows the old number | The new firmware didn't start and the board rolled back. Look at the install log in the ESPHome dashboard, and tell whoever maintains the YAML. |
| A reading shows a dash (–) | The device has no value for it yet (just restarted, or the sensor isn't answering). Wait a minute; if it stays, see the sensor rows above. |
