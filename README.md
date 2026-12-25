# Wingflight simulator models

Flight models for running [Wingflight](https://github.com/WingFlight/wingflight-firmware)
in simulation: its SITL target flies these models in [JSBSim](https://github.com/JSBSim-Team/jsbsim).

| Path | What | Docs |
|---|---|---|
| `jsbsim/aircraft/wingflight_3d_2m` | 2 m 3D aerobatic plane, 12S brushless, 22x10 prop | [aircraft-model.md](docs/aircraft-model.md) |
| `jsbsim/aircraft/wingflight_edf_jet` | 90 mm EDF jet with thrust vectoring | [edf-jet-model.md](docs/edf-jet-model.md) |
| `jsbsim/aircraft/wingflight_stol_1m6` | 1.6 m STOL plane with flaps | [stol-flaps-model.md](docs/stol-flaps-model.md) |
| `jsbsim/aircraft/wingflight_trainer_1m1` | 1.1 m foam high-wing trainer, 3S, identified from flight logs | [trainer-model.md](docs/trainer-model.md) |
| `jsbsim/aircraft/wingflight_4d_shock` | 1 m 4D shockflyer, bidirectional 3S motor on a pitch/yaw gimbal | [shockflyer-4d-model.md](docs/shockflyer-4d-model.md) |

The docs give each model's baseline numbers, validation results and tuning handles.

| Path | What |
|---|---|
| `presets/` | Wingflight CLI presets matching the models (SITL sensors, TVC jet, flaps, 4D shockflyer) |
| `flightgear/Aircraft/` | FlightGear wrappers to watch the models fly. They reuse FlightGear's own Edge 540, Fi 156 Storch and MiG-15 3D models (not included here; install those aircraft in FlightGear) |

## Use

```python
import jsbsim
fdm = jsbsim.FGFDMExec(None)
fdm.set_aircraft_path("jsbsim/aircraft")
fdm.set_engine_path("jsbsim/aircraft/wingflight_3d_2m/Engines")
fdm.load_model("wingflight_3d_2m")
```

Wingflight's CI checks out this repository and flies `wingflight_3d_2m` in a
closed loop with the SITL build (`src/utils/sitl/plane-check.py` in the firmware
repository): the firmware has to hold the wings level in ANGLE mode, follow a roll
command and level them again.

Servo outputs map to the models as S1/S2 ailerons (differenced around 1500 us),
S3 elevator, S4 rudder and M1 throttle, Wingflight's default mixer.

## License

GPL-3.0, like the Wingflight firmware. See [LICENSE](LICENSE).
