# Modbus TCP Register Map

Multi-Loop Process Simulator — four independent Modbus TCP servers, one per station.

This map is derived from the station map files in the private source repository (`data/modbus-default.json` for Filtration, `data/modbus-mixing.json`, `data/modbus-reactor.json`, `data/modbus-bottling.json`) and from the interface documentation that describes the shared `Line_Mode` register. Source-reference columns and hardware-specific notes have been removed; addresses, names, scales, units and meanings are unchanged.

## Connection summary

| Station | Development port (same computer) | Unit ID | Map file |
|---|---|---|---|
| Filtration | 5020 | 1 | `data/modbus-default.json` |
| Mixing | 5021 | 2 | `data/modbus-mixing.json` |
| Reactor | 5022 | 3 | `data/modbus-reactor.json` |
| Bottling | 5023 | 4 | `data/modbus-bottling.json` |

- On a development computer each station listens on `127.0.0.1` at its own port, 5020–5023.
- On the Raspberry Pi deployment each station binds its own Ethernet address and listens on port **502**, the standard Modbus TCP port, the way four separate PLCs would. Unit IDs stay 1–4.
- Use **one SCADA device/driver per station**. Do not point two stations at one socket.
- A request with the wrong Unit ID is answered with Modbus exception **11** (0x0B, gateway target failed to respond), which SCADA clients show as bad quality.

## Data format and addressing

- Every register is a **16-bit unsigned integer, big-endian**. There are no 32-bit or floating-point values, so no word-order setting is needed.
- Register value = round(engineering value × Scale), clamped to 0–65535. To display engineering units, multiply the raw value by **1 / Scale** (for example Scale 100 means divide by 100).
- **Addr** is the 0-based protocol address. **Ref** is the 5-digit Modicon reference: 0xxxx coils, 1xxxx discrete inputs, 3xxxx input registers, 4xxxx holding registers, where Ref = base + Addr + 1.
- Function codes: 01 read coils, 02 read discrete inputs, 03 read holding registers, 04 read input registers, 05 write single coil, 06 write single holding register, 15 write multiple coils, 16 write multiple holding registers.
- The simulation engine steps every 50 ms. A SCADA poll interval of about 500 ms is sufficient.

### Access rules

- **Discrete inputs** and **input registers** are read-only.
- **Command coils** (`Cmd_Start`, `Cmd_Stop`, `Cmd_Fault_Reset`) are pulses: write 1 (0xFF00 for FC 05), the command runs once, and the coil reads 0 afterwards.
- On Mixing, Reactor and Bottling the coil table also mirrors the PLC **outputs** at addresses 3–10. These are status read-backs. A write to them is acknowledged and ignored, so a SCADA client can watch the outputs but cannot force them.
- **Holding registers** in the station maps are readable and writable.
- Some analog command registers (`CV_Pump_Out`, `Fan_Control`, `Pump_Output`) accept writes only while the station is in Manual mode.

### Ranges, gaps and errors

- Each table exposes one range, from its lowest mapped address through its highest mapped address. An unused address inside that range reads 0. A write to an unmapped coil or holding register inside the range is accepted and ignored.
- A request that runs past the end of a table's range returns exception **02** (illegal data address), and the whole block fails.
- A Mode or Recipe value out of range, or a coil written with anything other than 0 or 1, returns exception **03** (illegal data value).
- A valid write that the station program refuses (for example Start in Manual, or Start with the feed tank low) is acknowledged but has no effect. `Program_Running` stays 0.

## Line_Mode (holding register 40021, every station)

`Line_Mode` is not part of any station map file. The server adds it to each station's live holding-register table at address 20.

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 40021 | 20 | `Line_Mode` | — | code | Read/Write | 0 = Standalone, 1 = Line. The same tag on Filtration, Mixing, Reactor and Bottling |

- Because of this register, the live holding-register range on every station runs from address 0 through 20. Addresses between the end of the station map and address 20 read 0, so a block read that includes 40021 succeeds. Reading 40021 on its own also works.
- A write other than 0 or 1, or a write of 1 when Line mode is unavailable (for example when only one station is running), returns exception 03 and the register stays 0.
- Station program addresses, types and meanings do not change between Standalone and Line mode.

