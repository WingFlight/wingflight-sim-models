# SITL 3D Aircraft Model (`wingflight_3d_2m`)

> Moved from the private `wingflight-sitl-hitl` repo, whose tooling the commands below use: the launcher (`sitl/launch.ps1`), the JSBSim bridge (`sitl/jsbsim_bridge.py`) and `tests/physics_validation.py`. There, this repository is checked out as `models/`.

The JSBSim bridge's default aircraft is a generic 2 m class 3D aerobatic RC
plane (Extra 330 / Edge 540 style) on 12S electric power. It isn't a model of
any particular kit. It is a physically consistent baseline built from typical
geometry, with every tunable in one file.

| File | Content |
|---|---|
| [jsbsim/aircraft/wingflight_3d_2m/wingflight_3d_2m.xml](../jsbsim/aircraft/wingflight_3d_2m/wingflight_3d_2m.xml) | Geometry, mass, gear, flight controls, aerodynamics |
| [Engines/bldc_12s_200kv.xml](../jsbsim/aircraft/wingflight_3d_2m/Engines/bldc_12s_200kv.xml) | Brushless motor (JSBSim `brushless_dc_motor`) |
| [Engines/prop_22x10e.xml](../jsbsim/aircraft/wingflight_3d_2m/Engines/prop_22x10e.xml) | 22x10 propeller tables |
| [flightgear/Aircraft/Edge540RC](../flightgear/Aircraft/Edge540RC) | FlightGear visual: FGAddon's Edge 540 scaled to 2 m |

The repo's other model is the [90 mm EDF jet](edf-jet-model.md), which flies
Wingflight's thrust-vectoring subsystem. `c172p` and the other models bundled
with the `jsbsim` package still work: `-Aircraft c172p` on the launcher, or
`--aircraft c172p` on the bridge.

## Using it

```powershell
# The first -FlightGear run downloads FGAddon's ZivkoEdge (the Edge 540 visual) into work/
.\sitl\launch.ps1 -Trim -Joystick -Configurator -FlightGear `
    -FgfsPath "C:\Program Files\FlightGear 2024.1\bin\fgfs.exe" -StopOnExit
