# SITL Trainer Model (`wingflight_trainer_1m1`)

> The commands below use the tooling of the private `wingflight-sitl-hitl` repo: the JSBSim bridge (`sitl/jsbsim_bridge.py`), the blackbox replay (`sitl/replay_blackbox.py`) and `tests/physics_validation.py`. There, this repository is checked out as `models/`.

A 1.1 m foam high-wing trainer on 3S. The other models here are plausible
airframes built from typical geometry. This one is **identified from flight
logs**: six flights of an ESKY trainer, about 30 minutes, recorded in December
2026 with 10 Hz GPS and the accelerometer in the blackbox.

| File | Content |
|---|---|
| [jsbsim/aircraft/wingflight_trainer_1m1/wingflight_trainer_1m1.xml](../jsbsim/aircraft/wingflight_trainer_1m1/wingflight_trainer_1m1.xml) | Geometry, mass, gear, flight controls, aerodynamics |
| [Engines/bldc_3s_2250kv.xml](../jsbsim/aircraft/wingflight_trainer_1m1/Engines/bldc_3s_2250kv.xml) | 2306 2250 Kv motor (JSBSim `brushless_dc_motor`) |
| [Engines/prop_6x45.xml](../jsbsim/aircraft/wingflight_trainer_1m1/Engines/prop_6x45.xml) | 6 in propeller tables |

```powershell
.\sitl\launch.ps1 -Aircraft wingflight_trainer_1m1 -Joystick -Gui -StopOnExit
```

It flies on Wingflight's default mixer and channel order (AETR: aileron 1, elevator 2,
throttle 3, rudder 4, as on the real one) and needs no preset. The browser and
FlightGear have no trainer mesh yet: they show the 3D plane and the 1.6 m Storch.

## What is measured and what is assumed

A log holds accelerations, not forces. So it gives each force **divided by the
mass** and each moment **divided by the inertia**. The model's motion depends only
on those ratios, so it is right even where the mass is not.

| | Value | Basis |
|---|---|---|
| Span, take-off weight, pack | 1.10 m, about 0.755 kg, 3S | From the owner (ESKY Eagle 1100 mm) |
| Length, motor, prop diameter | 0.87 m, 2306-2250 Kv, 6 in | Retail listings |
| Wing area, chord | 0.22 m², 0.20 m | Estimated |
| Inertia Ixx / Iyy / Izz | 0.018 / 0.014 / 0.030 kg·m² | Chosen so that the measured damping gives ordinary Clp and Cmq |
| Control throws | ±30°, all surfaces | From the owner, taken as the throw at ±500 µs. The moment per µs of servo is measured |
| Moments, damping, stability, side force | table below | Measured |
| Thrust minus drag | table below | Measured |
| Elevator trim | 36 µs up at 15 m/s | Measured |
| CLmax | 1.24 | Read off the hardest turns, not a stall test |
| Behaviour beyond the stall, spins | | **Carried over from the STOL model.** The logs have no stalls or spins |
| Gear | Tricycle, 2° nose-up | Layout assumed; the parked logs show 0.6–5° |

If the weight changes, scale the mass, the inertias and every force and moment
coefficient by the same factor. The flying stays the same; only thrust in newtons
and current change.

## How it was identified

1. **Airspeed.** Each flight's wind and heading drift (there is no magnetometer,
   and the heading was off by over 60° in one flight) were solved together, so that the
   aircraft on average flies without sideslip. Winds were 1–6 m/s. A fit to GPS
   speed alone agrees within about 1–2.5 m/s.
2. **Rate response.** With the FC's gyro loop closed, servo against gyro mostly
   shows the FC answering gusts. Dividing two cross-spectra, stick→rate by
   stick→servo, removes that, because gusts don't follow the stick. This is what
   the October ESKY and 6S fits lacked.
3. **Derivatives.** A coupled lateral model and a short-period pitch model were
   fitted to those responses from 0.5 to 6 Hz.
4. **Correction against the replay.** Replaying the flights through the first
   version showed it 14 % short in roll, 17 % in pitch and 35 % in yaw. Aileron
   power went up 10 %, rudder power 40 %, and the elevator became stronger around
   neutral than at the ends.

Per rad, rad/s or 500 µs of servo, at 15 m/s, 86 % throttle, sea level.
`physics_validation.py --only log-derivatives` holds the model to these within 10 %:

| | Roll (rad/s²) | Pitch (rad/s²) | Yaw (rad/s²) |
|---|---|---|---|
| Control | aileron 149 (fit 136 ± 6) | elevator −75 ± 5 | rudder −23.5 (fit −17 ± 1; halves −18, −26) |
| Damping | p −27.9 ± 1.2 | q −20.6 ± 2 | r −6.2 ± 0.4 |
| Stability | β −146 ± 9 | α −50 (fit −40 ± 9) | β +53 ± 2 |
| Cross | r +4.5 ± 0.7 | | p −0.8 ± 0.2, aileron −2.5 ± 0.6 |

± is one bootstrap standard deviation. "Halves" are separate fits to two halves of
the logs. Side force is −32.8 m/s² per rad of β. Lift is −220 m/s² per rad of α: the
fit says −244 ± 10, but that is a steeper lift slope than a wing of this shape can
have, so it is held at the plausible end of what the two halves give (−202, −245).
Pitch stability is the least certain number; elevator trim against load puts it
higher than the frequency response does, and the model sits between them.