## What Modbus does not expose

The Modbus interface shows what a real PLC would show: station I/O, analog process values, program state and alarms derived from them. Fault injection state, fault severity values, instructor credentials, simulation run/speed/reset and Manual-mode output forcing are not on the Modbus map. This keeps the SCADA side a realistic plant-floor boundary during training.

## 1. Filtration — port 5020 (development), Unit ID 1

Filtration pumps liquid from feed tank B101 through filter F101 into tank B102, and can backflush the filter with one of three flush recipes. Its station program is sequence control with flow-based alarms rather than a PID loop.

Source map: `data/modbus-default.json`.

#### Discrete inputs (FC 02, read-only)

| Ref | Addr | Name | Access | Meaning |
|---|---|---|---|---|
| 10001 | 0 | `1B1` | Read | Blow-out air pressure OK (1B1 switching output) |
| 10002 | 1 | `1B2` | Read | B101 level high |
| 10003 | 2 | `1B3` | Read | B101 level low |
| 10004 | 3 | `1B4` | Read | B102 level high |
| 10005 | 4 | `1B5` | Read | B102 level low |
| 10006 | 5 | `1B6` | Read | V103 open AND V102 down (limit switches 1B6 + 1B7 in series) |
| 10007 | 6 | `1B7` | Read | V103 closed AND V102 up (limit switches 1B8 + 1B9 in series) |
| 10008 | 7 | `2PA_FREE` | Read | Downstream station free |
| 10009 | 8 | `1M1` | Read | Blow-out air valve 1V1 on |
| 10010 | 9 | `1M2` | Read | Pump P101 on (B101 → filter) |
| 10011 | 10 | `1M3` | Read | Pump P102 on (B102 → downstream / flush) |
| 10012 | 11 | `1M4_5` | Read | V102 up and V103 closed (flush position) |
| 10013 | 12 | `1M6` | Read | V106 towards downstream station |
| 10014 | 13 | `1M7` | Read | Mixer / stirrer on |
| 10015 | 14 | — | — | Unused gap. Reads 0 |
| 10016 | 15 | `1PA_BUSY` | Read | Station busy (to the downstream station) |
| 10017 | 16 | `Program_Running` | Read | An AUTO sequence is running |
| 10018 | 17 | `Seq_Fault` | Read | Valve position not reached within 5 s. Latched |
| 10019 | 18 | `Filter_Alarm` | Read | P101 filtering (1M2 on, 1M4_5 off) and F101_Flow between 0.5 l/min and Filter_Alarm_SP for Alarm_Delay_s. Latched |
| 10020 | 19 | `LowFlow_Alarm` | Read | A commanded pump moves no water: P101 filtering with F101_Flow < 0.5 l/min, or 1M3 on with P102_Flow < 0.5 l/min, for Alarm_Delay_s |
| 10021 | 20 | `Level_Sensor_Alarm` | Read | Implausible level switches for 2 s: high on while low off (1B2 & !1B3 or 1B4 & !1B5) |

#### Coils (FC 01 read; FC 05 / 15 write)

| Ref | Addr | Name | Access | Meaning |
|---|---|---|---|---|
| 00001 | 0 | `Cmd_Start` | Write (pulse) | Start the selected AUTO mode (refused in Manual or when B101 is low / B102 full) |
| 00002 | 1 | `Cmd_Stop` | Write (pulse) | Stop: all outputs off |
| 00003 | 2 | `Cmd_Fault_Reset` | Write (pulse) | Clear latched Seq_Fault and Filter_Alarm (they come back if the cause is still there). Does not clean the filter: run a flush recipe |

#### Holding registers (FC 03 read; FC 06 / 16 write)

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 40001 | 0 | `Mode` | — | code | Read/Write | 0 Manual, 1 AUTO filter, 2 AUTO filter + downstream, 3 AUTO flush. Writing stops a running sequence |
| 40002 | 1 | `Recipe` | — | code | Read/Write | Flush recipe: 1 = A (600 mbar, 30 s), 2 = B (800 mbar, 50 s), 3 = C (1000 mbar, 90 s) |
| 40003 | 2 | `Filter_Alarm_SP` | 100 | l/min | Read/Write | Filter alarm flow limit, 0.01–6.00 l/min (3.00 is reached at about 71 % clog) |
| 40004 | 3 | `Alarm_Delay_s` | 1 | s | Read/Write | Time a condition must hold before Filter_Alarm / LowFlow_Alarm, 1–600 |

