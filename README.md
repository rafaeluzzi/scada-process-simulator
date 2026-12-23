# Multi-Loop Process Simulator

**A 4-station industrial process digital twin with fault and commissioning training tracks. Runs standalone or over standard Modbus TCP with Ignition 8.1 Perspective or any SCADA/HMI.**

By Rafael Cruz ([@rafaeluzzi](https://github.com/rafaeluzzi))

![Full Plant 3D view of the Multi-Loop Process Simulator showing the Filtration, Mixing, Reactor and Bottling stations](docs/images/01-line-3d-overview.png)

The Multi-Loop Process Simulator (MLPS) models a four-station process line (**Filtration, Mixing, Reactor, Bottling**) as a real-time digital twin. It runs standalone as an interactive 3D industrial process digital twin with its own **ISA-101** style operator screens and **ISA-18.2** alarm management. Each of the 4 stations is also exposed as a separate **Modbus TCP** server (4 independent unit IDs), so an external SCADA system connects to it the same way it would connect to plant PLCs. A SCADA connection is optional: the simulator works over standard Modbus TCP with **Ignition 8.1 Perspective** or any other Modbus TCP SCADA/HMI.

It is built for controls and SCADA training: operators can run the line, watch trends, and respond to alarms, while instructors inject realistic faults that the trainee has to find from process symptoms alone.

## Demo Video

[![Watch the Multi-Loop Process Simulator demo video: the Raspberry Pi 5 kiosk running the 3D plant next to Ignition 8.1 on a laptop](docs/images/demo-thumbnail.png)](https://github.com/rafaeluzzi/scada-process-simulator/releases/download/demo-v1/mlps-demo-1080p.mp4)

▶ **[Watch the demo video (1080p, 1:52)](https://github.com/rafaeluzzi/scada-process-simulator/releases/download/demo-v1/mlps-demo-1080p.mp4)** · [Release page](https://github.com/rafaeluzzi/scada-process-simulator/releases/tag/demo-v1)

The walkthrough covers the 3D plant, the ISA-101 operator screens, station faceplates, alarms and Training Mode, and ends with the Raspberry Pi 5 kiosk running the simulator side by side with Ignition 8.1 over Modbus TCP.

## Training Tracks

Training Mode has two scored tracks. Each attempt is stored with its track, scenario, score and time.

- **Operator track: fault troubleshooting.** Scenario scripts inject faults such as a filter clog ramp, a pump failure, a stuck valve or a failed sensor. Trainees work from the SCADA or HMI, find the problem from process symptoms alone, mark when they have found it, then answer a quiz and get a debrief.
- **Integrator track: commissioning.** Trainees connect their own SCADA client, read tags, write controls and check scaling. Some exercises plant a deliberately wrong address, scale or Unit ID on the tag sheet, so the trainee has to find the mismatch.

## What It Simulates

- **Four coupled stations, four Modbus unit IDs.** Filtration, Mixing, Reactor and Bottling each have their own process model, station program and Modbus TCP unit ID (units 1-4). In **Line mode** the stations are linked by a busy/free handshake, and product moves between them in batches: Filtration fills Mixing, Mixing fills the Reactor, and the Reactor fills Bottling.
- **ISA-101 High-Performance HMI.** A Control Room HMI shows the whole line on one overview P&ID, with station pages, trends and an alarm summary. Each station also has its own HMI with AUTO/MANUAL mode, transport controls and a live P&ID. The screens use a muted gray palette and reserve strong color for abnormal states.
- **ISA-18.2 alarm management.** Alarms carry a priority, an acknowledge state, shelving and silence, and stay listed until they are both cleared and acknowledged. Station alarm bits are also published on Modbus.
- **Live Ignition 8.1 Perspective project.** A live Ignition 8.1 Perspective project with 9 UDTs, 307 tags and historian trends talks over Modbus TCP to the 4 independent unit IDs of the 4-station plant server, on a Raspberry Pi 5 and workstation setup.
- **Continuous and discrete physics in real time.** Tank levels, flows, pressure and temperature change continuously, while level switches, valves, pumps, heaters and sequence steps behave as discrete I/O. The simulation engine steps every 50 ms.
- **Multi-loop PID control.** Mixing flow control (FIC201), Reactor temperature control (TIC301) and Bottling metering-tank level control each run a PID loop. Setpoints and tuning parameters are readable and writable over Modbus.

## System Architecture

```mermaid
flowchart LR
    subgraph MLPS["Multi-Loop Process Simulator (one Node.js service)"]
        direction TB
        PHY["4-station physics engine<br/>Filtration → Mixing → Reactor → Bottling<br/>station programs, PID loops, alarms, faults"]
        LINE["Line coordinator<br/>Standalone / Line mode, station handshake"]
        WS["Web viewer and WebSocket server<br/>127.0.0.1:8765"]
        MB1["Modbus TCP server<br/>Filtration · port 5020 · unit 1"]
        MB2["Modbus TCP server<br/>Mixing · port 5021 · unit 2"]
        MB3["Modbus TCP server<br/>Reactor · port 5022 · unit 3"]
        MB4["Modbus TCP server<br/>Bottling · port 5023 · unit 4"]
        PHY <--> LINE
        PHY <--> WS
        PHY <--> MB1
        PHY <--> MB2
        PHY <--> MB3
        PHY <--> MB4
    end
    WS <--> UI["Browser clients<br/>3D Full Plant view · Control Room HMI<br/>Station HMIs · Training Mode"]
    MB1 <--> SCADA["External SCADA (optional)<br/>Ignition 8.1 Perspective<br/>any Modbus TCP SCADA/HMI client"]
    MB2 <--> SCADA
    MB3 <--> SCADA
    MB4 <--> SCADA
```

Ports 5020-5023 are the development defaults on one computer. On the Raspberry Pi deployment each station has its own Ethernet address and listens on port 502, like four separate PLCs. The Pi can run the simulator as a distributed plant server (Raspberry Pi 5 over Ethernet/Modbus TCP), with a SCADA laptop connected over Ethernet.

More detail: [docs/architecture.md](docs/architecture.md).

## Interface & 3D Gallery

| | |
|---|---|
| ![Full Plant 3D line view](docs/images/01-line-3d-overview.png) | ![Control Room HMI overview](docs/images/02-hmi-control-room.png) |
| **Full Plant 3D view**: all four stations in one scene, Filtration to Bottling. | **Control Room HMI overview**: ISA-101 style line P&ID with live levels, flows and temperature. |
| ![Reactor station faceplate](docs/images/03-station-faceplate.png) | ![Active alarm in the Control Room HMI](docs/images/04-training-fault-alarm.png) |
| **Station faceplate**: Reactor TIC301 with AUTO/MANUAL, setpoint, recipe profile and trends. | **Active alarm**: Filtration F101 low filter flow shown as a warning on the P&ID, in the alarm banner and on the alarm counters. |
| ![Filtration station 3D close-up](docs/images/05-filtration-3d-live.png) | ![Bottling station 3D close-up](docs/images/06-bottling-3d-live.png) |
| **Filtration in 3D**: close-up of the running Filtration station. | **Bottling in 3D**: close-up of the running Bottling station, with a bottle on the conveyor. |

![Training Mode screen with Operator and Integrator tracks, scenario selector, and scored attempt history](docs/images/07-training-mode.png)

**Training Mode**: Operator fault-troubleshooting track, Integrator SCADA configuration track, scenario selector, and scored attempt history.

## SCADA & Industrial Standards

- **ISA-101 High-Performance HMI.** Line overview first, drill-down to station pages and equipment faceplates, muted colors for normal operation, and color, shape and text together for alarms and abnormal states.
- **ISA-18.2 alarm management.** Alarm states track active, acknowledged, shelved and silenced conditions, with priority shown in text (for example WARNING) and counts in the alarm summary.
- **Strict Modbus TCP plant-floor boundary.** SCADA sees what a real PLC would show: station I/O, analog values, program state and alarms. Fault injection state and instructor controls are not on the Modbus map, so a trainee diagnosing a fault through SCADA cannot simply read which fault was injected. The simulator runs standalone, and a SCADA connection is optional. The live integration is an Ignition 8.1 Perspective project (9 UDTs, 307 tags and historian trends) connected over Modbus TCP to the 4 independent unit IDs of the 4-station plant server on a Raspberry Pi 5 and workstation setup. It was also tested with VTScada over standard Modbus TCP to verify clean register mapping.
- **Raspberry Pi 5 deployment.** The simulator runs on a Raspberry Pi as a bench unit, with each station presented on its own address on port 502 for a SCADA laptop on the same Ethernet link.

Register details: [docs/modbus-register-map.md](docs/modbus-register-map.md).

## Documentation

| Document | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Physics and station coupling, PID loops, WebSocket synchronization, Modbus server isolation, HMI and alarm design, Ignition 8.1 UDT design, engineering workflow |
| [docs/modbus-register-map.md](docs/modbus-register-map.md) | Modbus TCP register map for all four stations, with scaling, access rules and SCADA client notes |
| [NOTICE.md](NOTICE.md) | Copyright and usage notice |

## Source Code & Evaluation Access

> Public showcase and documentation repo. Full source code or a live walkthrough is available on request for hiring managers, controls teams, and academic lab pilots.

To request access, contact Rafael Cruz on GitHub ([@rafaeluzzi](https://github.com/rafaeluzzi)) or on LinkedIn.

---

© Rafael Cruz. All rights reserved. See [NOTICE.md](NOTICE.md).
