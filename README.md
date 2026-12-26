# Simule

A modular simulator for designing, testing and training autonomous vehicles, with a Rust core, a Python API and a C++ 3D viewer.

**This page only presents the project.** The source code is private while it is in development; the plan is to release it as open source.

![A quadcopter climbing in the Simule viewer](img/tela_hover.png)

## What it does

- **Deterministic core in Rust.** The same seed gives bit-identical results, and a run saved halfway and resumed ends exactly like one that never stopped.
- **Real autopilot in the loop.** ArduPilot SITL runs in lockstep with the simulation, and missions are flown over MAVLink.
- **ROS 2 bridge that publishes like the real drivers**, including the ZED 2i camera and the Livox Mid-360 LiDAR, so the same autonomy code can run on the simulator and on the vehicle.
- **Vehicles built from parts.** Motors, propellers, batteries and frames are code CAD; mass, centre of gravity and inertia come from the real geometry.
- **Interchangeable physics**: its own dynamics, MuJoCo or Rapier, plus water with buoyancy, drag and added mass.
- **Python modules with hot reload**, and a Gymnasium environment for reinforcement learning.

| Quadcopter assembled from parts | Water forces on a catamaran hull |
|---|---|
| ![Quadcopter assembled from parts](img/tela_parts.png) | ![Water forces on a catamaran hull](img/tela_otter.png) |

## Measured

On a laptop with an i7-13620H, core time only:

| Scenario | Time per step | Speed |
|---|---|---|
| Full quadcopter, 11 modules, November 2026 | 1.70 µs | 587x real time |
| Same scenario, December 2026 version | 2.39 µs | 418x real time |

**Why Rust:** I wrote the same core in C++ and in Rust and measured both. Rust was 13% slower on the full step, inside the 20% limit I had set beforehand, and it caught memory bugs that the C++ build let through. Both versions gave bit-identical results.

## Validation

Models are compared with published measurements, including NASA wind tunnel data for the FASER Ultra Stick 120 and ground effect data for a quadcopter (Yang et al., 2025). This is work in progress: some items still disagree with the measurements, and those are tracked openly in the project.

## Author

Ivo Arpino Rasia, Computer Engineering student at FURG, Brazil. Developed with AI coding tools; the architecture and the technical decisions are mine.
[GitHub](https://github.com/GatoMonocromatico) · [LinkedIn](https://linkedin.com/in/ivo-rasia-910039281)