#### Input registers (FC 04, read-only)

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 30001 | 0 | `RAW_Pressure` | 6553.5 | count | Read | Blow-out air pressure (1B1) as a raw analog count: 0–65535 = 0–10 V = 0–10 bar |
| 30002 | 1 | `Filter_Pressure` | 1000 | mbar | Read | Blow-out air pressure into filter F101 (1B1), scaled: mbar = RAW_Pressure × 10000 / 65535. Non-zero only while 1M1 blows (flush recipes) |
| 30003 | 2 | `PropV_Out` | 1000 | mV | Read | Proportional-valve setpoint output, PROP_V (0–10 V = 0–2 bar) |
| 30004 | 3 | `Pressure_SP` | 1000 | mbar | Read | Blow-out pressure setpoint of the running recipe |
| 30005 | 4 | `B101_Level` | 100 | l | Read | B101 volume (simulated analog value; the station I/O has only the 1B2/1B3 level switches) |
| 30006 | 5 | `B102_Level` | 100 | l | Read | B102 volume (simulated analog value; the station I/O has only the 1B4/1B5 level switches) |
| 30007 | 6 | `F101_Flow` | 100 | l/min | Read | Forward flow through filter F101, virtual flow transmitter FT101 (digital twin only) |
| 30008 | 7 | `P102_Flow` | 100 | l/min | Read | P102 outlet flow, to the downstream station or to flush, virtual flow transmitter FT102 (digital twin only) |
| 30009 | 8 | `Step` | — | code | Read | 0 idle, 1 position, 2 filtering, 3 flush, 4 pre-blow, 5 blow, 6 park |
| 30010 | 9 | `B102_Fill_Time` | 10 | s | Read | Last B102 rise time, from P101 starting to filter with 1B5 off until 1B5 turns on. About 16 s with a clean filter, about 36 s at 80 % clog |
| 30011 | 10 | `Heartbeat` | — | s | Read | Service uptime in wall-clock seconds, mod 65536; still counts while the simulation is paused |

## 2. Mixing — port 5021 (development), Unit ID 2

Mixing doses three components from tanks B201, B202 and B203 into mixing tank B204 in recipe proportions. Flow controller FIC201 regulates the proportioning pump P201, and its setpoint and PID gains are writable over Modbus.

Source map: `data/modbus-mixing.json`.

#### Discrete inputs (FC 02, read-only)

| Ref | Addr | Name | Access | Meaning |
|---|---|---|---|---|
| 10001 | 0 | `2B1` | Read | Impeller flow sensor active |
| 10002 | 1 | `2B2` | Read | B201 high (2.7 L) |
| 10003 | 2 | `2B3` | Read | B201 low (0.5 L) |
| 10004 | 3 | `2B4` | Read | B202 low (0.5 L) |
| 10005 | 4 | `2B5` | Read | B203 low (0.5 L) |
| 10006 | 5 | `2B6` | Read | B204 high (6.0 L) |
| 10007 | 6 | `2B7` | Read | B204 low (0.05 L) |
| 10008 | 7 | `3PA_FREE` | Read | Downstream station free |

#### Coils (FC 01 read; FC 05 / 15 write)

