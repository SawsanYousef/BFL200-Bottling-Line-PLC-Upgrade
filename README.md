# Bottling Line 2 Control System Upgrade (BFL200) — PLC & Industrial Automation Case Study
## 1. Project Overview

This repository documents the **BFL-200 Bottling Line Control System Upgrade**, an industrial automation engineering case study focused on migrating legacy relay-based control panels to a modern centralized PLC architecture, an independent Safety Relay, and an HMI Operator Panel.

The line processes, fills, and caps **330 mL PET bottles** at a rated speed of **90 bottles per minute**, engineered in strict compliance with international industrial automation and functional safety standards:

* **IEC 61131-3 & PLCopen:** Modular PLC software architecture and Ladder Diagram (LD) implementation.
* **IEC 60204-1:** Electrical equipment of machines and field wiring standards.
* **ISO 13849-1 (PL d):** Hardwired functional safety loop integration.


## 2. Mechanical Line Layout & Process Flow

Product flows sequentially from left to right across four primary electro-mechanical control stations:

1. **Infeed Conveyor (CV-101):** Variable Speed Drive (VSD, 0–10 V speed reference) regulating empty bottle flow into the line.
2. **Filler Station & Product Bowl (FL-101):** Gravity-fed filler supplied by a product bowl with an inlet solenoid valve (XV-101), continuous level transmitter (LT-101), temperature transmitter (TT-101), and high-high overflow float switch (LSHH-101).
3. **Capper Station (CP-101):** High-speed rotary capping machine (KM-103) enclosed by an interlocked safety guard door and monitored by a cap-inspection photo-eye (BS-103).
4. **Outfeed Conveyor (CV-102):** Fixed-speed conveyor (KM-102) transporting finished bottles past the batch counter photo-eye (BS-104) to packaging.


## 3. System I/O Mapping & Memory Tag Dictionary

All digital field signals operate at **24 V DC**. Critical stop and protection devices are wired **Normally Closed (NC)** to ensure fail-safe operation upon wire break (`1` = Healthy, `0` = Tripped/Fault).

### Digital Inputs (Module DI-1)

| Field Tag | Physical Address | Signal Type | Hardware Description & Electrical Logic |
| --- | --- | --- | --- |
| **KS-101** | `%I0.0` | Digital Input | Safety Relay Monitor Contact (`1` = Loop Healthy, `0` = E-Stop / Guard Door Tripped) |
| **PB-101** | `%I0.1` | Digital Input | Line Start Pushbutton (NO, `1` = Pressed) |
| **PB-102** | `%I0.2` | Digital Input | Line Stop Pushbutton (NC, `1` = Healthy / Not Pressed, `0` = Stop Requested) |
| **PB-103** | `%I0.3` | Digital Input | Master Alarm Reset / Acknowledge Pushbutton (NO, `1` = Pressed) |
| **PB-104** | `%I0.4` | Digital Input | Batch Counter Reset Pushbutton (NO, `1` = Pressed) |
| **SS-101** | `%I0.5` | Digital Input | Mode Selector Switch (`1` = Auto Mode, `0` = Manual Mode) |
| **BS-101** | `%I0.6` | Digital Input | Infeed Bottle Entry Photo-eye (`1` = Bottle Present) |
| **BS-102** | `%I0.7` | Digital Input | Filler Station Entry Photo-eye (`1` = Bottle Present) |
| **LSHH-101** | `%I0.8` | Digital Input | Bowl Overflow High-High Float Switch (NC, `1` = Level OK, `0` = High-High Overflow) |
| **VF-101** | `%I0.9` | Digital Input | Infeed VSD Drive Fault Relay Contact (NC, `1` = Drive OK, `0` = Drive Tripped) |
| **QM-102** | `%I0.10` | Digital Input | Outfeed Conveyor Overload Protection Relay (NC, `1` = Overload OK, `0` = Tripped) |
| **BS-103** | `%I0.11` | Digital Input | Capper Exit Cap Inspection Photo-eye (`1` = Cap Present) |
| **BS-104** | `%I0.12` | Digital Input | Outfeed Bottle Counter Photo-eye (`1` = Bottle Passing) |

