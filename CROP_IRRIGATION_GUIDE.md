> Updated continuous-ON control: see `START_HOLD_ON_OFF.txt`. Manual ON is held with signed lease renewals, up to 2 minutes; OFF stops immediately.

**LATEST SIMPLE MODE:** See `START_SIMPLE_50.txt` first. Below 50% requests a bounded pulse; 50% or above stays OFF. Dry/wet learning is optional only for a supervised model; motor signing, arming, fresh sensor checks and hardware cutoff remain required.

# Crop irrigation

Real crop-aware control now uses live (not demo) data. See **LIVE_PUMP_SETUP.md** for accurate control prerequisites, 2-second manual test procedure, float switch, signed MQTT commands and safe calibration. There is no virtual demo pump mode on the webpage.