| Ref | Addr | Name | Access | Meaning |
|---|---|---|---|---|
| 00001 | 0 | `Cmd_Start` | Write (pulse) | Start the selected AUTO recipe or transfer |
| 00002 | 1 | `Cmd_Stop` | Write (pulse) | Stop: all outputs off |
| 00003 | 2 | `Cmd_Fault_Reset` | Write (pulse) | Clear latched mixing alarms |
| 00004 | 3 | `2M1` | Read (status) | Proportioning pump P201 on. Output status mirror; a write is acknowledged and ignored |
| 00005 | 4 | `2M2` | Read (status) | Downstream pump P202 on. Output status mirror; a write is acknowledged and ignored |
| 00006 | 5 | `2M3` | Read (status) | Mixing valve V201 open. Output status mirror; a write is acknowledged and ignored |
| 00007 | 6 | `2M4` | Read (status) | Mixing valve V202 open. Output status mirror; a write is acknowledged and ignored |
| 00008 | 7 | `2M5` | Read (status) | Mixing valve V203 open. Output status mirror; a write is acknowledged and ignored |
| 00009 | 8 | `Unused` | Read (status) | Unused (not wired). Output status mirror; a write is acknowledged and ignored |
| 00010 | 9 | `IP_N_FO` | Read (status) | Conveyor output. Not coupled in Line mode. Output status mirror; a write is acknowledged and ignored |
| 00011 | 10 | `2PA_BUSY` | Read (status) | Mixing station busy. Output status mirror; a write is acknowledged and ignored |

#### Holding registers (FC 03 read; FC 06 / 16 write)

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 40001 | 0 | `Mode` | — | code | Read/Write | 0 Manual, 1 AUTO batch, 2 AUTO batch + downstream, 3 AUTO transfer |
| 40002 | 1 | `Recipe` | — | code | Read/Write | 1 A (80/10/10), 2 B (75/10/15), 3 C (75/15/10) |
| 40003 | 2 | `CV_Pump_Out` | 1000 | mV | Read/Write | P201 speed command UA1, 0–10 V. Write is Manual only |
| 40004 | 3 | `SetPoint` | 1000 | L/min | Read/Write | FIC201 flow setpoint UA2, default 3.000 L/min |
| 40005 | 4 | `Batch_L` | 1000 | L | Read/Write | Batch size for Recipe A/B/C, default 2.000 L |
| 40006 | 5 | `PID_Kp` | 1000 | V per L/min | Read/Write | FIC201 proportional gain |
| 40007 | 6 | `PID_Ki` | 1000 | V/L | Read/Write | FIC201 integral gain |
| 40008 | 7 | `PID_Kd` | 1000 | V s per L/min | Read/Write | FIC201 derivative gain |

#### Input registers (FC 04, read-only)

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 30001 | 0 | `Raw_Flow` | 6553.5 | count | Read | Flow as a raw analog count: 0–65535 = 0–10 V = 0–6 L/min |
| 30002 | 1 | `Flow_FI202` | 1000 | L/min | Read | Measured flow through FI202 |
| 30003 | 2 | `B201_Level` | 1000 | L | Read | B201 volume |
| 30004 | 3 | `B202_Level` | 1000 | L | Read | B202 volume |
| 30005 | 4 | `B203_Level` | 1000 | L | Read | B203 volume |
| 30006 | 5 | `B204_Level` | 1000 | L | Read | B204 volume |
| 30007 | 6 | `Step` | — | code | Read | 0 idle, 1 B201, 2 settle, 3 B202, 4 B203, 5 wait for 3PA_FREE, 6 transfer |
| 30008 | 7 | `Program_Running` | 1 | — | Read | Sequence running |
| 30009 | 8 | `LowFlow_Alarm` | 1 | — | Read | Dosing flow stayed under 0.5 L/min |
| 30010 | 9 | `Tank_Low_Alarm` | 1 | — | Read | Metering tank low-level abort |
| 30011 | 10 | `Overflow_Alarm` | 1 | — | Read | Hardwired overflow interlock 2K10 dropped |
| 30012 | 11 | `Seq_Fault` | 1 | — | Read | Batch sequence stopped on a fault |
| 30013 | 12 | `2K10` | 1 | — | Read | Overflow protection relay energized |

## 3. Reactor — port 5022 (development), Unit ID 3

The Reactor heats, stirs, holds and cools the batch in tank B301 according to a temperature recipe. Temperature controller TIC301 drives the heater and cooler; its setpoint and PID gains and integral/derivative times are writable over Modbus.

Source map: `data/modbus-reactor.json`.

#### Discrete inputs (FC 02, read-only)

