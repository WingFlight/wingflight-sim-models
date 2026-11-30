# SITL EDF Jet Model (`wingflight_edf_jet`)

> Moved from the private `wingflight-sitl-hitl` repo, whose tooling the commands below use: the launcher (`sitl/launch.ps1`), the JSBSim bridge (`sitl/jsbsim_bridge.py`) and `tests/physics_validation.py`. There, this repository is checked out as `models/`.

A generic 90 mm EDF sport jet with a 2D (pitch and yaw) thrust-vectoring
nozzle, on 6S electric power. It isn't a model of any particular kit — it is a
physically consistent baseline built from typical geometry, with every tunable
in one file.

It exists to exercise **Wingflight's thrust-vector subsystem**
(`FEATURE_THRUST_VECTOR`), which ships in the firmware with an independent PID
loop, six switchable profiles, its own attitude hold and blackbox logging — all
off by default. This is the first airframe in the repo that can fly it.

| File | Content |
|---|---|
| [jsbsim/aircraft/wingflight_edf_jet/wingflight_edf_jet.xml](../jsbsim/aircraft/wingflight_edf_jet/wingflight_edf_jet.xml) | Geometry, mass, gear, flight controls, vectoring, aerodynamics |
| [Engines/bldc_6s_1500kv.xml](../jsbsim/aircraft/wingflight_edf_jet/Engines/bldc_6s_1500kv.xml) | Brushless motor (JSBSim `brushless_dc_motor`) |
| [Engines/edf_90mm_12blade.xml](../jsbsim/aircraft/wingflight_edf_jet/Engines/edf_90mm_12blade.xml) | 90 mm ducted fan tables |
| [presets/edf_jet_tvc.txt](../presets/edf_jet_tvc.txt) | FC config: feature, mixer rules, switches, TV gains |
| [flightgear/Aircraft/EDFJetRC](../flightgear/Aircraft/EDFJetRC) | FlightGear visual: FGAddon's MiG-15bis at RC scale |

## Using it

```powershell
# First time: fresh eeprom (see below), apply the FC preset, then fly
.\sitl\launch.ps1 -Aircraft wingflight_edf_jet -FreshEeprom `
    -Preset models\presets\edf_jet_tvc.txt `
    -Joystick -FlightGear -FgfsPath "C:\Program Files\FlightGear 2024.1\bin\fgfs.exe" -StopOnExit

# Afterwards the config is in work\run\eeprom.bin, so neither is needed again
.\sitl\launch.ps1 -Aircraft wingflight_edf_jet -Joystick -StopOnExit
```

