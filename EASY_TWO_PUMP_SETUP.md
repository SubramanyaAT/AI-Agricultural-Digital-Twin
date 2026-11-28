**LATEST SIMPLE MODE:** See `START_SIMPLE_50.txt` first. Below 50% requests a bounded pulse; 50% or above stays OFF. Dry/wet learning is optional only for a supervised model; motor signing, arming, fresh sensor checks and hardware cutoff remain required.

# AgriTwin — two real 5V pumps, easy attended setup

This is **real relay control** of two 5V pumps. It is for **a person who is present with a tabletop model**. Do not leave it running while you are away. A real large agricultural field requires water-level hardware, authenticated broker access, and verified crop targets.

## What you asked for

- Farmer selects **Maize/Ginger/Tomato/Beans/Groundnut/Chilli** separately for Zone A and B.
- When that zone's *usable* moisture percentage is **below the selected crop's START threshold**, request **short Pump 1 / Pump 2 pulses**.
- Continue those short pulses after cool-down while the soil is below the **TARGET**; stop when the target is reached.
- Temperature can raise the trigger a little when hot but will **not** water already-wet soil.
- **Only one pump runs at a time.** All starts time out independently on ESP32. Both physical pump states update the Three.js Digital Twin.
- The website shows live moisture, crop targets, temperature, and real pump status **without "uncalibrated" labels or prototype dimensions**.

## Why your latest readings correctly keep the pumps OFF

- Zone A `raw 1752`, moisture **72.4%**: greater than example **Maize target 52%**.
- Zone B `raw 1327`, moisture **91.4%**: greater than example **Ginger target 62%**.
- When dry soil produces **4095**, that is a *saturated ADC value*; it could also mean missing/disconnected analog input. The firmware therefore cannot safely call it "dry" and automatically switch the pump ON. This is a physical sensor signal problem, not a website setting.

## Simple solution to the dry-sensor ADC limit

ESP32 Classic ADC at `ADC_11db` can measure approximately **0.15–3.1 V**. Your earlier dry reading was saturated near this range. If your sensor AO is at most 5V, a simple equal-resistor voltage divider can bring the signal into range:

**Turn OFF ESP32 power before rewiring.** For **each** resistive sensor:

```text
Sensor AO ----[ 10 kΩ ]----+---- ESP32 GPIO34  (Zone A)
                           |
                         [ 10 kΩ ]
                           |
ESP32 GND -----------------+---- Sensor GND
```

Repeat using **GPIO35** for Zone B. Keep VCC per your sensor module's specification (commonly 3.3 V where supported), and join grounds. Only AO uses this divider. A 3.3V sensor AO becomes approximately 1.65V at the ADC; a 5V AO becomes 2.5V. **Never connect a 5V sensor AO directly to ESP32 GPIO**. Check power, pins, and component ratings before switching it on. Do not immerse the electronics or connector.

When the probe is physically removed or disconnected, the divider's resistor to GND tends to pull the ADC low, which the firmware also marks invalid. A disconnected *probe* may still produce a high AO on the sensor board; the divider alone cannot catch every failure.

If the dry-soil value remains stuck at 4095 after wiring, STOP; do not treat 4095 as dry in software.

## Teach your sensors DRY and WET once (no website calibration page)

The new firmware can automatically **remember** its sensor endpoints in ESP32 flash:

1. With both probes in **dry soil** and ESP32 Serial Monitor at **115200**, verify both raw values are **strictly between 5 and 4090**. Type `D` in the Serial Monitor input and press Enter. It prints `DRY learned`.
2. Put both probes in **moist soil, well wetted but not submerged electronics**. Type `W` and press Enter. It prints `WET learned` and `Both sensors READY` if their values differ enough.
3. Move back to dry and wet soil; observe % changing from low to high. The website will show the normal percentage, not a calibration warning. Re-do `D` and `W` any time you change sensor wiring or probes.

If D or W fails, the Serial Monitor says why. In particular, **4095 is rejected** so disconnection cannot silently become 0%.