| Ref | Addr | Name | Access | Meaning |
|---|---|---|---|---|
| 10001 | 0 | `3B1` | Read | Float switch, B301 level HIGH HIGH |
| 10002 | 1 | `3B2` | Read | B301 level high, capacitive. At least 3 L |
| 10003 | 2 | `3B3` | Read | B301 level low, capacitive (empty volume 0.3 L) |
| 10004 | 3 | `Unused_I3` | Read | Unused |
| 10005 | 4 | `Unused_I4` | Read | Unused |
| 10006 | 5 | `Unused_I5` | Read | Unused |
| 10007 | 6 | `IP_N_FI_R` | Read | Inter-station flag. Always false; no logic attached |
| 10008 | 7 | `4PA_FREE` | Read | Downstream station free |

#### Coils (FC 01 read; FC 05 / 15 write)

| Ref | Addr | Name | Access | Meaning |
|---|---|---|---|---|
| 00001 | 0 | `Cmd_Start` | Write (pulse) | Start the selected AUTO recipe or transfer |
| 00002 | 1 | `Cmd_Stop` | Write (pulse) | Stop: all outputs off, Fan_Control 0 |
| 00003 | 2 | `Cmd_Fault_Reset` | Write (pulse) | Clear latched reactor alarms |
| 00004 | 3 | `3M1` | Read (status) | Heating element. Output status mirror; a write is acknowledged and ignored |
| 00005 | 4 | `3M2` | Read (status) | Cooling pump P301. Output status mirror; a write is acknowledged and ignored |
| 00006 | 5 | `3M3` | Read (status) | Empty downstream pump P302. Output status mirror; a write is acknowledged and ignored |
| 00007 | 6 | `3M4` | Read (status) | Mixer. Output status mirror; a write is acknowledged and ignored |
| 00008 | 7 | `Unused_O4` | Read (status) | Unused. Output status mirror; a write is acknowledged and ignored |
| 00009 | 8 | `Unused_O5` | Read (status) | Unused. Output status mirror; a write is acknowledged and ignored |
| 00010 | 9 | `IP_N_FO_R` | Read (status) | Inter-station flag. Always false; no logic attached. Output status mirror; a write is acknowledged and ignored |
| 00011 | 10 | `3PA_BUSY` | Read (status) | Reactor station busy. Output status mirror; a write is acknowledged and ignored |

#### Holding registers (FC 03 read; FC 06 / 16 write)

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 40001 | 0 | `Mode` | — | code | Read/Write | 0 Manual, 1 AUTO recipe, 2 AUTO recipe + downstream, 3 AUTO transfer |
| 40002 | 1 | `Recipe` | — | code | Read/Write | 1 A (20 s / 30 s, 30/32/34 °C), 2 B (15 s / 15 s, 30/34/38 °C assumed), 3 C (5 s / 20 s, 30/35/30 °C) |
| 40003 | 2 | `Fan_Control` | 1000 | mV | Read/Write | Cooler fan command, 0–10 V. Write accepted in Manual only |
| 40004 | 3 | `SetPoint` | 1000 | °C | Read/Write | Temperature setpoint, °C × 1000. Default 30.000 °C |
| 40005 | 4 | `PID_Kp` | 1000 | 1/°C | Read/Write | PID proportional gain. Demand % = 10 × (Kp·error + integral + derivative), clamped 0–100. Default 1.150 |
| 40006 | 5 | `PID_Ti_s` | 1000 | s | Read/Write | PID integral time. Default 28.000 s |
| 40007 | 6 | `PID_Tv_s` | 1000 | s | Read/Write | PID derivative time. Default 8.000 s |

