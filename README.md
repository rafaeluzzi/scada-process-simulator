# Multi-Loop Process Simulator

**A 4-station industrial process digital twin and SCADA training environment.**

By Rafael Cruz ([@rafaeluzzi](https://github.com/rafaeluzzi))

![Full Plant 3D view of the Multi-Loop Process Simulator showing the Filtration, Mixing, Reactor and Bottling stations](docs/images/01-line-3d-overview.png)

The Multi-Loop Process Simulator (MLPS) models a four-station process line — **Filtration → Mixing → Reactor → Bottling** — as a real-time digital twin. It renders the line in interactive 3D, provides its own ISA-101 style operator screens, and exposes each station as a separate **Modbus TCP** server, so an external SCADA system such as **VTScada** or **Ignition 8.1** connects to it the same way it would connect to plant PLCs.

It is built for controls and SCADA training: operators can run the line, watch trends, and respond to alarms, while instructors inject realistic faults that the trainee has to find from process symptoms alone.

## Demo Video

[![Watch the Multi-Loop Process Simulator demo video: the Raspberry Pi 5 kiosk running the 3D plant next to Ignition 8.1 on a laptop](docs/images/demo-thumbnail.png)](https://github.com/rafaeluzzi/scada-process-simulator/releases/download/demo-v1/mlps-demo-1080p.mp4)

▶ **[Watch the demo video (1080p, 1:52)](https://github.com/rafaeluzzi/scada-process-simulator/releases/download/demo-v1/mlps-demo-1080p.mp4)** · [Release page](https://github.com/rafaeluzzi/scada-process-simulator/releases/tag/demo-v1)

The walkthrough covers the 3D plant, the ISA-101 operator screens, station faceplates, alarms and Training Mode, and ends with the Raspberry Pi 5 kiosk running the simulator side by side with Ignition 8.1 over Modbus TCP.

## What It Simulates

- **Four coupled stations.** Filtration, Mixing, Reactor and Bottling each have their own process model and station program. In **Line mode** the stations are linked by a busy/free handshake, and product moves between them in batches: Filtration fills Mixing, Mixing fills the Reactor, and the Reactor fills Bottling.
- **Continuous and discrete physics in real time.** Tank levels, flows, pressure and temperature change continuously, while level switches, valves, pumps, heaters and sequence steps behave as discrete I/O. The simulation engine steps every 50 ms.
- **Multi-loop PID control.** Mixing flow control (FIC201), Reactor temperature control (TIC301) and Bottling metering-tank level control each run a PID loop. Setpoints and tuning parameters are readable and writable over Modbus.
- **ISA-101 High-Performance HMI.** A Control Room HMI shows the whole line on one overview P&ID, with station pages, trends and an alarm summary. Each station also has its own HMI with AUTO/MANUAL mode, transport controls and a live P&ID. The screens use a muted gray palette and reserve strong color for abnormal states.
- **ISA-18.2 alarm lifecycle.** Alarms carry a priority, an acknowledge state, shelving and silence, and stay listed until they are both cleared and acknowledged. Station alarm bits are also published on Modbus.
- **Training Mode with fault injection and scoring.** Scenario scripts inject faults such as a filter clog ramp, a pump failure, a stuck valve or a failed sensor. Trainees work from the SCADA or HMI, mark when they have found the problem, then answer a quiz and get a debrief. Each attempt is stored with its score and time. A second **Integrator** track has trainees connect and configure their own SCADA tags, including exercises with a deliberately wrong address, scale or Unit ID.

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
    MB1 <--> SCADA["External SCADA<br/>VTScada · Ignition 8.1<br/>any Modbus TCP client"]
    MB2 <--> SCADA
    MB3 <--> SCADA
    MB4 <--> SCADA
```

Ports 5020–5023 are the development defaults on one computer. On the Raspberry Pi deployment each station has its own Ethernet address and listens on port 502, like four separate PLCs. The Pi can run the simulator as a self-contained bench unit for hardware-in-the-loop SCADA labs, with a SCADA laptop connected over Ethernet.

More detail: [docs/architecture.md](docs/architecture.md).

## Interface & 3D Gallery

| | |
|---|---|
| ![Full Plant 3D line view](docs/images/01-line-3d-overview.png) | ![Control Room HMI overview](docs/images/02-hmi-control-room.png) |
| **Full Plant 3D view** — all four stations in one scene, Filtration to Bottling. | **Control Room HMI overview** — ISA-101 style line P&ID with live levels, flows and temperature. |
| ![Reactor station faceplate](docs/images/03-station-faceplate.png) | ![Active alarm in the Control Room HMI](docs/images/04-training-fault-alarm.png) |
| **Station faceplate** — Reactor TIC301 with AUTO/MANUAL, setpoint, recipe profile and trends. | **Active alarm** — Filtration F101 low filter flow shown as a warning on the P&ID, in the alarm banner and on the alarm counters. |
| ![Filtration station 3D close-up](docs/images/05-filtration-3d-live.png) | ![Bottling station 3D close-up](docs/images/06-bottling-3d-live.png) |
| **Filtration in 3D** — close-up of the running Filtration station. | **Bottling in 3D** — close-up of the running Bottling station, with a bottle on the conveyor. |

![Training Mode screen with Operator and Integrator tracks, scenario selector, and scored attempt history](docs/images/07-training-mode.png)

**Training Mode** — Operator fault-troubleshooting track, Integrator SCADA configuration track, scenario selector, and scored attempt history.

## SCADA & Industrial Standards

- **ISA-101 High-Performance HMI.** Line overview first, drill-down to station pages and equipment faceplates, muted colors for normal operation, and color, shape and text together for alarms and abnormal states.
- **ISA-18.2 alarm management.** Alarm states track active, acknowledged, shelved and silenced conditions, with priority shown in text (for example WARNING) and counts in the alarm summary.
- **Strict Modbus TCP plant-floor boundary.** SCADA sees what a real PLC would show: station I/O, analog values, program state and alarms. Fault injection state and instructor controls are not on the Modbus map, so a trainee diagnosing a fault through SCADA cannot simply read which fault was injected. The integration has been tested with VTScada (one driver per station) and with Ignition 8.1, including an Ignition 8.1 UDT design that is built but not yet merged.
- **Raspberry Pi 5 deployment.** The simulator runs on a Raspberry Pi as a bench unit, with each station presented on its own address on port 502 for a SCADA laptop on the same Ethernet link.

Register details: [docs/modbus-register-map.md](docs/modbus-register-map.md).

## Documentation

| Document | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Physics and station coupling, PID loops, WebSocket synchronization, Modbus server isolation, HMI and alarm design, Ignition 8.1 UDT design, engineering workflow |
| [docs/modbus-register-map.md](docs/modbus-register-map.md) | Modbus TCP register map for all four stations, with scaling, access rules and SCADA client notes |
| [NOTICE.md](NOTICE.md) | Copyright and usage notice |

## Source Code & Evaluation Access

> **The full source code and runnable builds are maintained in a private repository.**
>
> They are **available on request for hiring managers, controls engineers, and academic pilot evaluations.**

To request access, contact Rafael Cruz on GitHub ([@rafaeluzzi](https://github.com/rafaeluzzi)) or on LinkedIn.

---

© Rafael Cruz. All rights reserved. See [NOTICE.md](NOTICE.md).
