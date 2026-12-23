# Architecture

Multi-Loop Process Simulator — technical overview.

This document describes how the simulator is built, at a level meant for controls engineers, SCADA integrators and technical reviewers. It does not include source code.

## Overview

One Node.js service hosts the whole simulator:

- four station simulations (Filtration, Mixing, Reactor, Bottling), each with its own process model and station program;
- a line coordinator that couples the stations in Line mode;
- a web viewer and WebSocket server that feed the browser clients (3D views, Control Room HMI, station HMIs and Training Mode);
- four independent Modbus TCP servers, one per station, for external SCADA systems.

The 3D views are rendered in the browser with Three.js. The browser talks to the service over WebSocket. External SCADA talks to the service only over Modbus TCP.

For the Filtration station there is also an optional C implementation of the Modbus TCP server (built on libmodbus) and of the plant model. The JavaScript implementations are the default, and the test suite checks the C and JavaScript versions against each other.

## Real-time physics and station coupling

Each station advances a process model in fixed steps of 50 ms. The models combine continuous values (tank volumes, flows, pressure, temperature) with discrete I/O (level switches, valve positions, pump and heater outputs, sequence steps), so the values a SCADA client reads behave like real instrumentation rather than scripted animations.

Each station has a built-in station program that plays the role of its PLC: it runs the AUTO sequences and recipes, drives the outputs, and computes alarms from the I/O image.

The line runs in one of two modes:

- **Standalone** (default). Each station runs on its own.
- **Line**. Adjacent stations are coupled:
  - **Handshake.** Each station signals BUSY to the next station, and reads whether the downstream station is free. A station in Manual is busy; a station waiting to be filled is free.
  - **Batch transfers.** Filtration pump P102 fills Mixing tank B201, Mixing pump P202 fills Reactor tank B301, and Reactor pump P302 fills Bottling tank B401. Transfers are batches, not a continuous header.
  - **Overflow.** An overflow condition at one station is passed back up the line so upstream stations stop feeding it.
  - Each station keeps its own Start and Stop. There is no single line-wide start command at the station level, although the Control Room HMI offers linked Start Line and Stop Line controls.
  - A simulation speed change in Line mode applies to all linked stations, which share one simulation clock.

The **Full Plant** 3D view shows all four stations side by side with the hoses between them.

## PID control loops

Three stations expose closed-loop PID control, and their tuning parameters are on the Modbus map:

| Station | Loop | Controlled variable | Modbus tuning registers |
|---|---|---|---|
| Mixing | FIC201 | Proportioning flow through pump P201 | `SetPoint`, `PID_Kp`, `PID_Ki`, `PID_Kd` |
| Reactor | TIC301 | Temperature in reactor tank B301 | `SetPoint`, `PID_Kp`, `PID_Ti_s`, `PID_Tv_s` |
| Bottling | B402 level | Level in metering tank B402 | `SetPoint`, `PID_Kp`, `PID_Ti_s`, `PID_Tv_s` |

Filtration is sequence-controlled, with flow-based alarms (filter alarm and low-flow alarm) instead of a PID loop.

The station HMI faceplates show the loop's process value, setpoint and output, the mode, and trends. On the Reactor faceplate the recipe temperature profile is drawn as bars per step next to the live temperature trend.

## WebSocket state synchronization

Browser clients connect to `/ws?station=filtration`, `mixing`, `reactor` or `bottling`. A client that does not name a station attaches to Filtration. The Full Plant view opens one connection per station.

- The service pushes station state to connected viewers, and viewers send operator commands and view changes back.
- Line mode changes go through the line coordinator.
- The public WebSocket feed does **not** include the list of injected faults. The physical effects of a fault still appear in the process and I/O values, which is what a trainee is meant to diagnose.
- The web viewer listens on `127.0.0.1:8765` by default, so the 3D and HMI interface stays on the machine running the simulator (or its kiosk display) and is not exposed on the SCADA network.

## Per-station Modbus TCP server isolation

Each station has its own Modbus TCP server, its own port (development) or address (Raspberry Pi), its own Unit ID and its own register map:

| Station | Development endpoint | Raspberry Pi endpoint | Unit ID |
|---|---|---|---|
| Filtration | `127.0.0.1:5020` | own Ethernet address, port 502 | 1 |
| Mixing | `127.0.0.1:5021` | own Ethernet address, port 502 | 2 |
| Reactor | `127.0.0.1:5022` | own Ethernet address, port 502 | 3 |
| Bottling | `127.0.0.1:5023` | own Ethernet address, port 502 | 4 |

This mirrors a plant where each station has its own PLC, so a SCADA project is configured with one driver or device per station. If one station's Modbus socket fails to bind, that station is logged and the others keep running.

The separation between interfaces is deliberate:

- SCADA clients reach only Modbus TCP, and see only what a real PLC would show.
- The browser clients reach the WebSocket interface on loopback.
- Instructor fault controls are on a separate, credential-protected interface.

Leaving fault state off Modbus means an external SCADA system cannot be used to read which fault an instructor injected.

