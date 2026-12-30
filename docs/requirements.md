# Phase 1 — Requirements

**Status:** draft · **Last updated:** 2026-11-17

## 1. Why the previous frame failed

The first frame never achieved stable, controlled flight. The sequence was:
1. **Before the first attempt:** the frame had a crack, which was repaired by welding the plastic with a soldering iron.
2. **Attempt 1, wired test at high throttle:** it lifted off, lost stability and swung back into the ground. A second crack formed in the same spot, around the weld. It was repaired with thin PLA strips, welded in with a soldering iron to reseal the layers.
3. **Attempt 2, radio-controlled flight:** it crashed, and more cracks formed in the airframe. These were not repaired, and the frame was retired. This flight used a spare FrSky transmitter and receiver from a foamboard plane, which are not part of the new build.

The cause of the first crack and the cause of the loss of stability have not been established. Both attempts were made on a repaired frame, so the later cracks do not show the strength of an undamaged one.

Problems found in the design:
- **Structural:** the frame was printed in PLA lying flat, and it split along the layer boundaries at the arm-to-hub joints. The bond between layers is the weakest direction in a printed part. Which load opened the layers has not been established.
- **Joints:** the arms were held by friction fits and screws driven straight into plastic. Neither gives a repeatable clamping load, and both loosen under vibration.
- **Mounting:** the battery and the Pixhawk weren't positively retained, and the battery could shift at some attitudes. That moves the center of gravity in flight.
- **Radio:** the intended pair, a RadioMaster Pocket (ELRS) and an R88 receiver, never bound. The R88 only speaks FrSky D8/D16 and Futaba SFHSS, so the two were never compatible. This was not a configuration error. Fix: an ELRS receiver connected to the Pixhawk over serial (CRSF).


## 2. Mass budget

Measured weights of the first build, taken on a kitchen scale in December 2026, next to catalog values where a listing was found.

| Component | Qty | Catalog total (g) | Measured total (g) | Note |
|---|---|---|---|---|
| Frame center | 1 | — | 68 | |
| Front arms | 2 | — | 48 | 24 g each |
| Front motors, EMAX ECO II 2807 1500KV | 2 | 93.8 | 118 | 59 g each. The catalog weight excludes wires |
| Rear arm assembly | 1 | — | 120 | Weighed as one unit: arm, third motor (59 g), MG90S tail servo (13 g) and screws (6 g) |
| ESCs, Matek PDB and wiring | 1 set | — | 128 | Weighed as one unit because they are soldered together. Three Hobbywing XRotor 40A ESCs account for 78 g by catalog |
| Pixhawk 2.4.8 | 1 | ~36 | 39 | |
| RadioMaster R88 receiver | 1 | 11 | 11 | Being replaced by an ELRS receiver |
| Propellers, Gemfan 7x4x3 | 3 | — | 30 | One weighed at 10 g, the other two assumed equal |
| Ovonic 4S 2200 mAh LiPo | 1 | — | 217 | |
| **All-up weight, first build** | | | **779** | Sum of the rows above |

The total leaves out the prop nuts, GPS, telemetry radio and battery strap. It describes the first build, not the new airframe.

## 3. Requirements

Targets are based on estimates and will be revised as test data comes in.

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| R-01 | All-up weight, ready to fly with battery | ≤ 900 g | Allows for GPS, telemetry, wiring and airframe changes. More weight would cut hover time below R-03 | Weigh the complete aircraft |
| R-02 | Thrust-to-weight ratio at 900 g | ≥ 3:1 (900 g of thrust per motor) | Below this, less thrust is left to correct a tilt, so response slows and a motor can reach its limit | Thrust stand measurement of one motor |
| R-03 | Hover endurance using 80% of battery capacity | ≥ 8 min | Time for a control check, steady hover, small roll/pitch/yaw inputs, one repeat and landing | Timed hover at takeoff weight |
| R-04 | Arm-joint strength and stiffness | Holds 3.1 kg at the motor mount for 60 s with no cracks or permanent bend. Tip drop ≤ 2% of arm length at 1.57 kg | Twice the estimated maximum thrust of one motor, to cover uncertain thrust data, print variation and sudden loads. A flexible arm can affect stability | Static load test through the real joint |
| R-05 | Battery and flight controller retention | Shift ≤ 2 mm under a pull of 1.1 kg (battery) and 0.2 kg (flight controller) in any direction | A shifted battery moves the CG, so some motors work harder in hover and have less thrust for control. A loose flight controller gives bad sensor data | Pull test in each direction, measured with a ruler |

## 4. Risks

| Risk | Why it matters | Mitigation |
|---|---|---|
| Cause of the first build's instability is unknown | The new frame could lose control the same way | Check motor directions, tail servo response and center of gravity before the first hover |
| Arm joint cracks again | It failed at the same spot twice | Load-test the joint before flight. Inspect before every flight, and do not fly with any crack |
| One LiPo has a suspected fault | Fire risk, and unreliable test data | Check cell voltages and remove the faulty pack from use before any powered test |
| No working radio link yet | No controlled flight without it | Replace the R88 with an ELRS receiver, then test range and failsafe with props off |
