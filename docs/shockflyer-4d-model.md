# SITL 4D Shockflyer Model (`wingflight_4d_shock`)

> The commands below use the tooling of the private `wingflight-sitl-hitl` repo: the launcher (`sitl/launch.ps1`), the JSBSim bridge (`sitl/jsbsim_bridge.py`), `tests/physics_validation.py` and `tests/sitl_4d_flight.py`. There, this repository is checked out as `models/`.

A generic 1 m 4D shockflyer: a flat-foam profile 3D plane whose motor sits at
the nose on a two-servo pitch/yaw gimbal (±20°) and runs both ways on a
bidirectional (3D) ESC. 3S, 320 g, a 9x4.7 symmetric 3D prop. It isn't a model
of any particular kit — it is a physically consistent baseline built from
typical geometry, with every tunable in one file.

It exists to fly **Wingflight's bidirectional (4D) throttle and reverse flight**
(`throttle_mode = BIDIRECTIONAL`, `flight/reverse_flight.c`, firmware
[PR #320](https://github.com/WingFlight/wingflight-firmware/pull/320))
in closed loop. The firmware's own SITL check drives that logic with a scripted
gyro, which proves the logic but not the tuning. Against this model the
firmware has to actually fly the aircraft through the stop.

The servo layout and the FC settings follow the 4D setup guide for the
RadioMaster Nexus (`4D_SETUP_NEXUS.md`, `nexus-4d.config`): layout A by
default, layout B as an option.

| File | Content |
|---|---|
| [jsbsim/aircraft/wingflight_4d_shock/wingflight_4d_shock.xml](../jsbsim/aircraft/wingflight_4d_shock/wingflight_4d_shock.xml) | Geometry, mass, gear, the ESC, the gimbal, aerodynamics |
| [Engines/bldc_3s_1100kv.xml](../jsbsim/aircraft/wingflight_4d_shock/Engines/bldc_3s_1100kv.xml) | Brushless motor (JSBSim `brushless_dc_motor`) |
| [Engines/prop_9x47_3d.xml](../jsbsim/aircraft/wingflight_4d_shock/Engines/prop_9x47_3d.xml) | Symmetric 3D prop, including negative advance ratios |
| [presets/shockflyer_4d.txt](../presets/shockflyer_4d.txt) | FC config: 4D throttle, reverse-flight settings, mixer, modes, failsafe |
| [flightgear/Aircraft/Shock4DRC](../flightgear/Aircraft/Shock4DRC) | FlightGear visual: FGAddon's Edge 540 at 1 m scale |
| `tests/sitl_4d_flight.py` in wingflight-sitl-hitl | Closed-loop check: the firmware flies a reversal and back |

## Using it

Needs a SITL built from firmware with PR #320. Point the launcher at that checkout:

```powershell
$env:WINGFLIGHT_FIRMWARE_DIR = "C:\path\to\wingflight-firmware"   # with PR #320, make TARGET=SITL done

# First time: fresh eeprom, apply the 4D preset, then fly
.\sitl\launch.ps1 -Aircraft wingflight_4d_shock -FreshEeprom `
    -Preset models\presets\shockflyer_4d.txt -Joystick -StopOnExit

# Afterwards the config is in work\run\eeprom.bin
.\sitl\launch.ps1 -Aircraft wingflight_4d_shock -Joystick -StopOnExit
```

- **Throttle is neutral at mid stick.** Bind the throttle to an axis that
  reaches both ends. For this aircraft the launcher starts
  `sitl\joystick_rc.py --throttle-center`: an unbound throttle, and the frames
  sent when the tool exits, rest at 1500 µs. Without that they would be
  1000 µs, which is full reverse.
- **ARM needs a switch:** AUX1 high. AUX1 also keeps THRUST VECTOR on over its
  whole range. AUX2 low/mid/high is RATE / ATT HOLD / MANUAL, AUX3 high is
  PASSTHROUGH. Arm with the stick within ±40 µs of the middle.
- **Layout B** (one aileron servo on S1, gimbal yaw on its own servo on S2):
  change the two mixer rules and `reverse_yaw_gyro` as the preset's comments
  say, and launch with `-GimbalLayout separate`.
- The pack is a 3S 650 mAh (`-BatteryMah` changes it); the launcher now takes
  the default per aircraft.

## How the model works

It is a sibling of the 3D model: the same 360° tables and the same signed
prop-wash machinery, rescaled for a profile airframe with much bigger tail
volumes (pitch 0.68, yaw 0.125, against 0.46 / 0.07 on the 2 m 3D model) and a
symmetric flat wing that keeps 85 % of its lift slope tail-first. Three things
are new.

### Reverse thrust: the ESC in the FCS

JSBSim's propeller cannot turn backwards (`FGPropeller` clamps RPM at zero). So
the model's `Throttle` channel is the ESC. The bridge passes SITL's signed
motor command (-1..1; SITL sends a bidirectional motor that way) straight
through on `fcs/throttle-cmd-norm`, and the channel:

1. **Latches a spin direction** (`fcs/esc-dir`). It flips only when the command
   asks for the other direction *and* the prop is below 300 rpm. A sensorless
   ESC can only restart from standstill.
2. **Brakes the prop to a stop** first. The ESC holds −30 A against the
   rotation (a negative motor voltage, which JSBSim's brushless model accepts).
   A plain short-circuit brake fades with rpm and took 0.48 s to stop this
   prop. Held braking takes 0.17 s from full speed.
3. **Turns the thruster round** once stopped (thruster yaw +180°, pitch angle
   negated) and spins up again through a +30 A current limit.
4. **Coasts in the deadband.** Command 0 (the FC's deadband, failsafe,
   disarmed) means no drive and no regeneration, as DShot 0 with BLHeli_S
   "brake on stop" off. The prop windmills down on its own drag.

So the reversal time is physics (prop and bell inertia, braking and spin-up
current), not a number copied from the firmware's `reverse_motor_time`. That is
what lets the model judge the firmware's estimate. The status line shows the
latch and the signed prop speed: `dir=-1 rpm=-9850`.

### The gimbal

`fcs/tvc-pitch-cmd-norm` / `tvc-yaw-cmd-norm` tilt the thruster ±20° with the
EDF jet's sign convention (+1 = nose down / nose left, the same as elevator /
rudder +1). The mixer therefore gives TP the same +1000 weight as the elevator.
The tilt is a mechanical angle, so it keeps its meaning in reverse: a reversed
motor pushes along the same tilted axis the other way, and the moment it makes
flips with the thrust. That is the flip the firmware's vector factor undoes.

| Layout | S1 | S2 | S3 | S4 | S5 |
|---|---|---|---|---|---|
| A, `linked` (default) | L aileron | R aileron | elevator | rudder + gimbal yaw, one servo | gimbal pitch |
| B, `separate` | ailerons (one servo) | gimbal yaw | elevator | rudder | gimbal pitch |

With layout A the bridge feeds S4 to both the rudder and the gimbal yaw.

### Prop wash that follows the spin direction

Forward, the slipstream (u + 2 v<sub>i</sub>) blows back over the wing root and
tail as on the 3D model, so the surfaces work in a hover. Reversed, it leaves
ahead of the nose. Behind the disc there is only the inflow the prop sucks in,
about 0.1 v<sub>i</sub> averaged over the wash area and pointing forward. Near
the stop of a reversal, and in a reversed hover, the surfaces really have
almost no authority, and the gimbal is what carries the aircraft. The
slipstream swirl on the fin acts only forward.

## Baseline numbers

| | |
|---|---|
| Span / wing area / AR | 1.00 m / 0.22 m² / 4.5 |
| Mass / wing loading | 320 g / 1.45 kg/m² |
| Inertia Ixx / Iyy / Izz | 0.0054 / 0.0100 / 0.0152 kg m² |
| Gimbal arm (pivot to CG) | 0.23 m |
| Static thrust, either way | 0.75 kg (T/W 2.4), 10100 rpm, 17 A |
| Hover throttle | ±0.60, 7 A |
| Stall | ~6 m/s (trims at 6 m/s, alpha 11°) |
| Level speeds | 6–16 m/s at 35–81 % throttle; top ~17 m/s |
| Throws | elevator / rudder ±50°, ailerons ±45°, gimbal ±20° |

## Validation

`work\venv\Scripts\python.exe tests\physics_validation.py --aircraft wingflight_4d_shock`
(about a minute). The wind tunnel holds the airframe (`forces/hold-down`) with
wind over it, tail-first included.

| Check | Result |
|---|---|
| static / static-reverse | +0.75 kg / −0.75 kg, ±10117 rpm, 17 A |
| reversal, full → full, held | thrust through zero after **175 ms**, 90 % of reverse thrust after 458 ms |
| reversal, half → half | through zero after 108 ms |
| coast, full → 0 | thrust 50 % after 0.16 s, 15 % after 0.57 s, 5 % after 1.26 s |
| gimbal-signs | forward: gimbal and elevator/rudder push the same way; reversed: the gimbal moment flips — AGREE |
| gimbal-authority, 0 m/s | forward: elevator −1.40 / gimbal −0.25 Nm, aileron 0.90 Nm; **reversed: elevator 0.003, aileron −0.002 Nm** — only the gimbal works |
| tail-first, 6 m/s | aileron, elevator, rudder and gimbal all reversed — ALL REVERSED |
| hover, hands off 2 s | nose up, forward: roll −63°/s; nose down, reverse: **roll +652°/s** (prop torque, no aileron authority) |
| trim | 6 / 10 / 14 m/s at 0.35 / 0.51 / 0.71 throttle, holds hands off |
| roll | full aileron 381 / 559 / 784°/s at 6 / 10 / 14 m/s |
| spin | 12 m/s idle: yaw 140°/s, nose 65° down, recovers at once with controls neutral |
| endurance | 10 m/s cruise: 80 % of the pack after 12.8 min |

### Closed loop: the firmware flies it

`tests\sitl_4d_flight.py` starts SITL in `work\run_4d` (your `work\run` is left
alone) from a fresh `eeprom.bin`, applies the preset, and runs the model in
process. A scripted pilot flies it in rate mode, holding wings level, height
and heading with the sticks: ground take-off at mid-stick arming, climb to
20 m, cruise at 0.6, five seconds of full reverse, then forward again.

```powershell
work\venv\Scripts\python.exe tests\sitl_4d_flight.py
work\venv\Scripts\python.exe tests\sitl_4d_flight.py --set reverse_time_constant=1700 --csv work\logs\4d.csv
```

With the firmware defaults (feature/4d at 488a93a3f, plus the SITL clock fix
from wingflight-firmware#268, see below), 10 of 11 checks pass. Arming, take-off, the airborne latch and the
cruise pass, with roll held within 1°. The FC goes through handover into
reverse, the aircraft really flies tail-first (18.7 m/s backwards, roll ±1°
once settled), and it comes back to forward flight. The check that fails is
the reversal itself: **the aircraft rolls through 179°**. The next section
explains why.

With firmware PR #320 and its defaults, 9 of 11 pass (five runs): the reversal
still rolls through 180°, and so does the change back to forward. The numbers
here and below are from the older `feature/4d` build.

## What the model says about the firmware's defaults

These are model results, not flight results; the time constants in the model
(braking current, prop inertia, drag) are themselves estimates. They are,
however, physics rather than guesses, and they agree with the guide's own
troubleshooting table.

**`reverse_time_constant` (400 ms) is about four times too short.** The firmware
flips the surfaces when its speed estimate, a first-order lag of the motor
command, crosses zero. From a cruise at 0.6 that is after 0.19 s, but the
aircraft is still flying forward at 11.7 m/s then, and its airspeed only
crosses zero after 0.78 s (0.60 s from 8 m/s). Reversed surfaces in forward
airflow are positive feedback. In the closed-loop run the ailerons saturate
and the roll rate runs up to 920°/s through a full roll. `reversal-flight`
fits **~1700 ms**. With `--set reverse_time_constant=1700` the surfaces flip at
0.85 s against the model's 0.78 s, and the worst roll drops to 90°.

**The rest of that roll is the handover itself.** Between the reversal and the
surfaces coming back, the FC holds the surfaces at exactly zero. That is
0.05–0.8 s here, while the aircraft still flies forward at 12 down to 0 m/s,
where the ailerons would have had authority. Prop braking and then the
reversed prop torque roll it at 40°/s rising to 260°/s, and nothing holds
roll. This is the guide's "roll near the stop" limitation, measured. Possible
firmware directions, not tried here: keep the surfaces at the old sign fading
with the speed estimate instead of zero, or give roll its own handover.

**`reverse_motor_time` (80 ms) is short too.** The firmware flips the gimbal at
55 ms after a full-to-full reversal. The model's thrust crosses zero at 175 ms,
so for about 120 ms the gimbal corrects the wrong way (the guide's "jump at each
reversal"). `reversal` fits 150–270 ms depending on the step. From cruise
(prop already slower) it is close: 33 ms against the firmware's 38 ms. A first-
order lag cannot match both. A rate limit or a model of the braking would.

**In the deadband the gimbal fades out early.** The firmware's thrust estimate
reaches 15 % (the default `reverse_fade`, gimbal off) after 0.15 s; the coasting
prop is still at 50 % then and reaches 15 % after 0.57 s.

**A reversed hover cannot be held in roll.** Nose-down on reverse thrust the
ailerons see no slipstream, and the prop torque rolls the aircraft at 650°/s
within 2 s. The gimbal has no roll axis.

## SITL clock fix this needs (firmware)

The first closed-loop runs showed the motor command dropping to zero for
~35 ms about every 1.5 s, in forward flight as well. The cause is in SITL, not
in the 4D code. `target.c` set its clock rate (`simRate`) from each FDM
packet's spacing. Two packets arriving bunched make the firmware clock run tens
of times fast until the next one, the RX's 100 ms signal and 300 ms hold windows
expire within a few real milliseconds, and the throttle drops to its failsafe
value. With 4D throttle that value is zero thrust; on the other models it is
throttle low. Rotorflight fixed the same code in
[rotorflight-firmware#596](https://github.com/rotorflight/rotorflight-firmware/pull/596):
the rate is taken over a ≥ 50 ms window and clamped to 0.05–20. Ported to the
Wingflight SITL, the blips are gone (0 of 1324 airborne samples, against 12):
[wingflight-firmware#268](https://github.com/WingFlight/wingflight-firmware/pull/268).
Four more SITL fixes from the same PR are in
[wingflight-firmware#269](https://github.com/WingFlight/wingflight-firmware/pull/269)
(early FDM feed, saves that hang or tear `eeprom.bin`, truncated Windows logs).
Until #268 is merged and in your SITL build, expect short throttle drops in any
SITL session.

## Tuning

| Knob | Where | Effect |
|---|---|---|
| Braking / spin-up current (30 A) | `Throttle` channel, `6.0` = Imax × R | Reversal time |
| Restart threshold (300 rpm) | `fcs/esc-dir-latch` | When the thruster turns round |
| Prop + bell inertia | `prop_9x47_3d.xml` `ixx` | Reversal and spool time |
| Reverse inflow (−0.1 v<sub>i</sub>) | `aero/function/wash-gain` | Surface authority with the prop reversed |
| Gimbal throw (±20°) | `tvc-*-control` ranges | Gimbal authority |
| Gimbal arm | thruster location vs CG | Gimbal authority |

## Known limitations

- **The gimbal does not deflect the slipstream.** The wash over the tail is
  axial; on a real gimballed shockflyer the tilted jet adds to the tail's
  angle of attack and so to the gimbal's effect.
- **No vortex-ring or windmill-brake detail.** At negative advance ratio the
  prop table just rises gently.
- **Not checked against a flight.** No 4D aircraft has flown on this firmware
  yet. The first blackbox logs (`debug_mode = REVERSE_FLIGHT`) should be
  replayed through the model (`sitl\replay_blackbox.py`) to fit the braking
  current and the drag. The replay has not been tried with a bidirectional
  motor: check how the log records a reversed motor before trusting one.

## FlightGear visual

`Shock4DRC` is FGAddon's Edge 540 (the 3D model's mesh, so nothing else to
download) at 1 m span, re-seated for this model's 7.1° deck angle. The motor
gimbal and the prop's spin direction are not shown: FlightGear's native-FDM
packet has no channel for either. The chase view sits 3 m behind and 0.7 m
above, and follows tail-first flight.
