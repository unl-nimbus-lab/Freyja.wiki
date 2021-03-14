@TODO: incomplete!

#### Mode switch on RC
Verify that autopilot is configured to enter/exit "computer" mode. Instructions are here in [Autopilot Configuration](https://github.com/unl-nimbus-lab/Freyja/wiki/Autopilot-Tuning,-Firmware).
- On MP/QGC, associate this flight mode (mode:25) to a stick position.   
   Hints and checks:
   - Use a familiar stick position ("all the way up") to select this mode.
   - If drop-down option not available, search for `FLT_MODE_N` parameter manually and edit.

#### Serial/Telem configurations
Verify SR parameters are set correctly. Instructions are here in [Autopilot Configuration](https://github.com/unl-nimbus-lab/Freyja/wiki/Autopilot-Tuning,-Firmware).
> **A note on using QGC with telemetry radios.**   
Apparently, QGC automatically reconfigures the data rates for the currently connected port. So, if your radio is connected to `SR2`, and you use the computer-side radio over QGC, it can/will change your `SR2_` params. The recommendation is to use usb cable to set `SR2` params, and use the radio only for Freyja comms. This behaviour may or may not be a bug that may or may not have been fixed.

#### Arming, Idling, and Flying: differences
- safety button
- arming motors: throttle stick action or `mavcmd`
- idling state
- flying state ("some thrust")