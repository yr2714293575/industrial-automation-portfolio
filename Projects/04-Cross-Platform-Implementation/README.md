# 04 — Cross-platform Process Implementation

**Platforms:** Mitsubishi FX5U and Siemens S7-1200  
**Verification:** Planned.  
**Purpose:** Implement the same process requirements on two PLC platforms and compare engineering approaches.

## Method

This is not a line-by-line translation exercise. The process behavior, I/O semantics, operating modes, fault responses, and acceptance tests remain consistent, while program architecture follows each platform's strengths.

## Comparison dimensions

- I/O mapping and device naming.
- State-machine / sequence implementation.
- Data organization and reusable function blocks.
- Timer, counter, and edge-detection behavior.
- Motion / high-speed functions where applicable.
- HMI integration and diagnostics.
- Simulation tooling and test coverage.
- Maintainability and portability.

## Required evidence

- Shared process specification and I/O list.
- Separate FX5U and S7-1200 source projects.
- Equivalent test cases and results.
- Side-by-side architecture comparison.
- Documented differences, limitations, and lessons learned.

## Completion checklist

- [ ] Shared process requirements frozen
- [ ] Platform A implementation
- [ ] Platform B implementation
- [ ] Equivalent tests executed
- [ ] Comparison report
