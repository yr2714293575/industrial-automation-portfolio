# Industrial Automation Engineering Portfolio

> PLC & Electrical Automation | Mitsubishi FX5U · Siemens S7-1200 · Electrical Design · HMI · Simulation

This repository documents my learning and engineering practice in industrial automation. It is organized **around complete projects**, not around individual software tools. Each project collects its requirements, architecture, electrical design, PLC logic, HMI, simulation, tests, and evidence in one place.

## Project index

| Project | Platform | Scope | Status |
|---|---|---|---|
| [01 — Multi-station conveyor sorting system](Projects/01-FX5U-Sorting-System/README.md) | Mitsubishi FX5U | Conveyor, sensors, pneumatic sorting, modes, interlocks, alarms | Planned / in development |
| [02 — Multi-position motion control](Projects/02-FX5U-Positioning-Control/README.md) | Mitsubishi FX5U | Homing, positioning, speed profiles, limits, fault handling | Planned |
| [03 — Integrated automation workstation](Projects/03-S7-1200-Automation-Cell/README.md) | Siemens S7-1200 | TIA Portal, structured PLC software, HMI, PROFINET, simulation | Planned |
| [04 — Cross-platform implementation](Projects/04-Cross-Platform-Implementation/README.md) | FX5U + S7-1200 | Same process requirements implemented on two PLC platforms | Planned |

> Status is deliberately conservative. A project is not marked complete until its files and verification evidence are actually present.

## Software and skill navigation

| Skill / tool | Where its engineering evidence belongs |
|---|---|
| Mitsubishi GX Works3 | Projects 01, 02 |
| Siemens TIA Portal | Project 03 |
| EPLAN | Each project's Electrical Design section |
| AutoCAD | Each project's layout / mechanical-interface drawings |
| HMI / WinCC | Project 03 |
| GX Simulator / PLCSIM / Factory I/O | Each project's Simulation and Testing sections |
| Excel / CSV | I/O lists, BOMs, test records, commissioning checklists |

Tools are indexes to evidence; they are not separate portfolio projects.

## Verification levels

- **L1 — Design review:** requirements, architecture, I/O allocation, drawings, and program review.
- **L2 — PLC logic simulation:** program behavior tested in a PLC simulator.
- **L3 — Equipment-scene simulation:** process behavior tested in a virtual machine / Factory I/O scene.
- **L4 — Physical hardware test:** real PLC and low-voltage I/O bench testing.
- **L5 — Site commissioning:** installation and commissioning in an actual production environment.

The current portfolio starts as a software-only learning portfolio. Each project must state exactly which levels have been completed. Simulation is not represented as physical hardware testing or site commissioning.

## Engineering workflow

1. Define process requirements and operating states.
2. Build the system architecture and I/O list.
3. Design electrical interfaces and safety-related boundaries.
4. Implement PLC state logic, interlocks, alarms, and diagnostics.
5. Add HMI operation and status where applicable.
6. Simulate normal, boundary, and fault scenarios.
7. Record test results and unresolved issues.
8. Publish source files, screenshots, and revision notes.

## Repository structure

```text
Projects/       Project-centered engineering deliverables
Docs/           Shared engineering standards and learning records
Templates/      Reusable project, I/O, and test templates
```

## About

This is a developing portfolio. Only personally completed work and verifiable evidence will be presented as completed. Vendor software names and product names are used to identify the engineering environment; this repository is not affiliated with their vendors.