### Digital Outputs (Module DO-1)

| Field Tag | Physical Address | Signal Type | Hardware Description & Electrical Logic |
| --- | --- | --- | --- |
| **HN-101** | `%Q0.0` | Digital Output | Pre-Start Warning Horn (24 V DC) |
| **KM-101** | `%Q0.1` | Digital Output | Infeed Conveyor VSD Enable / Interposing Relay |
| **KM-102** | `%Q0.2` | Digital Output | Outfeed Conveyor Motor Contactor |
| **KM-103** | `%Q0.3` | Digital Output | Capper Motor Contactor |
| **XV-101** | `%Q0.4` | Digital Output | Bowl Inlet Solenoid Valve (`1` = Valve Open) |
| **HL-101** | `%Q0.5` | Digital Output | Batch Complete Indicator Lamp (24 V DC) |
| **HL-102** | `%Q0.6` | Digital Output | Master Alarm Flashing Beacon (24 V DC) |

### Analogue Inputs & Outputs (Modules AI-1 & AO-1)

| Field Tag | Physical Address | Signal Type | Hardware Description & Engineering Scaling |
| --- | --- | --- | --- |
| **LT-101** | `%IW0` | Analogue Input | Product Bowl Level Transmitter (`4–20 mA` <-> `0–10,000 counts` <-> `0–500 mm`) |
| **TT-101** | `%IW2` | Analogue Input | Product Temperature Transmitter (`4–20 mA` <-> `0–10,000 counts` <-> `0–100 °C`) |
| **SC-101** | `%QW0` | Analogue Output | Infeed VSD Speed Command (`0–10 V` <-> `0–10,000 counts`) |


## 4. Modular PLC Software Architecture (IEC 61131-3)

Following the project's software design standard (`BFL200-SWD-001`), the cyclic program (`OB1_Main`, scan time target < 20 ms, watchdog 100 ms) is structured into 8 single-responsibility modular units:

| Program Unit | Block Type | Responsibility & Control Logic |
| --- | --- | --- |
| **OB1_Main** | Organization Block | Master cyclic routine executing scaling, safety, mode control, motor instances, level regulation, batch counting, and alarm handling in deterministic order. |
| **FC_InputsScale** | Function | Maps raw digital inputs to descriptive flags, scales `LT-101` (0–500 mm) and `TT-101` (0–100 °C), and flags wire-break faults (< 3.6 mA / < -250 counts) as `BAD`. |
| **FB_Safety** | Function Block | Evaluates hardware safety relay contact `KS-101` (`%I0.0`) to update global flag `xSafetyOk`. Strictly read-only; never overrides or resets the safety relay. |
| **FB_Modes** | Function Block | Manages Auto/Manual selection (`SS-101`), validates start permissives (`xSafetyOk`, `PB-102` healthy, bowl level > 200 mm), and executes the 5-second warning horn (`HN-101`) before latching `xAutoRun`. |
| **FB_Conveyor (x3)** | Reusable FB | Three instances (`inst_CV101_Conveyor`, `inst_CP101_Capper`, `inst_CV102_Outfeed`) managing start/stop interlocks, manual jogging, drive/overload faults, and batch run-out rules. |
| **FB_Filler** | Function Block | Regulates bowl inlet valve `XV-101` via hysteresis control (open < 250 mm, close >= 400 mm) with immediate overrides from float `LSHH-101`, wire-break (`xLT101_Bad`), or safety trips. |
| **FB_Batch** | Function Block | Detects rising edges (`R_TRIG`) on outfeed sensor `BS-104` to increment a retentive counter (`CTU`, preset 240), halts `CV-101` at batch completion while allowing line run-out, and illuminates `HL-101`. |
| **FB_Alarms** | Function Block | Latches hardware and process faults (`SafetyTrip`, `BowlHighHigh`, `InfeedDriveFault`, `OutfeedOverload`, `BowlLevelLow` < 200 mm, `BowlLevelHigh` > 450 mm, `WireBreakLT101`, `MissingCap`), handles `PB-103` acknowledgement once faults clear, and drives beacon `HL-102`. |