#### Input registers (FC 04, read-only)

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 30001 | 0 | `Temperature` | 6553.5 | count | Read | Temperature as a raw analog count: 0–65535 = 0–10 V = 0–100 °C |
| 30002 | 1 | `Fan_Speed` | 6553.5 | count | Read | Fan speed as a raw analog count: 0–65535 = 0–10 V = 0–100 % speed |
| 30003 | 2 | `Temp_TI301` | 1000 | °C | Read | Measured temperature, °C × 1000 |
| 30004 | 3 | `B301_Level` | 1000 | L | Read | B301 volume |
| 30005 | 4 | `Heater_Duty` | 10 | % | Read | PID heater demand, percent × 10. The element itself is digital 3M1 |
| 30006 | 5 | `Step` | — | code | Read | 0 idle, 1 stirring 1, 2 heating 1, 3 stirring 2, 4 heating 2, 5 stirring 3, 6 heating 3, 7 hold, 8 wait for 4PA_FREE, 9 transfer |
| 30007 | 6 | `Program_Running` | 1 | — | Read | Sequence running |
| 30008 | 7 | `TempHigh_Alarm` | 1 | — | Read | Temperature reached 65 °C. Heater latched off |
| 30009 | 8 | `Overflow_Alarm` | 1 | — | Read | DI_00 high or 3K10 dropped. Filling and heating stop |
| 30010 | 9 | `Seq_Fault` | 1 | — | Read | Sequence stopped on a fault |
| 30011 | 10 | `3K10` | 1 | — | Read | Overflow protection relay energized |

## 4. Bottling — port 5023 (development), Unit ID 4

Bottling fills the metering tank B402 from main tank B401 under level control, then doses bottles on the conveyor. The B402 level loop's setpoint, gains and times, and the bottle count, are writable over Modbus.

Source map: `data/modbus-bottling.json`.

#### Discrete inputs (FC 02, read-only)

| Ref | Addr | Name | Access | Meaning |
|---|---|---|---|---|
| 10001 | 0 | `4B1` | Read | Ultrasonic sensor, metering tank B402 level high (comparator OK when B402 is at the current setpoint) |
| 10002 | 1 | `4B2` | Read | Proximity sensor, main tank B401 level high |
| 10003 | 2 | `4B3` | Read | Proximity sensor, main tank B401 level low |
| 10004 | 3 | `4B4` | Read | Optical sensor, bottle at conveyor start |
| 10005 | 4 | `4B5` | Read | Light barrier, bottle at filling position |
| 10006 | 5 | `4B6` | Read | Light barrier, bottle at conveyor end |
| 10007 | 6 | `IP_N_FI` | Read | Upstream-station flag. Always false; no logic attached |
| 10008 | 7 | `4PA_FREE` | Read | Downstream station free |

#### Coils (FC 01 read; FC 05 / 15 write)

| Ref | Addr | Name | Access | Meaning |
|---|---|---|---|---|
| 00001 | 0 | `Cmd_Start` | Write (pulse) | Start the selected batch or continuous recipe |
| 00002 | 1 | `Cmd_Stop` | Write (pulse) | Stop: every actuator off and Pump_Output 0 |
| 00003 | 2 | `Cmd_Fault_Reset` | Write (pulse) | Clear latched bottling alarms |
| 00004 | 3 | `4M1` | Read (status) | 4M1 (Pump P401). Output status mirror; a write is acknowledged and ignored |
| 00005 | 4 | `4M2` | Read (status) | 4M2 (Solenoid Filling Valve). Output status mirror; a write is acknowledged and ignored |
| 00006 | 5 | `4M3` | Read (status) | Conveyors 1 and 2 (one output drives both). Output status mirror; a write is acknowledged and ignored |
| 00007 | 6 | `4M4` | Read (status) | Pneumatic bottle separator. Output status mirror; a write is acknowledged and ignored |
| 00008 | 7 | `Unused_DO4` | Read (status) | Unused. Output status mirror; a write is acknowledged and ignored |
| 00009 | 8 | `Unused_DO5` | Read (status) | Unused. Output status mirror; a write is acknowledged and ignored |
| 00010 | 9 | `IP_N_FO` | Read (status) | Conveyor busy output. Follows the conveyor running. Output status mirror; a write is acknowledged and ignored |
| 00011 | 10 | `4PA_BUSY` | Read (status) | Bottling station busy. Output status mirror; a write is acknowledged and ignored |

