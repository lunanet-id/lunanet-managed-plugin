# Control, PLC/RTU and Telemetry Engineering

Implementation methods for control panels, PLC/RTU programs, operator interfaces, field protocols, telemetry and OT networks. Business & Solutions owns the target control philosophy and HLD, Design & Product UIUX owns the operator's screens (`control-room.md` in `lunanet-design-uiux`). Deepen with the current manual of the actual controller, drive and protocol.

## Invariants

- COMMAND SENT != COMMAND ACCEPTED != ACTUATOR MOVED != PROCESS CHANGED.
- LAST VALUE SHOWN != CURRENT VALUE.
- REMOTE CONTROL LOST != LOCAL CONTROL LOST. The site stays safe and operable without the center.

## 1. Inputs

Process description and equipment list; operating limits and who set them; single-line and piping or mechanical drawings; target control philosophy; safety and hazard findings; communication paths with outage history; center system and its protocol; required trend interval, alarm delay and data retention. When the safe state of an actuator is not known, ask the process or equipment owner. Engineering does not choose it alone.

## 2. I/O list and signals

One row per point: tag, description, type (DI, DO, AI, AO, pulse, serial), field device, range and engineering unit, signal, power source, normally open or closed, fail state, alarm limits with delay and deadband, scan and log interval, protocol address, panel terminal, drawing, test result.

- Scaling: `value = (raw − rawMin) / (rawMax − rawMin) × (unitMax − unitMin) + unitMin`. Test at 0, 25, 50, 75 and 100 %.
- Use 4–20 mA live zero to detect a broken loop. NAMUR NE 43 places failure below 3.6 mA and above 21 mA; confirm the transmitter follows it. A failed signal gets quality `BAD`; it is never scaled to a plausible value.
- Wire stop, limit and interlock contacts so that a broken wire gives the safe condition.
- Reserve I/O, power supply and memory: state the percentage and its basis.

## 3. Operating modes and one holder of control

1. Define the modes: `LOCAL` (at the panel or machine), `REMOTE` (center), `AUTO` (controller logic), `MAINTENANCE` or `OFF` (isolated).
2. For every actuator, exactly one source holds control at any time. The controller decides and publishes the holder; screens only show it.
3. Selection at the site has priority over the center. The center cannot take control from a person at the machine. Transfer is requested, accepted and logged with time and person.
4. Changing mode does not move an actuator by itself: the new source takes over the current position (bumpless transfer).
5. A remote command carries target, value, issuer, sequence number and expiry time. The controller checks mode, interlocks, range and expiry, answers accepted or refused with the reason, then reports position feedback. A command that arrives late is dropped, not executed.
6. Protection and emergency stop act in every mode. A bypass needs authorization, a time limit, a visible alarm and a record.

## 4. Interlocks and behavior on failure

Write a cause-and-effect table: cause, sensor and voting, delay, effect per actuator, latch or automatic reset, reset by whom, alarm, test case.

For each of these failures state detection, resulting state, what the operator sees and how operation returns: sensor failure, loss of center communication, loss of field bus, controller stop or restart, power loss and return, actuator jam or travel timeout, wrong clock.

**Loss of communication with the center.** The site detects it itself with a heartbeat and timeout. The timeout comes from how fast the process can reach a dangerous state, not from a habit value. Then:
- the controller continues in local automatic with the last approved setpoints that are still inside local limits, or moves to or holds the safe state that the hazard assessment gave for that actuator. "Hold position" is safe only when the assessment says so;
- open remote commands are cancelled;
- operation at the panel stays possible, with local measurement and alarm;
- data are stored (section 6). On return the center first reads the actual state and holder of control; no old command is sent again, and remote control is taken back by a deliberate action.

A gate, pump or valve that can endanger people needs local position and level measurement, end-of-travel and torque limits, manual operation without power, and a warning before automatic movement. Safety functions that need a defined integrity level are separated from normal control and assessed by competent persons under the applicable functional safety standard.

## 5. Protocol and polling

- Register map per device: function code, address with its counting rule (0-based in the message, often 1-based in manuals), data type, byte and word order, scale, unit, read or write, valid range. Prove byte order with a known value.
- Modbus reads at most 125 registers per request and addresses in the message start at 0. Handle exception responses, timeouts and illegal values separately. Modbus has no authentication: limit writes by network and by a list of permitted registers.
- Serial poll time: `characters × bits per character / baud`, plus device response and turnaround. An example at 9600 baud, 11 bits per character and 113 characters needs 0.13 s before the device's own delay. `Cycle = Σ(all polls) + retries`; it must be shorter than the required update time, also with one device timing out.
- Use protocols with source time stamps and event buffering between site and center where data gaps matter.

## 6. Time, storage and resend

- Keep time in UTC with a named source; show local time only on screen. Record offset and last synchronization, alarm on drift above the limit that event order needs, and mark data taken with an unsynchronized clock.
- Stamp at the source, when measured. Each record has site, tag, original time, value, unit, quality and a sequence number.
- Buffer size: `records per minute × 1440 × days of outage × bytes per record`, with reserve. Ten points per minute at 64 bytes for 7 days need about 6.5 MB. State which data are thinned first when the buffer fills; alarms and events are never the first.
- On reconnection send live data and alarms first, then the backlog at a limited rate, with the original time. The center stores by site, tag and time so that a repeated record does not count twice, and marks late data. Late alarms enter the history without sounding as new.
- Prove completeness: compare record counts and gaps per day at site and center after an outage test.

## 7. OT network and access

- Divide into zones by function and risk: control, supervision, exchange zone, business network. Allow only listed flows between them, started from the more trusted side where possible. No controller is reachable from the internet.
- Remote maintenance goes through the exchange zone with named accounts, a second factor, approval, a time limit and a session record. Vendor access is off by default.
- Keep an asset list with firmware, an offline copy of each program and configuration with its checksum, unique credentials, disabled unused ports, and a restore test on spare hardware.
- Scan actively only after a test on identical equipment; a scan can stop an old controller. General security method: `cybersecurity-contract.md`. Current OT guidance: the latest edition of IEC 62443 and NIST SP 800-82.

## 8. Change and test

Program changes: compare running program with the stored copy first, change offline, review, simulate, back up, plan the way back, load at a safe process state, test the changed function and its interlocks, store the new copy with version and reason. No online edit on a machine that can move while people are near it.

Test at least: every point end to end, every mode and transfer, every interlock from the real sensor, every failure of section 4, communication loss longer than the timeout, buffer and resend, restart after power loss, and a refused command. Stages, pass criteria and retest: `test-commissioning.md`.

## 9. Stop conditions and output

Stop the affected function when the safe state is not decided, two sources can command one actuator, an interlock cannot be tested, or the running program differs from the stored copy without an explanation. Output: I/O list, register map, mode and holder matrix, cause-and-effect table, failure behavior table, network and access list, program with version, test cases and open decisions with their owner.