`-FreshEeprom` is needed exactly once, after the SITL target gained its extra
servo outputs (see [Servo outputs](#servo-outputs-the-bug-that-kept-the-nozzle-still)).
The servo count is saved config, so an `eeprom.bin` written by an older
four-servo build still has only four even once SITL provides eight. The old
file is kept as `eeprom.bin.bak`. The bridge says so plainly if you skip it:

```
[jsbsim-bridge] WARNING: this aircraft has a thrust-vectoring nozzle on S5/S6, but
                SITL is sending 0 us there - it has fewer than 6 servo outputs, so
                the nozzle can never move.
```

The preset can also be applied on its own, to a SITL that is already running:

```powershell
work\venv\Scripts\python.exe sitl\apply_preset.py models\presets\edf_jet_tvc.txt
work\venv\Scripts\python.exe sitl\apply_preset.py --dry-run models\presets\edf_jet_tvc.txt
```

It ends in `save`, which reboots the FC — and SITL exits rather than restarting
itself, so launch it again. `-Preset` does that cycle for you.

The aircraft starts **on the ground** at the threshold of KSFO runway 28R,
pointing down the runway, fan idle. Arm and take off.
- **Airborne start:** `-Start air` (300 ft MSL at 70 kts, about 87 m above the
  runway at roughly 36 m/s).
- **Switches:** AUX1 high engages thrust vectoring (`BOXTHRUSTVECTOR`), AUX2
  the nozzle's own attitude hold (`BOXTVHOLD`). Bind them with
  `sitl\joystick_rc.py --channels 6` or more. Arming is left to your own setup
  — see joystick RC input (`docs/joystick-rc.md` in wingflight-sitl-hitl).

## What makes it different from the 3D model

**There is no prop wash.** An EDF exhausts through the nozzle and never blows
over a control surface, so every surface sees plain free-stream dynamic
pressure. Near zero airspeed the elevator, ailerons and rudder do *nothing* —
measured as exactly 0.00 Nm — and the vectored nozzle is the only control the
aircraft has. That is the point: it makes the thrust-vector loop the thing
under test rather than a refinement on top of surfaces that already work.

**Nozzle authority follows thrust, not airspeed.** The elevator's authority
grows with V²; the nozzle's is flat with speed and proportional to thrust. They
cross over around 16 m/s in pitch and 26 m/s in yaw. Below that the nozzle is
the strongest control by a wide margin; above it, the elevator is. Those are
two very different plants for one PID loop to cover, which is precisely why the
firmware gives the nozzle its own.

**The fan has lag.** Spool-up puts about half a second of delay into the
strongest pitch actuator the aircraft has, and a throttle chop leaves the fan
coasting for about as long again.

## Baseline numbers

| | Value | Basis |
|---|---|---|
| Span / wing area / MAC | 1.15 m / 0.33 m² / 0.30 m | AR 4.0, typical for a 90 mm sport jet |
| Length | 1.50 m | Avanti-like proportions |
| Flying weight | 3.2 kg incl. 6S pack | |
| Inertia Ixx / Iyy / Izz | 0.070 / 0.250 / 0.300 kg·m² | mass in a long fuselage, not along the span |
| Tail | H 0.070 m², V 0.048 m², arm 0.62 m | tail volume V_H 0.44 |
| CG / static margin | 25 % MAC / 7 % | low enough that vectoring matters |
| Throws | aileron ±20°, elevator ±28°, rudder ±25° | jet rates, full stick means full throw |
| Nozzle | ±15° pitch and yaw, 0.73 m behind the CG | typical RC vectoring-nozzle travel |
| Servo speed | surfaces ~0.1 s/60° (12 norm/s), vanes 8 norm/s | a nozzle ring is heavier than an elevator horn |
| Motor | Kv 1500, 25.2 V (full 6S), 0.035 Ω effective loop resistance, I₀ 2 A | |
| ESC | 110 A limit, no regenerative braking | sets spool-up and spool-down |
| Pack | 6S 5000 mAh, voltage follows the charge used | `-BatteryMah` / `-NoBattery` |
| Fan | 90 mm 12-blade, CT₀ 1.70, CP₀ 1.70, zero thrust at J 1.80 | 4.2 kg static, FoM 0.74, 89 m/s pitch speed |

### Why the fan coefficients look enormous

CT₀ 1.70 next to the 3D model's 0.085 is not a typo. They are the same
non-dimensional quantities — `T = CT ρ n² D⁴` — but a duct, twelve blades and a
pitch/diameter ratio near 1.8 push far more thrust through a far smaller disc.
The derivation is in the engine file: 4.21 kg at 33 000 rpm over a 90 mm disc
is 72.8 m/s of exhaust and a figure of merit of 0.74, which is where real EDFs
sit.

### The ESC current window

JSBSim's `brushless_dc_motor` passes whatever current the voltage difference
asks for, in both directions. Without bounds this fan spools idle-to-full in
0.17 s on 650 A and brakes back down in 0.06 s on 560 A of regeneration — a fan
with no lag at all, which would hide the behaviour the airframe exists to test.
The model's `Throttle` FCS channel adds what a real ESC does:

- **Upper bound, 110 A:** `throttle ≤ (Imax·R + rpm/Kv) / maxvolts`. At full rpm
  that bound is 1.03, so it only ever clips the transient, never steady-state
  thrust. *This*, not rotor inertia, sets spool-up time.
- **Lower bound, no regen:** `throttle ≥ rpm / (Kv·maxvolts)`. Chopping the
  throttle leaves the fan coasting against its own drag.

### Fan torque and the stator

JSBSim applies the fan's full reaction torque to the airframe (−0.56 Nm at full
throttle, which alone is −460 °/s² against Ixx 0.07) because its propeller model
has no stator. A ducted fan has one right behind the rotor, and it puts most of
that torque back into the duct. `Cl_fan_stator` cancels 80 % of it, leaving
about 0.11 Nm — a noticeable left roll when the throttle is slammed open, which
is what these aircraft actually do.

## Validation

`tests/physics_validation.py` in wingflight-sitl-hitl flies these
through the bridge's own initial-condition, trim, battery and wind code.
Re-run it after changing the model, and update this table:

```powershell
work\venv\Scripts\python.exe tests\physics_validation.py --aircraft wingflight_edf_jet
work\venv\Scripts\python.exe tests\physics_validation.py --aircraft wingflight_edf_jet --only tvc-authority spool
```

Measured 2026-09-18, full pack unless noted:

| Check | Result | Typical real 90 mm 6S EDF jet |
|---|---|---|
| Static thrust, full throttle | 3.9 kg, 33 179 rpm, 88 A | 3.8–4.5 kg, 80–100 A |
| Level trim | 20 m/s: α 5.4°, 40 % · 35 m/s: α 1.8°, 66 %, 36 A · 50 m/s: α 0.9°, 95 %, 67 A | cruise ~35 m/s, top ~55 m/s |
| Hands off after trim, 5 s | Δh 0.0 m, φ 0.0° at all three speeds | |
| Roll rate, full aileron | 394 / 645 / 888 °/s at 15 / 25 / 35 m/s | 400–900 °/s |
| Spool, idle → 90 % rpm | 0.57 s, peak 110 A (ESC limited) | about half a second |
| Spool down, chop → 50 % rpm | 0.62 s (coasts, no regen braking) | | 
| **Nozzle vs surfaces, pitch** | 0 m/s: 0.0 / −7.2 · 10: −2.8 / −7.2 · 20: −11.1 / −7.0 · 30: −25.0 / −6.7 · 45: −56.2 / −5.9 Nm | crossover near 16 m/s |
| **Nozzle vs surfaces, yaw** | 0 m/s: 0.0 / −7.2 · 20: −4.4 / −7.0 · 45: −22.4 / −5.9 Nm | crossover near 26 m/s |
| Nozzle vs throttle at 20 m/s | 0 % → 0.0 Nm · 50 % → −1.8 · 100 % → −7.0 Nm | authority follows thrust |
| Surfaces at zero airspeed | elevator, rudder, aileron all exactly 0.00 Nm; nozzle −7.2 Nm | no prop wash |
| Sign agreement | elevator and nozzle both nose-down, rudder and nozzle both nose-left, aileron rolls right | S3/S5 and S4/S6 can share mixer weights |
| Departure: 15 % throttle, full up over 5 s | peak α 37°, rolls to 180° bank, ends at 16 m/s | a jet wing departs |
| Take-off, full throttle, 1 s | no swing (0.1°), 6.7 m/s, still rolling | an EDF has no P-factor or slipstream |
| Taxi at 25 %, 2 s | 0° with rudder centred, 42° with full rudder at 0.9 m/s | steerable nose wheel |
| Endurance, 35 m/s cruise (5000 mAh) | 80 % used after 8.2 min, empty after 10.2 min | 5–10 min |
| Wind off / light / moderate / strong, 20 m/s hands off | α varies up to 2.6 / 4.0 / 5.4 / 6.8°, pitch rate up to 0 / 5 / 11 / 17 °/s | gusts are random, so these vary per run |

The wind-tunnel rig behind the control-moment rows holds the airframe with
`forces/hold-down` and blows air over it with `atmosphere/wind-*-fps`.
Free-flight rate measurements are useless here: at 40 m/s the airframe pitches
far enough within one servo travel time that Cm_alpha and pitch damping swamp
the control moment, and at low speed full thrust accelerates it straight out of
the test point.

## Servo outputs: the bug that kept the nozzle still

The first version of this model flew with a nozzle that never moved, and the
cause was not in the model, the bridge or the thrust-vector loop - all three
were correct from the start. It was that **SITL only had four servo outputs.**

`src/main/target/SITL/target.c` builds a synthetic `timerHardware[]` table
because SITL has no real timer hardware, and it declared four `TIM_USE_SERVO`
channels. `servoInit()` sizes `servoCount` from that table, and
`refreshPwmPacket()` sends `0` for every slot at or above `servoCount`:

```c
const uint8_t servoCount = MIN(getServoCount(), (uint8_t)ARRAYLEN(pwmPkt.servo));
for (uint8_t i = 0; i < ARRAYLEN(pwmPkt.servo); i++) {
    pwmPkt.servo[i] = (i < servoCount) ? getServoOutput(i) : 0;
}
```

So the FC computed the mixer outputs for S5 and S6 perfectly and then dropped
them on the floor. Everything upstream measured healthy, which is what made it
slow to find: `FEATURE_THRUST_VECTOR` was on, `BOXTHRUSTVECTOR` was active in
`MSP_STATUS`, `tvPidGetOutput(PID_PITCH)` was 0.4067, and
`mixer.input[MIXER_IN_STABILIZED_TV_PITCH]` was 0.4067 - while `MSP_SERVO`
still read 1500 for S5. The break was entirely in the last step.

Nothing else on SITL used more than four servos, so nothing had noticed. It
would have bitten any airframe wanting flaps, a second aileron pair or a
steerable nose wheel on its own channel just as hard.

**The fix** (in `work/wingflight-firmware`, the firmware checkout, not this
repo): `SITL_TIMER_SERVO_COUNT` 4 -> 8 with four more table entries, and
`USABLE_TIMER_CHANNEL_COUNT` 8 -> 12 in `target.h`. Eight matches
`servo_packet.servo[8]` and `MAX_SUPPORTED_PWM_SERVOS`, so no other limit moves.

Because `servoConfig()->ioTags` is saved config, an existing `eeprom.bin` keeps
its four populated tags after the rebuild - hence `-FreshEeprom` once.

`setup-sitl.ps1` refuses to update a checkout with local changes (it warns
instead), so the edit is safe there, but the firmware will not pull again until
it is committed or upstreamed.

### Verified end to end

With the rebuilt SITL and a fresh eeprom, RC stick to nozzle:

| Input | S5 | S6 | Nozzle |
|---|---|---|---|
| full pitch, `BOXTHRUSTVECTOR` **off** | 1500 | 1500 | 0 deg - the switch gates it |
| full pitch, `BOXTHRUSTVECTOR` **on** | 1741 | 1500 | pitch deflects |
| full yaw, `BOXTHRUSTVECTOR` **on** | 1500 | 1000 | -13 deg and travelling (vane rate limit) |

and the elevator keeps working on S3 throughout, from the main PID loop.

## Tuning

Everything lives in `wingflight_edf_jet.xml`, the two engine files and the
preset:

- **Heavier or lighter airframe:** `emptywt`, and scale the inertias
  proportionally.
- **Different fan or pack:** `velocityconstant`, `maxvolts` (a *full* pack; also
  change `cells` in the bridge's aircraft profile), `coilresistance`. Pack size:
  `-BatteryMah`.
- **Spool feel:** the rotor `ixx` in the fan file, and the 110 A limit in the
  `Throttle` FCS channel. The current limit dominates.
- **Nozzle authority:** the ±0.262 rad range in the two TVC channels, and the
  thruster `<location>` — authority is thrust × sin(angle) × arm.
- **Where the nozzle stops mattering:** the crossover moves with the elevator
  and rudder control-power tables, not with the nozzle.
- **Torque roll on spool-up:** the −0.80 in `Cl_fan_stator`, towards −1.0 for a
  cleaner-behaved fan.
- **FC side:** `tv_*` settings in the preset. `tv_master_gain` is the quickest
  in-flight handle.

## FlightGear visual

FlightGear runs no physics here (`--fdm=null`); it draws what JSBSim streams
over native-FDM. `EDFJetRC` wraps FGAddon's MiG-15bis (GPL) scaled to 1.15 m
span. The MiG is a stand-in, picked because it is a common real 90 mm EDF
subject with a single centreline exhaust, and because its package is 47 MB
rather than the F-16's 450 MB.

The wrapper aligns on the **gear** — both wheels land exactly on the runway —
because that is the misalignment that reads as broken. A MiG-15 is about as
long as it is wide while this airframe is 1.15 m by 1.50 m, so scaling on span
draws a fuselage about 0.35 m too short: the rendered nose sits ~0.14 m aft and
the tailpipe ~0.20 m forward of where JSBSim has them. It is a stand-in for
judging attitude and position, not a scale drawing.

**The nozzle is not animated** — FlightGear's native-FDM packet has no channel
for it, so the nozzle moves in JSBSim and not on screen. The `noz=` field in the
bridge's status line is how you watch it.

### The `Chocks` error report, and why it is left alone

FlightGear logs one aircraft error on every `EDFJetRC` start:

```
code:  error-xml-model-load
       Could not find at least one of the following object for animation:'Chocks'
       location: work/flightgear-aircraft/MiG-15/Models/MiG-15bis.xml
```

It is an upstream typo, not a wrapper problem. `MiG-15bis.xml` hangs a `pick`
animation on an object called `Chocks`, but the object in
`Models/Equipment/chocks.ac` is called `chock` - singular, lower case. The
animation is a click handler for removing the wheel chocks, and it is the only
thing that breaks: nothing is drawn wrong and nothing is missing from the
model.

Nor are the chocks ever visible here. Their `select` animation is conditional
on `fdm/jsbsim/gear/wheel-chocks`, and with `--fdm=null` that property does not
exist, so the condition is false and the chocks are hidden whatever the pick
handler does.

It is left unpatched deliberately. The package is a GPL third-party download
into gitignored `work/`, and `Chocks` is not alone: a scan of the package finds
28 animation object-names that no `.ac` file defines, nearly all of them
cockpit instrument detail (`VA_Forepalte`, `RC_Foreplate`, `ST_BBesel`, ...).
Fixing one of those by hand means guessing at the other 27, and every fix is
silently undone the next time someone deletes `work/` and re-downloads. FGAddon
is where they belong. For comparison, `ZivkoEdge` - the 3D model's visual -
has none.

FlightGear does not interrupt anything over this: `sim/error-report/enable-popup`
defaults to false, so the report only appears if you open **Help -> Error
reports** or save it from there. Nothing needs to be turned off.
