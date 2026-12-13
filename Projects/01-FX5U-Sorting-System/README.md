# 01 — FX5U Multi-station Conveyor Sorting System

**Platform:** Mitsubishi FX5U / GX Works3  
**Verification:** Not yet verified; evidence will be added as work is completed.  
**Purpose:** Develop a complete small-scale sorting-cell project from process requirements through electrical design, PLC logic, simulation, and test documentation.

## 1. Functional scope

- Conveyor start/stop and run-state management.
- Workpiece presence and position detection.
- Sorting decision and pneumatic cylinder actuation.
- Automatic / manual modes with mode-transition rules.
- Cylinder extend/retract confirmation and timeout handling.
- Emergency-stop interface assumptions, restart inhibition, alarms, and fault reset.

Safety functions must be designed and validated separately according to applicable standards. A simulated PLC interlock is not a certified safety function.

## 2. Deliverables

| Section | Planned evidence |
|---|---|
| Requirements | Process description, sequence, operating modes, fault list |
| Architecture | Functional block diagram, state model, sequence chart |
| Electrical design | EPLAN schematics, terminal plan, cable / device list, BOM |
| Layout | AutoCAD equipment and panel layout where useful |
| PLC program | GX Works3 project, device comments, program structure |
| Simulation | Simulator setup, I/O forcing table, scene screenshots if available |
| Testing | Test cases, expected / actual results, defect log |

## 3. Initial I/O concept

Create the definitive I/O list before implementation. Candidate signals include Start, Stop, Reset, Auto/Manual selector, workpiece sensor, cylinder retracted/extended sensors, conveyor output, and solenoid outputs. Addresses must be assigned to the selected FX5U hardware and documented in the I/O template.

## 4. Test scenarios

1. Normal start, workpiece detection, and sorting cycle.
2. No workpiece detected.
3. Cylinder fails to reach extend confirmation before timeout.
4. Cylinder fails to return.
5. Stop request during each process state.
6. Mode change while automatic cycle is active.
7. Power-up / reset behavior and prevention of unintended restart.

## 5. Completion checklist

- [ ] Requirements and sequence approved
- [ ] I/O list completed
- [ ] Electrical drawings reviewed
- [ ] PLC program compiled
- [ ] Logic simulation evidence captured
- [ ] Test cases executed and results recorded
- [ ] Known limitations documented

Do not claim physical commissioning until a real hardware test has been performed.
