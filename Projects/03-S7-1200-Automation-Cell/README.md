# 03 — S7-1200 Integrated Automation Workstation

**Platform:** Siemens S7-1200 / TIA Portal  
**Verification:** Planned.  
**Purpose:** Build a small integrated workstation emphasizing maintainable PLC structure, HMI operation, and industrial communication.

## Functional scope

- Operating modes, sequence control, permissives, and alarms.
- Structured program organization using suitable OB, FB, FC, and DB blocks.
- LAD and/or SCL implementation with documented design choices.
- HMI overview, manual controls, alarm display, and diagnostics.
- PROFINET device / connection configuration where supported by the selected setup.
- PLCSIM logic verification; Factory I/O scene verification if available.

## Deliverables

- Process description and functional design.
- Hardware configuration and network topology.
- I/O list and tag naming convention.
- PLC block architecture and source project.
- HMI screen captures and tag / alarm list.
- Simulation setup and reproducible test cases.

## Test scenarios

- Normal automatic sequence.
- Manual operation and permissive rejection.
- Sensor disagreement / missing feedback.
- Communication or device fault behavior where simulated.
- Alarm acknowledgement and recovery.
- Restart behavior after STOP / RUN or simulated power interruption.

## Completion checklist

- [ ] TIA Portal project
- [ ] Hardware and network configuration
- [ ] PLC blocks and tag documentation
- [ ] HMI screens
- [ ] PLCSIM tests
- [ ] Scene simulation (if used)
- [ ] Test report and limitations