Forward acceleration in level flight, m/s², model (logs):

| Throttle | 10 m/s | 13 m/s | 16 m/s | 19 m/s |
|---|---|---|---|---|
| 58 % | | +0.39 (+0.62) | −0.60 (−0.64) | |
| 78 % | +2.37 (+2.50) | +1.41 (+1.47) | +0.42 (+0.63) | −0.64 (−0.34) |
| 92 % | +3.15 (+3.28) | +2.19 (+2.19) | +1.21 (+1.26) | +0.15 (+0.36) |
| 100 % | +3.62 (+3.71) | +2.66 (+3.07) | +1.68 (+1.57) | +0.62 (+0.45) |

One check the fit did not use: it draws 23–25 A static, and the October ESKY logs
peaked at about 24 A.

## How well it matches the flights

`replay_blackbox.py --resync 1` with the wind taken off (`--log-wind`), as
correlation / RMS error in °/s. "Held" is the share of 1 s windows whose attitude
stayed within 30° of the log.

| Log | Model | Roll | Pitch | Yaw | Held |
|---|---|---|---|---|---|
| 01 | 3D 2 m | 0.66 / 141 | 0.64 / 54 | 0.61 / 51 | 18 % |
|  | STOL | 0.50 / 68 | 0.58 / 46 | 0.74 / 41 | 57 % |
|  | **Trainer** | 0.90 / 27 | 0.87 / 18 | 0.94 / 15 | 82 % |
| 07 | 3D 2 m | 0.55 / 109 | 0.50 / 58 | 0.49 / 48 | 32 % |
|  | STOL | 0.47 / 59 | 0.54 / 36 | 0.57 / 44 | 63 % |
|  | **Trainer** | 0.65 / 37 | 0.74 / 22 | 0.72 / 22 | 84 % |
| 08 | 3D 2 m | 0.69 / 91 | 0.83 / 42 | 0.45 / 27 | 27 % |
|  | STOL | 0.78 / 38 | 0.80 / 22 | 0.60 / 22 | 69 % |
|  | **Trainer** | 0.89 / 26 | 0.92 / 13 | 0.89 / 10 | 91 % |
| 09, first | 3D 2 m | 0.72 / 73 | 0.79 / 47 | 0.44 / 22 | 22 % |
|  | STOL | 0.79 / 30 | 0.74 / 21 | 0.63 / 18 | 82 % |
|  | **Trainer** | 0.91 / 20 | 0.87 / 11 | 0.91 / 8 | 96 % |
| 09, second | 3D 2 m | 0.74 / 82 | 0.79 / 52 | 0.29 / 24 | 19 % |
|  | STOL | 0.82 / 32 | 0.75 / 27 | 0.49 / 19 | 80 % |
|  | **Trainer** | 0.91 / 22 | 0.81 / 17 | 0.70 / 14 | 96 % |
| 13 | 3D 2 m | 0.59 / 149 | 0.64 / 58 | 0.38 / 50 | 9 % |
|  | STOL | 0.64 / 62 | 0.59 / 45 | 0.51 / 54 | 53 % |
|  | **Trainer** | 0.80 / 40 | 0.89 / 16 | 0.82 / 15 | 83 % |

These are the flights the model was fitted to, so this shows the fit, not a
prediction. The next flight's log is the real test. Gain in the replay's summary
stays below 1 even for a perfect model, because the gusts in the log are not in the
replay. With the gusts averaged out against the stick, the model's response is 0.95 of
the logged one in roll, 0.97 in pitch and 0.85 in yaw.

## Validation

`tests\physics_validation.py --aircraft wingflight_trainer_1m1`, 2026-12-25:

| Check | Result |
|---|---|
| Static thrust, full throttle | 0.3 kg, 17 700 rpm, 25 A (T/W 0.4) |
| Level flight | 11 m/s at 53 %, 15 m/s at 72 %, 19 m/s at 94 % throttle |
| Full aileron | 223 / 300 / 365 °/s at 11 / 15 / 19 m/s |
| Endurance, 15 m/s, 2200 mAh | 80 % used after 9.2 min |
| Idle, elevator ramped to full up | 51° wing drop (carried-over stall model) |

The firmware's own closed-loop check (`src/utils/sitl/plane-check.py`, build 4.6.0
of 30 November) passes with this model at 30 kts and 1750 µs throttle: wings level within
5°, a right stick banks it right to 34°, and ANGLE levels it again. It lost 10 m and
pitched 17° down in the first 3 s, while ANGLE is still at a quarter of its authority.

## Known gaps

- **Response delay.** In the replay the model answers the stick 15–19 ms sooner than
  the logs, in all axes. That is left as it is: the logs include the FC's gyro
  filter, and in SITL that filter and the bridge's 120 Hz packets add their delay on
  top of the model.
- **Yaw** is about 15 % short overall, and about 25 % at 80–97 % throttle.
- **Hard pulls:** with more than half elevator the model pitches 20–30 % faster than
  the real aircraft.
- **Stall and spin** are not from logs, see above.

To close these: measure the wing chord, and fly doublets in MANUAL
in calm air, a few full stalls at idle, and one long idle glide.
