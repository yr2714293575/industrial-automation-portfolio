# 02 — FX5U Multi-position Motion Control

**Platform:** Mitsubishi FX5U / GX Works3  
**Verification:** Planned.  
**Purpose:** Demonstrate a structured positioning-control application, including homing, move commands, limit handling, and diagnostics.

## Functional scope

- Axis enable / ready state and command validation.
- Homing sequence with origin sensor and travel limits.
- Absolute or relative positioning (select and document the supported mode).
- Multiple target positions and speed selection.
- Busy / done / error state handling.
- Software travel limits, timeout, stop, and reset behavior.

## Engineering deliverables

- Motion requirements and timing assumptions.
- PLC I/O list and pulse / direction or network interface definition.
- Driver and motor selection assumptions, wiring concept, and parameter record.
- GX Works3 project with clear command/state separation.
- Simulator evidence for command sequencing and fault logic.
- Hardware test report only if a compatible drive and motor are physically available.

## Verification boundary

A PLC logic simulator can verify command sequencing and interlocks, but cannot prove real motor movement, positioning accuracy, acceleration behavior, or electrical noise immunity. Those require the actual drive, motor, wiring, and measurement setup.

## Test scenarios

- Homing success and homing timeout.
- Positive and negative limit activation.
- Move to each target position.
- Invalid target / command while busy.
- Stop during motion command and reset after fault.
- Power cycle and re-homing requirements.

## Completion checklist

- [ ] Motion specification
- [ ] I/O and drive interface definition
- [ ] Homing and positioning logic
- [ ] Logic simulation
- [ ] Drive parameter documentation
- [ ] Physical axis test (only if performed)
