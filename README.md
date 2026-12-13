# HW-3 Reaction-Wheel Roll Testbed

> A 120 mm cube that tries to hold an angle by spinning a flywheel the other way. Built for StarForge '26 (BMSIT), Hardware track, by team Wire Jammers.

[Build guide](BUILD_AND_TUNING.md) · [Handoff notes](CLAUDE.md) · [Nano firmware](firmware/hw3_roll_nano/hw3_roll_nano.ino) · [Analysis script](tools/analyze.py)

![Track](https://img.shields.io/badge/track-Hardware%20HW--3-2f6fdb?style=flat-square)
![MCU](https://img.shields.io/badge/MCU-Arduino%20Nano-00979d?style=flat-square)
![Sensor](https://img.shields.io/badge/IMU-MPU6050-14285c?style=flat-square)
![Hardware](https://img.shields.io/badge/closed--loop%20on%20hardware-not%20yet-b43a2e?style=flat-square)
![Simulation](https://img.shields.io/badge/simulation-passing-1e7a4c?style=flat-square)

## The idea

A satellite has nothing to push against, so it points by trading momentum with a wheel: spin the wheel up one way and the body turns the other. This repo is a desk-sized version of that. The cube rolls on two 608ZZ bearings, a flywheel sits on the same axle, an MPU6050 reads the angle, and an Arduino Nano runs a PID loop that commands wheel acceleration. Everything is logged over serial so you can plot settling time, overshoot and steady-state error afterwards.

## What you can poke at

| Surface | What it shows |
|---|---|
| `tools/sim.py` | A rough single-axis model. Run it with no hardware and get a CSV and plots. |
| `tools/analyze.py` | Reads a CSV log, prints settling time, overshoot and steady-state error per step, saves a plot. |
| `firmware/hw3_roll_nano` | Stepper build: 200 Hz filter and PID, Timer1 step pulses, serial commands, 50 Hz CSV. |
| `firmware/hw3_roll_nano_dc` | N20 DC motor with L298N variant of the same loop. |
| `firmware/hw3_dc_manual` | Bench test that ignores the sensor. Type a fake tilt and watch the motor react. |
| `stl/` | Printable parts: cube panels, stand, flywheel, motor mount. `HW3_roll_full_assembly.stl` is the whole thing for viewing. |
| `cad_source/` | Python generators for every STL, plus a 150 mm three-axis cube concept. |

## How the loop works

```mermaid
flowchart LR
    A[MPU6050<br/>angle and rate] --> B[Arduino Nano<br/>200 Hz filter + PID]
    B --> C[Driver<br/>DRV8825 or L298N]
    C --> D[Flywheel motor<br/>NEMA 17 or N20]
    D --> E[Cube rolls]
    E --> A
    B --> F[Serial CSV<br/>50 Hz]
    F --> G[analyze.py<br/>plots and metrics]
    B -. planned .-> H[Wheel speed sensor]
    E -. planned .-> I[Three-axis cube]
```

The PID output is wheel acceleration, not motor voltage. The reaction torque on the cube is the wheel inertia times that acceleration, so a faster wheel turns the cube the other way.

## Real versus simulated

Read this before quoting any number.

- **Simulated:** a 45 degree step gives about 1.4 % overshoot, about 0.63 s settling, near-zero steady-state error and a peak wheel speed near 380 rpm. These come from `tools/sim.py` style models (Python and a Simulink model) using estimated inertias. They are not measurements.
- **Checked on the bench:** the N20 motor and L298N spin from a battery, and the Nano accepts uploads.
- **Not shown yet:** closed-loop hold on the real cube. The MPU6050 module we had never answered on I2C, so a replacement is needed. Roll and wheel direction signs are unchecked, and there is no wheel-speed sensor, so logged rpm is the controller's own estimate.
- **Never compiled:** the Nano firmware was written without a local AVR toolchain. Expect to fix a typo or two on first build.

![Simulated response](tools/sim_plots.png)

## Run it locally

No hardware needed for the simulation.

```bash
pip install numpy pandas matplotlib
python tools/sim.py          # writes tools/sim_log.csv
python tools/analyze.py tools/sim_log.csv
```

With hardware, open `firmware/hw3_roll_nano/hw3_roll_nano.ino` in the Arduino IDE, pick **Arduino Nano, ATmega328P (Old Bootloader)**, close any Serial Monitor that holds the port, and upload. Then log a run:

```bash
python tools/analyze.py my_run.csv   # CSV: t_ms,target_deg,angle_deg,rate_dps,wheel_rpm
```

<details>
<summary>Serial commands (open the monitor at 115200 baud)</summary>

| Key | Action |
|---|---|
| `t<deg>` | set target angle |
| `z` | zero the angle |
| `p` `i` `d` | change Kp, Ki, Kd (for example `p300`) |
| `b` | change wheel bleed |
| `e1` / `e0` | enable or disable the motor |
| `l` | toggle the CSV log |
| `s` | print current settings |

</details>

<details>
<summary>Try these without breaking anything</summary>

1. Run `sim.py`, then halve `Kd` and see what the overshoot does.
2. Raise `amax` in `sim.py` and watch peak wheel rpm climb.
3. Flash `hw3_dc_manual`, type `a15`, and see the motor drive against a pretend tilt.
4. Open `stl/HW3_roll_full_assembly.stl` in MeshLab and find the flywheel.

</details>

<details>
<summary>Wiring cheat sheet</summary>

- DRV8825 has no VDD pin: its logic is powered from VMOT. Set Vref to about 0.5 V for a first test.
- 1/8 microstep: M0 high, M1 high, M2 low. Tie RESET to SLEEP.
- Never connect or disconnect the motor with the battery on.
- L298N: ENA to D9, IN1 to D8, IN2 to D7, common ground, remove the ENA jumper cap when using PWM.

</details>

## Roadmap

- [x] Roll-axis cube, stand and flywheel as printable STLs
- [x] Nano firmware with PID, step generation and CSV log
- [x] Python simulation and analysis tools
- [x] Simulink model of the loop
- [x] Three-axis cube concept with software collision checks
- [ ] Working IMU on the rig
- [ ] Verify roll and wheel signs, tune from low gains
- [ ] Record a closed-loop run and compare it to the simulation
- [ ] Add a wheel-speed sensor
- [ ] Print and test the three-axis cube

## Safety

This is a student hackathon prototype. Spinning wheels and Li-ion packs can hurt you: keep fingers clear, fuse the pack, and do not run it unattended. Do not commit `.env` files, tokens or keys.

## License

Hackathon prototype. Design adapted from CGrassin's [reaction_wheel](https://github.com/CGrassin/reaction_wheel) project; simulation figures are model output, not measured data.
