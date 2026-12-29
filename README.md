# tricopter-airframe

A custom tricopter airframe, built as a flight test platform. I design it from requirements, predict its weight, strength and flight performance, then test those predictions. The process for each major design decision is **requirement → prediction → test → measured result → decision.**

**Why it exists:** my first tricopter frame (3D-printed PLA) never achieved stable, controlled flight. I made two attempts, both on a frame that already had a repaired crack. In the first, a wired test at high throttle, it lifted off, lost stability and swung back into the ground, and it cracked again in the same spot. In the second, flown after another repair and on a spare FrSky transmitter and receiver from another aircraft, it crashed and more cracks formed, so I retired it. The frame split along print layer lines at the arm-to-hub joints, and the radio intended for the build never bound to its receiver. This project replaces it with a frame I can analyze, test, and defend with numbers. I have been making use of Claude AI to help me plan and log this project as I work through it.

**Current phase:** 1 — Requirements

## Status

| Phase | Deliverable | Status |
|---|---|---|
| 1. Requirements | [`docs/requirements.md`](docs/requirements.md) — targets, mass budget, why the old frame failed | In progress |
| 2. Design & analysis | CAD, hand calcs (arm stress, deflection, natural frequency), FEA, design review | Not started |
| 3. Fabrication | Build log, as-built mass vs. predicted | Not started |
| 4. Test | Thrust stand characterization, arm deflection test, flight logs (vibration FFT, PID tuning) | Not started |
| 5. Package | Final report: predicted vs. measured, conclusions | Not started |

## Repo layout

```
docs/         requirements, design review, test reports
build-logs/   dated work-session notes
```

## Hardware carried over from the first build

3x EMAX ECO II 2807 1500KV motors · 3x Hobbywing XRotor 40A ESCs · MG90S tail servo · Pixhawk 2.4.8 (ArduPilot) · Matek PDB · 4S 2200 mAh and 3S 1300 mAh LiPos. Full mass budget in [`docs/requirements.md`](docs/requirements.md).
