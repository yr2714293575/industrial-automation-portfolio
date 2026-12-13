# Engineering Standards

This folder contains shared conventions used across projects.

## Naming and documentation

- Use consistent signal names and include plain-language comments.
- Separate physical I/O, internal states, commands, and alarms.
- Document units, scaling, normally-open / normally-closed assumptions, and signal polarity.
- Keep drawings, PLC tags, HMI tags, and I/O lists consistent.
- Record software version, PLC CPU model, module configuration, and project revision.

## Design review

Before implementation, review process sequence, operating modes, interlocks, abnormal states, restart behavior, and maintenance access. Identify safety-related functions explicitly and do not treat ordinary PLC logic as a substitute for certified safety hardware or validated safety software.

## Change control

Each meaningful revision should record date, change summary, affected files, and test impact. Never overwrite evidence in a way that hides a previous test failure.
