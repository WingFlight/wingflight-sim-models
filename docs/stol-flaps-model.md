# SITL STOL Model (`wingflight_stol_1m6`)

> Moved from the private `wingflight-sitl-hitl` repo, whose tooling the commands below use: the launcher (`sitl/launch.ps1`), the JSBSim bridge (`sitl/jsbsim_bridge.py`) and `tests/physics_validation.py`. There, this repository is checked out as `models/`.

A generic 1.6 m high-wing STOL / bush model on 6S electric power, with big
slotted flaps. It isn't a model of any particular kit — it is a physically
consistent baseline built from typical geometry, with every tunable in one
file.

It's the flaps airframe. The other two models fly on four control surfaces;
this one adds a pair of flaps on S5/S6, which is what Wingflight's
flap-compensation mixer role and the mixer's per-rule `speed` and `curve`
fields exist to serve — and none of which had an aircraft to serve.

| File | Content |
|---|---|
| [jsbsim/aircraft/wingflight_stol_1m6/wingflight_stol_1m6.xml](../jsbsim/aircraft/wingflight_stol_1m6/wingflight_stol_1m6.xml) | Geometry, mass, gear, flight controls, flaps, aerodynamics |
| [Engines/bldc_6s_400kv.xml](../jsbsim/aircraft/wingflight_stol_1m6/Engines/bldc_6s_400kv.xml) | Brushless motor (JSBSim `brushless_dc_motor`) |
| [Engines/prop_13x65e.xml](../jsbsim/aircraft/wingflight_stol_1m6/Engines/prop_13x65e.xml) | 13x6.5 propeller tables |
| [presets/stol_flaps.txt](../presets/stol_flaps.txt) | FC config: flap schedule, servos, compensation |
| [flightgear/Aircraft/StorchRC](../flightgear/Aircraft/StorchRC) | FlightGear visual: FGAddon's Fi 156 Storch at RC scale |

## Using it

```powershell
# First time: fresh eeprom (flaps need S5/S6), apply the preset, then fly
.\sitl\launch.ps1 -Aircraft wingflight_stol_1m6 -FreshEeprom `
    -Preset models\presets\stol_flaps.txt `
    -Joystick -FlightGear -FgfsPath "C:\Program Files\FlightGear 2024.1\bin\fgfs.exe" -StopOnExit

# Afterwards the config is in work\run\eeprom.bin, so neither is needed again
.\sitl\launch.ps1 -Aircraft wingflight_stol_1m6 -Joystick -StopOnExit
```

Flaps are on **AUX1**, a 3-position switch: down = up, middle = 20°, up = 40°.
Bind it with `sitl\joystick_rc.py --channels 5` or more. Arming is left to your
own setup — see joystick RC input (`docs/joystick-rc.md` in wingflight-sitl-hitl).

The aircraft starts on the runway at KSFO 28R, sitting 12.5° nose-up on its
tailwheel. Flown stick-back it is off the ground in single-digit metres.