Register details, scaling and error responses are in [modbus-register-map.md](modbus-register-map.md).

## HMI and alarm design

### ISA-101 High-Performance HMI

- **Control Room HMI** with a line **Overview** P&ID, one page per station, **Alarms** and **Trends** pages.
- **Station HMIs** with an AUTO | MANUAL mode switch, one transport bar for Start/Stop, and tabs for Operate, Recipes and Manual I/O. The live P&ID stays visible on the Operate and Manual I/O tabs.
- Equipment faceplates for loops such as Reactor TIC301, with Overview, Control and Limits tabs.
- Normal operation is drawn in muted grays. Strong color is reserved for running, stopped/fault and warning states, and alarm states are also shown with symbols and text.

### ISA-18.2 alarm lifecycle

The Control Room alarm model tracks, for each alarm:

- whether the condition is **active**;
- whether it has been **acknowledged**;
- whether it is **shelved** or **silenced**;
- a **priority** (for example CRIT or WARN), shown as text.

An alarm that returns to normal before it is acknowledged stays in the list until it is acknowledged. Shelved alarms are left out of the active list and the banner. The alarm banner shows the most important current alarm, with unacknowledged alarms ahead of acknowledged ones, and the summary bar shows alarm, unacknowledged and shelved counts.

Station alarm bits (for example Filtration `Filter_Alarm` and `LowFlow_Alarm`, Mixing `LowFlow_Alarm` and `Overflow_Alarm`, Reactor `TempHigh_Alarm`) are also published on Modbus, so an external SCADA system can run its own alarm configuration on them.

## Training Mode

Training Mode runs scenario scripts on the server that inject faults through the same fault path used by the instructor controls. Station models and Modbus maps are not changed by a scenario.

- **Operator track:** five scenarios. Faults include a filter clog ramp, feed pump failure, a valve stuck closed, a stuck level sensor and a Mixing flow sensor failure. The trainee finds the problem from process symptoms, marks "I found it", answers a quiz on the failed equipment, root cause and corrective action, and gets a debrief.
- **Integrator track:** six exercises. The trainee connects a SCADA client, reads tags, writes controls and checks scaling. Some exercises plant a wrong address on the tag sheet, a different scale, or a different Unit ID, so the trainee has to find the mismatch.
- Attempts are stored with track, scenario, score and time, and shown in the Training Mode history.

## SCADA integration (optional)

The simulator runs standalone with its own ISA-101 operator screens and ISA-18.2 alarm management, so a SCADA connection is optional. When an external SCADA system is used, it connects over standard Modbus TCP, with one device per station across the 4 independent Modbus TCP units.

### Ignition 8.1 Perspective

A live Ignition 8.1 Perspective project talks over Modbus TCP to the 4 independent unit IDs of the 4-station plant server, on a Raspberry Pi 5 and workstation setup. Ignition 8.1 connects through its Modbus TCP driver, with one device per station. The connection guide documents the OPC item path format and the zero-based addressing setting.

The project is built on UDT definitions:

- It uses 9 reusable Ignition 8.1 UDTs, including `AnalogTransmitter`, `MotorPump`, `Valve`, `PIDLoop` and `StationBase`, in place of an earlier flat 48-tag prototype.
- Four station instances are created under an `MLPS/` folder.
- Every OPC path is mapped from the station Modbus map files.
- Tags carry ISA-18.2 alarm settings, and historized tags use an `MLPS_History` historian provider, trended in Power Chart historian trends.
- The live project has 307 resolved tags.

### VTScada

The simulator was also tested with VTScada over standard Modbus TCP to verify clean register mapping, which shows that the register maps are vendor-neutral.

## Deployment

- **Local:** the simulator and the SCADA client run on the same computer, with Modbus on `127.0.0.1` ports 5020-5023.
- **LAN:** a second computer on the same network runs the SCADA client.
- **Raspberry Pi 5:** the simulator runs on a Pi as a self-contained bench unit, optionally with a kiosk display. Each station is presented on its own Ethernet address on port 502, and a SCADA laptop connects over Ethernet. This lets the Pi act as a distributed plant server (Raspberry Pi 5 over Ethernet/Modbus TCP), with the SCADA software running on a separate computer.

## Engineering workflow

The project is developed with **Spec-Driven AI Development**: behavior is specified first, and AI coding agents implement against that specification. The work is **test-verified**: agents usually write code and tests together, and changes are checked by an automated test suite and by review before they are merged.

The `npm test` command runs a chain of **68 test scripts**. They cover, among other areas:

- the simulation models, sequences and runtime;
- the Modbus servers and register maps, in both JavaScript and C;
- the interfaces between the service, the 3D viewer and external clients;
- faults and Training Mode;
- the station HMIs and the Control Room HMI;
- Line mode, station coupling and the Full Plant view;
- multi-station hosting, networking and kiosk operation.

---

© Rafael Cruz. All rights reserved. See [NOTICE.md](../NOTICE.md).