## 5. Cross-Module Signal Traceability Matrix

| Physical Source | Intermediate Flag | Producer Block | Consumer Block(s) | Driven Output / System Action |
| --- | --- | --- | --- | --- |
| **KS-101 (%I0.0)** | `xSafetyOk` | `FB_Safety` | `FB_Modes`, `FB_Conveyor`, `FB_Filler`, `FB_Alarms` | Drops all motor outputs and closes `XV-101` on safety trip. |
| **SS-101 (%I0.5)** | `xMode_Auto` / `xMode_Manual` | `FB_Modes` | `FB_Modes`, `FB_Conveyor` | Selects automatic sequence or manual jogging mode. |
| **PB-101 (%I0.1)** | `xStartReqLatch` | `FB_Modes` | `FB_Modes`, `FB_Conveyor` | Triggers 5 s horn `HN-101` (`%Q0.0`) and latches `xAutoRun`. |
| **LT-101 (%IW0)** | `rLT101_Level` / `xLT101_Bad` | `FC_InputsScale` | `FB_Filler`, `FB_Modes`, `FB_Alarms` | Controls `XV-101` (`%Q0.4`) hysteresis; triggers low/high alarms. |
| **LT-101 (< 3.6 mA)** | `xLT101_WireBreak` | `FC_InputsScale` | `FB_Filler`, `FB_Alarms` | Flags `xLT101_Bad`; locks out `XV-101`; activates beacon `HL-102`. |
| **VF-101 (%I0.9)** | `xInfeedDriveOk` | `FC_InputsScale` | `inst_CV101`, `inst_CP101`, `FB_Alarms` | Stops `CV-101` and `CP-101`; allows `CV-102` to run out line. |
| **QM-102 (%I0.10)** | `xQM102_Overload` | `FC_InputsScale` | All `FB_Conveyor` instances, `FB_Alarms` | Stops all three conveyor motors immediately; trips `HL-102`. |
| **BS-103 (%I0.11)** | `xAlarm_MissingCap` | `inst_CP101` | `FB_Alarms` | Latches missing cap fault; energizes alarm beacon `HL-102`. |
| **BS-104 (%I0.12)** | `xBatchComplete` | `FB_Batch` | `FB_Modes`, `inst_CV101`, `FB_Alarms` | Stops `CV-101` at 240 bottles; lights `HL-101` (`%Q0.5`); allows run-out. |
| **PB-103 (%I0.3)** | `xPB103_Ack` | `FC_InputsScale` | `FB_Alarms` | Resets latched alarms once the underlying fault condition clears. |


## 6. Engineering Deliverables & Verification Summary

* **Specification Audit & RFIs:** Reviewed the User Requirement Specification (URS), raised technical queries (`RFI-004` to `RFI-009`), and audited the Functional Design Specification (FDS) to resolve critical discrepancies before implementation.
* **Safety & Cause-and-Effect Verification:** Mapped emergency stop, guard door, high-high float, drive fault, overload, and batch completion stop behaviours into a verified Cause-and-Effect Matrix (CEM).
* **Factory Acceptance Testing (FAT):** Built and validated Ladder Logic control routines—verifying rising-edge batch counting, power-loss count retention, two-level tank hysteresis, dry-run protection, and alarm acknowledgement—achieving a **100% pass rate** across all test criteria.


## 7. Repository Contents

* `README.md` — Complete technical architecture, I/O mapping, modular PLC design, and traceability documentation.
* `BFL200_Technical_Package` — Detailed Ladder Diagram (LD) implementation package covering all four physical stations and eight IEC 61131-3 software units.