`-FreshEeprom` is only needed once, and only on an `eeprom.bin` written before
SITL grew from four servo outputs to eight — see
[the EDF jet's notes](edf-jet-model.md#servo-outputs-the-bug-that-kept-the-nozzle-still).
Skip it and the bridge says so rather than leaving you guessing:

```
[jsbsim-bridge] WARNING: this aircraft has flaps on S5/S6, but SITL is sending
                0 us there - it has fewer than 6 servo outputs...
```

## What the firmware does with them

Flaps on Wingflight are ordinary mixer rules. What makes them more than two
servos following a switch is three fields on those rules, and the preset uses
all three:

**A curve, to rectify the switch.** AUX1 gives the mixer −1 / 0 / +1. Curve 1
maps that to 0 / 0.5 / 1. Without it a linear rule would read "switch down" as
full *negative* travel, and — more subtly — the compensation rule below would
only sit at zero with the flaps up for one particular gain. Because the curve's
output is never negative, that rule reads zero with flaps up *whatever* weight
it carries, which is what makes the gain safe to adjust in flight.

**`speed`, to slew.** `speed 1200` spreads full travel over 2 s. A flap change
is a disturbance to the pitch loop; taking two seconds over it is the
difference between a trim change and a step input. The JSBSim model applies a
matching mechanical rate limit, so whichever is slower wins.

**`role`, to tag the compensation rule.** The deployment balloons the aircraft
nose-up, so rule 7 adds down-elevator in proportion to flap. Tagging it
`MIXER_RULE_ROLE_FLAP_COMPENSATION` is what lets
`ADJUSTMENT_FLAP_COMPENSATION_GAIN` find it from a transmitter knob and scale
it — along with any sibling rules on a V-tail or flying wing — while preserving
each rule's sign. That is the difference between tuning the balloon out in the
air and tuning it by trial landings.

Measured, with the preset applied (S5/S6 are the flap servos, S3 the elevator):

| AUX1 | S5 / S6 | Flap | S3 (elevator) |
|---|---|---|---|
| down | 1000 µs | 0° | 1500 µs — compensation exactly zero |
| middle | 1500 µs | 20° | 1530 µs — 6 % down |
| up | 2000 µs | 40° | 1560 µs — 12 % down |

## Baseline numbers

| | Value | Basis |
|---|---|---|
| Span / wing area / MAC | 1.60 m / 0.48 m² / 0.30 m | AR 5.33, a trainer/bush planform |
| Length | 1.15 m | |
| Flying weight | 2.8 kg incl. 6S pack | 58 g/dm² wing loading |
| Inertia Ixx / Iyy / Izz | 0.12 / 0.17 / 0.27 kg·m² | high wing, engine forward |
| Tail | H 0.105 m², V 0.055 m², arm 0.62 m | tail volume V_H 0.45 |
| CG / static margin | 28 % MAC / 12 % | docile, not a 3D setup |
| Ground attitude | 12.5° nose-up on the tailwheel | the wing is already near stall alpha sitting still |
| Throws | aileron ±23°, elevator ±30°, rudder ±30° | trainer rates |
| Flaps | slotted, 0 / 20 / 40°, 2 s full travel | 30 % chord, inboard 55 % of span |
| Motor / prop | 6S, Kv 400, 13x6.5 | 3.3 kg static, T/W 1.16 |
| Pack | 6S 5000 mAh | `-BatteryMah` / `-NoBattery` |

**Prop wash** works as on the 3D model: the tail sees 70 % slipstream and the
inboard wing — which is most of the flap — sees 30 %. On a STOL airframe that
isn't a detail. It's why the elevator still bites at approach speeds, and why
CLmax with power on beats the idle figures quoted below.

## Validation

```powershell
work\venv\Scripts\python.exe tests\physics_validation.py --aircraft wingflight_stol_1m6
work\venv\Scripts\python.exe tests\physics_validation.py --aircraft wingflight_stol_1m6 --only flap-stall short-field
```

Measured 2026-09-22, full pack unless noted:

| Check | Result |
|---|---|
| Static thrust, full throttle | 3.3 kg, 9285 rpm, 33 A (T/W 1.16) |
| **Flap polar**, 15 m/s, α 4°, idle | 0°: CL 0.31, CD 0.044, L/D 7.0 · 20°: CL 0.69 (+0.38), CD 0.066, **L/D 10.4** · 40°: CL 1.02 (+0.72), CD 0.129, L/D 7.9 |
| **Flap pitch trim** | Cm +0.034 at 20°, **+0.065 at 40°** — nose-up, the balloon the compensation rule cancels |
| **Stall**, idle, windmilling prop | 0°: CLmax 1.25, 8.64 m/s · 20°: 1.60, 7.65 m/s (−12 %) · 40°: 1.91, 7.00 m/s (**−19 %**) |
| **Short field**, flaps set first, full throttle, elevator neutral | 0°: **no lift-off in 12 s** · 20°: 2.7 m at 7.4 m/s · 40°: 1.0 m at 4.1 m/s |
| **Glide**, idle from 13 m/s trim | 0°: 5.2:1 at 16.8 m/s · 40°: **3.7:1 at 10.7 m/s** |
| Flap travel | deploy 2.00 s, retract 2.00 s |

Three of those are worth reading together, because they are the entire case for
having flaps:

- **Half flap is the take-off setting.** L/D actually *improves* at 20° (10.4
  against 7.0 clean) because the first half of the travel is nearly all lift
  and very little drag. It is what gets the aircraft off the ground at all:
  clean, at this deck angle and neutral elevator, it does not fly inside the
  12 s window.
- **Full flap is the landing setting.** The second half of the travel is nearly
  all drag: L/D falls to 7.9 and the glide steepens from 5.2:1 to 3.7:1 while
  the speed drops from 16.8 to 10.7 m/s. Steeper *and* slower is the whole
  point — it is how you get into a short field over an obstacle.
- **Read the 40° take-off figure for what it is.** 1.0 m at 4.1 m/s is not a
  ground roll in any useful sense: at T/W 1.18, with the inboard flap sitting
  in the slipstream, the aircraft is being levitated off by thrust and blown
  flap rather than accelerated to a flying speed. 20° at 7.4 m/s is the figure
  to compare against anything real. Full flap costing nothing on take-off here
  is a property of the power loading, not general advice.

The stall reduction is **−19 %** at full flap, a little more than a C172 gets
from its own 40° of slotted flap (17 %), which is what a larger flapped span
fraction on a smaller wing should give.

**Flapped CLmax peaks at much the same alpha as clean** (15° in both cases).
That is deliberate and matches light aircraft: full flap buys a lower stall
*speed* and a steeper approach, not a lower stall *attitude*.

### Two traps a flap check walks straight into

**Measure the flap you have, not the one you asked for.** The actuator's
`rate_limit` is 0.5/s, so full travel takes 2 s. Any check that commands 40°
and reads a coefficient sooner than that is quoting a number for whatever angle
the flap had got to — and nothing in the reading says so. Both flap checks
originally settled for 1.5 s, which measured "40°" at 30° and understated
CLmax by 7 % (1.77 against 1.91). `_tunnel_coeffs` now asserts that the measured
`fcs/flap-pos-deg` matches what was commanded, which is the cheap guard that
makes the whole class of mistake impossible. The same trap catches the
short-field check, where the flaps have to be **set before the throttle goes
up**: commanded at brake release, 40° has only reached 22° by the time a 5 m
ground roll is over, so 20° and 40° come out identical and look like a
physical result.

**Full up elevator does not make this thing take off.** It is tempting — hold
the three-point attitude, let it fly off — but with the tail wheel already
loaded it just rotates: theta goes past 50°, alpha past 90°, and the aircraft
falls back onto the runway about two seconds in. An `h-agl` lift-off trigger
fires *during that rotation* and cheerfully reports a ground roll for a take-off
that never happened. Elevator neutral is what actually flies here. Whatever
lift-off criterion you use, check that the aircraft is still airborne several
seconds later.

### A trap worth knowing

`FGFDMExec.set_dt()` must be called **before** `load_model()`. `FGFCS` caches
its channel dt at load time, so a later `set_dt` leaves every `<rate_limit>` in
the model running at the old rate — at the bridge's 480 Hz that makes every
servo and flap actuator 4× faster than its number says. The bridge and
`physics_validation.py` both get this right; a throwaway probe script is where
it will bite you. `simulation/channel-dt` shows what the FCS actually believes.

## Tuning

- **Flap authority:** the `0.72`, `0.085` and `0.065` in `CL_flap`, `CD_flap`
  and `Cm_flap`. The Cm one sets how much there is for the compensation rule to
  do.
- **Where the flap stops helping:** `aero/function/flap-effectiveness`, which
  fades the increment through the stall.
- **Take-off vs landing split:** `flap-lift-shape` and `flap-drag-shape`. Their
  difference is what makes half flap a better take-off setting than full.
- **Travel and rate:** the `<range>` in the Flaps FCS channel (40°) and the
  actuator `rate_limit`, against the preset's `speed`.
- **FC side:** the curve's mid point for the take-off detent, and rule 7's
  weight for the compensation gain.

## FlightGear visual

`StorchRC` wraps FGAddon's Fi 156 Storch (GPL) scaled to 1.60 m span — a
high-wing taildragger with enormous flaps, and the aircraft that defined STOL.
Its proportions match almost exactly: 1.14 m long at this scale against the
model's 1.15 m, with the tail wheel landing exactly on the runway and the mains
3.2 mm high. Its package is 1 MB.

**The flaps animate.** `Models/storch.xml` drives LHflap/RHflap from
`surface-positions/flap-pos-norm`, which FlightGear fills from the native-FDM
stream, which JSBSim fills from `fcs/flap-pos-norm` — so the flaps go down on
screen when the switch moves. The mesh travel is 30° against the model's 40°,
so full deflection renders a little shallow.