```

The aircraft starts **on the ground** at the threshold of KSFO runway 28R,
pointing down the runway (heading 297.9°), motor idle. Arm and take off: at
full throttle it lifts off after about 5 m. If it crashes and comes to rest
nosed over or inverted, it goes back to the start after 2 s.
- **Airborne start:** `-Start air` (200 ft MSL at 40 kts, which is about 57 m
  above the runway at about 20 m/s; change with `-AltitudeFt` / `-AirspeedKts`).
- **Another start point:** `-LatDeg` / `-LonDeg` / `-HeadingDeg`.
- **Wind and gusts:** `-Wind off|light|moderate|strong` (see
  [Environment](#environment-bridge)).

FlightGear opens in **Tower view**, the RC pilot's eye:
- **Position:** fixed, 15 m to the right of the take-off point, at 1.7 m eye
  height above the scenery there.
- **Behaviour:** it turns to follow the aircraft and zooms in with distance, from
  55° up to 25 m to 21° at 100 m and 12° at most. `-NoFgZoom` keeps it at 55°.
- **Moving it:** `-PilotAlongM` (metres along the start heading, default 0) and
  `-PilotSideM` (metres to the right, negative = left, default 15).
- **In the sim:** `V` cycles views; `X` / `Shift+X` zooms, which pauses the
  auto-zoom until the next view change.

`-FgView 2` gives **Chase view** instead, a camera 5 m behind and 1.2 m above
the aircraft that follows its heading, pitch and roll. FlightGear's stock chase
view is 25 m behind and 5 m above, which looks almost straight down on a 2 m
model.

**Numerical robustness:** a 6.5 kg model has tiny inertias (Ixx 0.45 kg·m²).
- **Physics rate:** the bridge runs JSBSim at 4 sub-steps per 120 Hz cycle,
  i.e. 480 Hz (`--substeps`).
- **Soft contacts:** the wingtip, nose and fin contacts are kept soft
  (1500 N/m, 25 N·s/m, friction 0.5), because stiffer ones integrate to NaN on
  a wingtip strike.
- **Blow-up reset:** JSBSim's ground friction solver can still blow up in a
  violent multi-contact crash. The bridge treats body rates above 50 rad/s or
  speeds above 150 m/s as a crash and resets, so no garbage reaches SITL.

## Baseline numbers

| | Value | Basis |
|---|---|---|
| Span / wing area / MAC | 2.00 m / 0.95 m² / 0.475 m | AR 4.2, typical for 2 m 3D planes |
| Flying weight | 6.5 kg incl. 12S pack | |
| Inertia Ixx / Iyy / Izz | 0.45 / 0.85 / 1.20 kg·m² | typical radii of gyration for aerobatic models |
| Tail | H 0.22 m², V 0.14 m², arm 0.95 m | tail volume V_H 0.46, which is large, as on 3D planes |
| CG / static margin | 25 % MAC / 5 % | close to neutral, 3D setup |
| Throws | aileron ±35°, elevator ±45°, rudder ±45° | 3D rates, full stick means full throw (expo belongs in the FC or radio) |
| Servo speed | ~0.1 s/60° (rate limit 12 norm/s) | |
| Motor | Kv 200, 50.4 V (full 12S), 0.08 Ω effective loop resistance, I₀ 2 A | the resistance covers motor + pack + ESC and limits peak current |
| Pack | 12S 5000 mAh, voltage follows the charge used | `-BatteryMah` / `-NoBattery` |
| Prop | 22x10, CT₀ 0.085, CP₀ 0.040 | shape taken from JSBSim's APC-derived DJI 9450 tables |

Aerodynamics:
- **Lift, drag and pitching moment:** tables over α −180…180°. Lift slope is
  4.35/rad with a gentle stall at 14° (CL 0.98). Beyond that it follows a
  flat plate (CD₉₀ 1.42), and tail-first flight is statically unstable.
- **Side force, yaw and roll due to sideslip:** tables over β −90…90°. The
  large fuselage side area gives knife-edge lift.
- **Rate damping:** Clp −0.45, Cmq −7.5, Cnr −0.25 in attached flow.
- **Control power:** saturates at large deflection. Aileron 0.30/rad,
  elevator −0.97/rad, rudder −0.14/rad.

**Stall, snap rolls and spins:**
- **Autorotation:** just past the stall, a wing that moves down gets more
  angle of attack and *less* lift, so a roll feeds itself. `Cl_autorotation`
  models this in a stall band from 14° to about 50° α. It saturates near
  p·b/2V ≈ 0.35, and `Cl_p` drops to −0.10 in that band. This is what makes
  snap rolls and spins happen, and stop when the controls are centred.
- **Wing rotation rate:** what tilts the two wings' angle of attack apart is
  rotation about the velocity vector, `p cos α + r sin α` (strip theory), not
  body roll alone. `Cl_autorotation` and `Cl_p` use `p + r·g(α)`
  (`aero/function/p-wing-rad_sec`), with `g` following tan α through the stall
  and fading to 0 at 90° and in tail-first flow. At spin angles yaw rate
  drives and damps the autorotation too, so a spin rotates about a near-vertical
  axis instead of mostly rolling: it rolls 1.3× as fast as it yaws, nose about
  50° down, as the logged real spins do (`docs/blackbox-physics.md` in wingflight-sitl-hitl).
- **Roll due to yaw:** `Cl_r` follows the wing's normal force (≈ CN/4), so full
  rudder at the stall starts the snap. It reverses at negative α (outside
  snaps).
- **Wing drop:** a small built-in asymmetry (`Cl_stall_asymmetry`) drops the
  left wing once the stall band is reached.
- **Control authority at high angles:** the elevator, rudder and ailerons lose
  effectiveness as their local flow angle grows past 15° (down to 20 % at 90°).
  The angle is taken from the mix of prop wash and free stream each surface
  sees. Axial prop wash keeps them working in a hover or harrier. Without
  this, full up elevator at speed flipped the model backwards instead of
  snapping.
- **Spin yaw damping:** `Cn_r` falls to 40 % past 40° α, where the stabilizer
  blankets the fin.

**Torque effects:**
- **Torque roll:** JSBSim's propeller reaction torque rolls the model left
  (the prop turns clockwise seen from behind). Roll damping includes the prop
  wash over the inboard 25 % of the span, so a hands-off hover settles at
  about 100 °/s.
- **Spiral slipstream:** `Cn_swirl` yaws the nose left in proportion to the
  slipstream's extra dynamic pressure on the tail: about 6 % right rudder at
  full power and low speed. A full-throttle take-off needs right rudder.
- **Gyroscopic precession** of the prop (0.00286 kg·m²) is part of JSBSim's
  propeller model.

**Ground handling:** the tail wheel is steered with the rudder (up to 20°), so
the model taxis and turns on the ground like a real RC taildragger.

**Prop wash:** the elevator, rudder and ailerons see a dynamic pressure that
includes the propeller slipstream. The slipstream speed along body X is
`u + 2 × prop-induced-velocity` (momentum theory). 60 % of the tail sits in
the slipstream; for the ailerons it is the inboard 25 %. Pitch and yaw damping
use the same slipstream velocity. That is what lets the model hover, torque-roll
and harrier with realistic control authority at zero airspeed. The flow
component is signed, so the controls reverse in a tail slide.

The 60 % shrinks when crossflow blows the jet off the tail
(`aero/function/tail-wash-share`). Over the 0.95 m tail arm the jet drifts
`l × crossflow / u_wash` sideways, where the crossflow at the tail includes its
own motion from yaw and pitch rate; at 0.3 m drift half the coverage is left.
Hover, harrier and ordinary flight have axial flow and are unaffected. Without
this the elevator kept its full slipstream authority at 90° α and held every
power-on spin flat at 450 °/s yaw, while the real aircraft in the logs spins
normally with power on.

## Validation (JSBSim run offline, no SITL)

`tests/physics_validation.py` in wingflight-sitl-hitl flies these
manoeuvres through the bridge's own initial-condition, trim, battery and wind
code in about a minute. Re-run it after changing the model, and update this
table:

```powershell
work\venv\Scripts\python.exe tests\physics_validation.py            # all checks
work\venv\Scripts\python.exe tests\physics_validation.py --only snap spin
```

Measured 2026-09-17 (spin, snap, hover rows 2026-09-24, after the
blackbox-based (`docs/blackbox-physics.md` in wingflight-sitl-hitl) spin changes), full pack unless noted (static thrust re-measured
2026-09-18: the check now holds the model on a rig instead of free-flying it
for a fixed 0.4 s, which used to let it accelerate away from zero airspeed
before the sample - same model, more accurate number):

| Check | Result | Typical real 2 m 3D electric |
|---|---|---|
| Static thrust, full throttle | 16.1 kg, 7829 rpm, 141 A (fresh pack) | 13–16 kg, 110–150 A |
| Level trim | 12 m/s: α 10.4°, 29 % · 20 m/s: α 3.7°, 42 %, 15 A · 30 m/s: 63 %, 29 A | stall ~10–11 m/s |
| Hands off after trim, 5 s at 20 m/s | Δh 0.0 m, φ −0.1° | |
| Roll rate, full aileron | 302 / 473 / 662 °/s at 15 / 25 / 35 m/s | 400–700 °/s |
| Snap roll: 1 s full up, right rudder, right aileron at 25 m/s | 586° rolled, 798 °/s at release, −9 °/s 1 s after centring | 1–2 snaps per second, stops when released |
| Snap entry, rudder and elevator only | 181° rolled in 1 s, α 39° | snaps without aileron |
| Spin: 12 m/s, idle, full up + right rudder | settles at 160 °/s yaw, 205 °/s roll (roll/yaw 1.28), α 37°, nose 51° down, 12 m/s sink; recovers 0.7 s after centring | logged real spins: roll/yaw 1.15–1.36, nose 46–56° down |
| Power spin: same, idle entry then 55 % power | 142 °/s yaw, 154 °/s roll (1.09), α 37°, nose 47° down; recovers 0.3 s after centring | logged: 1.15–1.36 at 55–66 % power, nose 46–49° down |
| Stall: idle, elevator ramped to full up | left wing drops, up to 109° bank | aerobatic wings drop hard |
| Hover at 62 %, hands off 2 s | torque roll −112 °/s, yaw −10 °/s, climb +0.1 m/s | noticeable torque roll |
| Take-off, full throttle, no rudder, 1 s | swings 17° left, airborne at 20 m/s | swings left, needs right rudder |
| Taxi at 25 %, 2 s | 0° with rudder centred, 56° with full right rudder at 3 m/s | steerable tail wheel |
| Endurance, 20 m/s cruise (5000 mAh) | 80 % used after 18.8 min, empty (39.2 V) after 23.3 min | 15–20 min gentle cruise |
| Wind light / moderate / strong, 20 m/s hands off at 60 m | α varies up to about 1.3 / 2 / 2° and pitch rate up to 2 / 4 / 5 °/s (gusts are random, so these vary per run); a parked model stays put | |

**Known limits:**
- **Pro-spin aileron at idle:** full up and full rudder with pro-spin aileron
  at idle turns into a steep spiral (α 16°, roll/yaw about 4), where the logged
  real aircraft keeps spinning at roll/yaw about 2. With power on it spins
  (roll/yaw about 1.1).
- **High-power spins:** at 80 % power with neutral ailerons the slipstream
  over the tail flies the model out of the spin. There is no real log of that
  case to compare against.
- **Gusts:** the gust model has no rotational gusts.

**Trim:** JSBSim's own `do_trim()` can't settle a `brushless_dc_motor`'s RPM
and fails with "udot doesn't appear to be trimmable". When that happens, the
bridge falls back to `settle_trim()` in
`sitl/jsbsim_bridge.py` in wingflight-sitl-hitl. Each evaluation spins the
motor up in a short free-flight run, then re-runs the initial conditions (RPM
carries over). Newton then solves α, elevator, throttle, aileron and rudder for
zero net force and moment. It converges in about 3 iterations.

## Environment (bridge)

Everything here lives in `sitl/jsbsim_bridge.py` in wingflight-sitl-hitl and is
applied once per 120 Hz cycle.

| Feature | Launcher | Bridge | What it does |
|---|---|---|---|
| Wind and gusts | `-Wind off\|light\|moderate\|strong` (default `off`) | `--wind` | See below |
| Battery | `-BatteryMah 5000`, `-NoBattery` | `--battery-mah`, `--no-battery` | 12S pack whose open-circuit voltage follows the charge used (4.2 V/cell full, 3.84 V at 50 %, 3.27 V empty). Full throttle weakens over the flight. The load sag is in the motor's 0.08 Ω. A crash reset gives a fresh pack. Only for `wingflight_3d_2m`. |
| IMU noise | `-ImuNoise 1` (0 = perfect) | `--imu-noise` | Gyro and accelerometer noise sent to SITL: 0.05 °/s and 0.02 m/s² at rest, growing with RPM² to about 2 °/s and 1.4 m/s² at full throttle (vibration). It is broadband noise, because SITL samples once per packet and a 117 Hz prop tone would alias. |

**Wind levels:** the mean wind is 3 / 6 / 9 m/s at 6 m height for `light` /
`moderate` / `strong`. It blows straight down the start heading (a headwind
for the take-off) and follows a log boundary-layer profile, so it is weaker
near the ground. The gusts use the MIL-F-8785C Dryden low-altitude model: the
vertical gust is 10 % of the 6 m wind, the horizontal gusts about twice that,
with length scales from the height. Each axis is a first-order filter.
JSBSim's own turbulence model is not used: in 1.3.1 its horizontal components
drift to 10–20 m/s averages.

## Tuning

Everything lives in `wingflight_3d_2m.xml` and the two engine files:

- **Heavier or lighter airframe:** `emptywt`, and scale the inertias
  proportionally.
- **Different motor or pack:** `velocityconstant`, `maxvolts` (a *full* pack;
  also change `Battery.CELLS` in the bridge), `coilresistance` (sets peak
  current). Pack size: `-BatteryMah`.
- **Different prop:** `diameter`, and scale the table coefficients. Static CT
  sets thrust, CP sets current, the zero-thrust J sets pitch speed.
- **Softer or wilder:** the throws in the FCS `aerosurface_scale` ranges, or the
  control tables. Rather than detuning the model, prefer rates and expo in
  Wingflight.
- **Hover authority:** the 0.6 in `aero/function/tail-wash-share` and the
  0.25 in `qbar-aileron-psf`.
- **Knife-edge:** the `CY_beta` table.
- **Snap and spin character:** `aero/function/stall-band` (where autorotation
  happens), the 0.25 gain and 0.3 knee in `Cl_autorotation`, and the `Cl_p`
  factor table. The spin's roll-to-yaw ratio is the `g(α)` table in
  `aero/function/p-wing-rad_sec`. The wing drop is the −0.004 in
  `Cl_stall_asymmetry`.
- **Power-on spins:** the 0.3 m half-coverage drift in
  `aero/function/tail-wash-share` (smaller: the slipstream leaves the tail
  sooner, and power helps spin recovery less).
- **Torque effects:** the −0.004 in `Cn_swirl`.

## FlightGear visual

FlightGear runs no physics of its own here (`--fdm=null`). It only draws what
JSBSim streams over native-FDM, and that stream also drives the surface and
propeller animations. The launcher uses `Edge540RC`, a wrapper that loads
FGAddon's `ZivkoEdge` model (Edge 540, GPL, by Torsten Dreyer) with a 0.27
scale animation. An offset and a 1.245° nose-up rotation put both of the
mesh's wheels on the ground where JSBSim's gear rests (CG 0.248 m up, 7.87°
nose-up). If you change the gear in `wingflight_3d_2m.xml`, recompute them
(the derivation is in `Edge540RC.xml`).

**Ground height:** JSBSim's ground is a flat plane at `--terrain-elevation-ft`.
It must match the FlightGear scenery, or the model floats above or sinks into
the runway. KSFO's published 13 ft is 4.6 m above the scenery's 28R threshold
(−0.65 m). With `-FlightGear -FgfsPath`, the launcher reads the real value
with `fgelev.exe`. It uses the scenery paths from fgfs's last `fgfs.log`, or
`-FgScenery`, and caches the result in `work/fg-ground-elevation.json`
(delete that file after a scenery update). `-TerrainElevationFt` overrides the
lookup. If the scenery tile isn't installed yet (on a first run TerraSync
downloads it), the launcher falls back to 13 ft and warns; run it again. The
scenery rises a few metres away from the runway, but JSBSim's ground stays flat.

If `work/flightgear-aircraft/ZivkoEdge` is missing, the launcher warns and
falls back to the c172p visual. With `-FlightGear` the launcher downloads it
automatically on first use.
