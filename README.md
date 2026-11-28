> Updated continuous-ON control: see `START_HOLD_ON_OFF.txt`. Manual ON is held with signed lease renewals, up to 2 minutes; OFF stops immediately.

SIMPLE 50% MODE: See START_SIMPLE_50.txt. The irrigation page has no six-step checklist.

# AgriTwin — Live Farm Digital Twin and Two Real 5V Pumps

Integrated update of your uploaded React/Three.js + FastAPI/MQTT project.
Preserves the farmer login, 3D farm, crop selection, live sensors, current
weather, language selection, history, and next-year crop rotation advice.

**Read [EASY_TWO_PUMP_SETUP.md](EASY_TWO_PUMP_SETUP.md) first.**

- Website: http://localhost:5173
- API: http://127.0.0.1:8001/api/health
- Farmer login: `farmer` / `farmer@123` (LOCAL TEST ONLY)
- Firmware: `firmware/AgriTwin_Live_2Pump.ino`
- `INSTALL_WINDOWS.bat` — install Python and React dependencies.
- `SETUP_MODEL_KEY.ps1` — create a matching private command key for backend and ESP32.
- `START_ATTENDED_MODEL.bat` — starts the attended real-pump model.
- `START_AGRITWIN.bat` — monitoring mode without attended AUTO.

## How it behaves

A selected crop gives each zone a start threshold and stop target.
Temperature changes the start threshold slightly when it is hot, but never
forces watering of an already-wet zone. Real 5V pumps are commanded for at most
2-second bursts, one at a time, with 35-second rest between commands, a device
3-second safety cap and **six AUTO starts per ESP32 boot**. The website never
shows a simulated pump state as a real pump state.

The human-facing interface has no `uncalibrated` warnings or model dimension
label. The firmware still rejects raw ADC rails (4095/0), stale readings,
unauthenticated starts, disarmed states and excessive automatic starts.

### Why your dry sensor needs one simple hardware fix

The user's dry/damp value 4095 is **ADC saturation**. Use an appropriately rated
analog divider and teach the sensor DRY/WET through Serial Monitor; otherwise
physical AUTO correctly refuses to treat the input as reliably dry. Detailed
wiring and the exact setup sequence are in EASY_TWO_PUMP_SETUP.md.

### Verification status

Python backend regression tests and JS/JSX syntax checks were run during
packaging. A full Vite build could not run because npm dependencies were not
cached in this environment. ESP32 compile and real motor operation need to be
checked on your specific Windows ESP32 board and hardware.


## November 15 update: clear live irrigation and field overview

- A clear **field-health snapshot** appears on Overview. Its score is indicative,
  based only on available moisture and air-temperature readings; it is not a soil laboratory result.
- The irrigation page clearly shows whether each crop needs water, has reached its
  target, or lacks valid data. It also displays a short checklist explaining why
  the real motor cannot yet accept ON requests.
- The page retains independent Pump 1 and Pump 2 controls and real MQTT/ESP32 state,
  with no virtual demo irrigation mode. The sensor-driven AUTO controller is present
  and starts short physical pulses only after the operator arms and pairs the device.
- The next-year advisor considers up to three saved crop-history entries per zone and
  the farmer-selected soil type. It is a rule-based planning aid, not a forecast.
- The sketch fixes the Arduino `PendingCriticalEvent` declaration-order error by
  placing its structure and explicit function prototypes before the first function.

**When the screenshot reads 100% or 95.9% moisture, both pumps should be OFF.**
A 4095 ADC rail cannot be used as proof of dry soil. The first physical test
is a supervised, signed 2-second MANUAL pulse with pump supply and relay
wiring verified; do not try to force automatic watering from an invalid signal.