#### Holding registers (FC 03 read; FC 06 / 16 write)

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 40001 | 0 | `Mode` | — | code | Read/Write | 0 Manual, 1 AUTO batch, 2 AUTO continuous |
| 40002 | 1 | `Recipe` | — | code | Read/Write | Recipe: 1 = A, 2 = B, 3 = C, 4 = D |
| 40003 | 2 | `Pump_Output` | 1000 | mV | Read/Write | Variable-speed pump output, 0–10 V. Write accepted in Manual only |
| 40004 | 3 | `SetPoint` | 1000 | L | Read/Write | B402 level setpoint. Continuous default 1.000 L. Batch is count × quantity |
| 40005 | 4 | `PID_Kp` | 1000 | V/L | Read/Write | B402 level proportional gain |
| 40006 | 5 | `PID_Ti_s` | 1 | s | Read/Write | B402 level integral time |
| 40007 | 6 | `PID_Tv_s` | 1000 | s | Read/Write | B402 level derivative time |
| 40008 | 7 | `Bottle_Count` | 1 | bottles | Read/Write | Bottles in this run. Batch defaults are the recipe counts. Write 1–60 to override |

#### Input registers (FC 04, read-only)

| Ref | Addr | Name | Scale | Unit | Access | Meaning |
|---|---|---|---|---|---|---|
| 30001 | 0 | `Raw_Level` | 6553.5 | count | Read | Unconditioned level sensor signal as a raw analog count, 0–65535 = 0–10 V (0–10 V = 0–3 L) |
| 30002 | 1 | `B402_Level` | 1000 | L | Read | Metering tank B402 volume |
| 30003 | 2 | `B401_Level` | 1000 | L | Read | Main tank B401 volume |
| 30004 | 3 | `Bottles_Filled` | 1 | bottles | Read | Bottles finished in this run |
| 30005 | 4 | `Step` | — | code | Read | 0 idle, 1 FillMetering, 2 WaitBottle, 3 Separate, 4 Dosing, 5 Convey, 6 RemoveBottle, 7 RecipeReady |
| 30006 | 5 | `Program_Running` | 1 | — | Read | Sequence running |
| 30007 | 6 | `Overflow_Alarm` | 1 | — | Read | Hardwired overflow interlock 4K10 dropped. 4B10 and 4B11 are not PLC inputs |
| 30008 | 7 | `4K10` | 1 | — | Read | Overflow protection relay energized |
| 30009 | 8 | `Seq_Fault` | 1 | — | Read | Sequence stopped on a fault |

## SCADA client notes

The simulator runs standalone, and a SCADA connection is optional. Any Modbus TCP SCADA/HMI can connect to the 4 independent Modbus TCP units.

### Ignition 8.1 Perspective

- Create one Modbus TCP device per station. On a development computer the host stays `127.0.0.1` and the port changes (5020-5023). On the Raspberry Pi the port stays 502 and the host address changes.
- The OPC item path has the form `[Device]Unit.AreaOffset`, for example `[Filtration]1.IR4` for `B101_Level` when **Zero-based Addressing** is on. With zero-based addressing off, the same point is `[Filtration]1.IR5`. Pick one setting and use it for every tag.
- Do not put the 5-digit reference after the area letters. `IR30005` asks for an offset the server does not have.
- A live Ignition 8.1 Perspective project (9 UDTs, including the reusable `AnalogTransmitter`, `MotorPump`, `Valve`, `PIDLoop` and `StationBase` types, with four station instances, ISA-18.2 alarm settings and historian tags) uses these maps over Modbus TCP. It has 307 resolved tags and Power Chart historian trends, and talks to the 4 independent unit IDs of the 4-station plant server.

### VTScada

- Add one Modbus TCP/IP driver per station, with the station's host, port and Unit ID (VTScada calls the Unit ID the **PLC Address**).
- Enter the tag address as the 5-digit **Ref** from the tables above, for example `30005` for Filtration `B101_Level`.
- Set each analog tag's scaling to 1 / Scale.
- The simulator was also tested with VTScada over standard Modbus TCP to verify clean register mapping.

### Any Modbus TCP client

Any client that supports FC 01-06, 15 and 16 can read and operate the stations. Start with one station and one known tag, such as Filtration `B101_Level` (30005, Unit ID 1), confirm the scaled value matches the 3D view or HMI, then add the other stations.

---

© Rafael Cruz. All rights reserved. See [NOTICE.md](../NOTICE.md).