## Pump wiring and power check

- ESP32 GPIO27 → relay input **IN1**, Pump 1 (Zone A). ESP32 GPIO25 → **IN2**, Pump 2 (Zone B).
- Confirm your exact 2-channel relay board supports **3.3V ESP32 input signals** and its required relay-coil supply. Never connect a relay's 5V output to an ESP32 GPIO.
- Use a **separate correctly rated 5V motor supply** with enough starting current. For each relay: motor supply + to **COM**, **NO** to its pump +, pump - back to motor supply -. Read actual COM/NO terminal markings; don't infer order from photos. Size relay contact ratings for DC motor inrush and provide suitable transient protection.
- **Power OFF the motor supply while confirming relay polarity and ESP32 boot/reset OFF behavior.** Maintain a physical power cutoff.
- No ARM input is needed on GPIO14 for this supervised version. Keep an accessible pump-power disconnect. **Keep the pump reservoirs filled** and disconnect power if anything unexpected happens.

## Set up private commands once (no MQTT username/password required for attended local prototype)

From PowerShell in the extracted project folder run:

```powershell
powershell -ExecutionPolicy Bypass -File .\SETUP_MODEL_KEY.ps1
```

This creates a private random key, installs it into `firmware/AgriTwin_Live_2Pump.ino`, and saves a matching private backend key under your Windows user profile (outside the website folder). Do not share the modified sketch or secret.

Open the sketch and verify Wi-Fi and broker IP. The provided sketch already enables signed attended pump requests; the external switch, matching key, and soil checks still prevent unintended operation. **Only after the relay hardware check with pump power disconnected**, upload the sketch. Test that opening the external switch immediately turns OFF the relay and a reboot leaves both OFF. The backend cannot operate a relay with these firmware flags disabled.

## Start and operate

1. Install once with `INSTALL_WINDOWS.bat`.
2. Start your local Mosquitto broker on 1883. The current broker address used by the sketch is `10.186.10.36`; update it with `ipconfig` if your laptop IP changed.
3. Double-click **`START_ATTENDED_MODEL.bat`**. Answer `Y` only when physically present and water cups are filled. The launcher starts FastAPI and React and reads your secret automatically.
4. Go to <http://localhost:5173>, log in: **farmer / farmer@123**.
5. Select crops. Open Irrigation. Use **separate Pump 1 / Pump 2 manual 2-second starts** for a supervised motor test, then use the **Automatic irrigation (attended model)** switch.
6. With soil wet (for example, 72% or 91%), pumps should remain OFF. With trustworthy dry-soil percentages below each crop's threshold, that zone's pump should start briefly and repeat after a cool-down until moisture reaches the target. **The firmware allows a maximum of six automatic pulses total per ESP32 boot**, then locks until inspected/restarted. STOP BOTH or disconnect pump power immediately.

**Important:** This is supervised small-pump automation, **not safe unattended farm irrigation**. It has no actual water-flow feedback, and without a reservoir float switch it cannot detect an empty cup. Keep it on a **private isolated LAN only**, with no MQTT port forwarding; MQTT HMAC protects ON messages but does not encrypt traffic. For a public/production deployment, add broker authentication/TLS, water-level protection and real soil/field calibration.

## Troubleshooting

- If login works but pumps do not start: read `dashboard.control_note` under Irrigation; it gives the blocking condition (ESP32 offline, secret missing, sensor invalid, controller unpaired, etc.).
- If wet sensor gives 72%/91%, **the pumps should be OFF**, by design.
- If dry sensor still says 4095/FAULT, fix the analog signal with the divider and DRY/WET learning. Do not change the firmware to treat 4095 as zero moisture.
- If the website shows ONLINE but relays stay off, check that the **firmware was newly uploaded**, both `ENABLE_...` flags are true, the physical external switch is closed, and the backend was started through `START_ATTENDED_MODEL.bat`.
- If a button says `PENDING`, it is only a request. A signed ESP32 ACK reports the commanded relay output; actual water flow must be checked visually.
