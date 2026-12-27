# Testing and Commissioning

Method for factory, site, integrated and performance tests of panels, control, telemetry, instruments, networks and similar delivered systems. Engineering owns sections 1 to 6, Project Management & Delivery section 7, Document & Operations section 8. The decision to accept belongs to the customer or the named authority.

## Invariants

- TESTED != PASSED != ACCEPTED.
- FACTORY TEST PASSED != SITE TEST PASSED. Transport, wiring and the real network come in between.
- A POINT WITHOUT EVIDENCE IS NOT TESTED, whatever the summary says.

## 1. From requirement to test

1. Build a trace table: requirement, source clause, test case, stage, evidence, result. A requirement without a test, or a test without a requirement, is settled before testing starts.
2. Each test case has: number, purpose, requirement, precondition, instrument, steps, expected result with limit and tolerance, stop value, way back, evidence, tester and witness.
3. Write the pass criterion before the test, as a number or an observable fact. "Works well" is not a criterion. Take limits from contract, specification, standard or design calculation and name the source. If none exists, ask the owner of the requirement.
4. A reading near the limit counts the instrument uncertainty: pass only when `reading + U ≤ upper limit` or `reading − U ≥ lower limit`, unless the contract gives another rule.

## 2. Stages

| Stage | Place and purpose | Typical content | Entry | Exit |
|---|---|---|---|---|
| Factory test (FAT) | workshop, before shipment | drawings and parts check, wiring, insulation and dielectric test of panels, every I/O point simulated, program logic, interlocks, screens, communication to a simulated center, restart | approved drawings and test plan, internal pre-test done | no open defect that blocks shipment; list of the rest with date |
| Site test (SAT) | each location, after installation | transport damage, installation, earthing, supply, every real sensor and actuator, calibration, local operation, communication | dead tests passed, safe access, valid instruments | station works alone and safely |
| Integrated test (SIT) | site, network and center together | end-to-end per point, time stamps, alarms, commands, loss of link, buffer and resend, power transfer, many stations at once, user roles | all involved stations passed the site test | complete function proven, also in failure cases |
| Performance test | normal operation over an agreed period | availability, data completeness, accuracy against reference, battery and solar behavior, false alarms, response time | integrated test passed, frozen configuration | figures meet the contract over the whole period |

IEC 62381 gives checklists for the first three stages of automation systems. Add product standards where they apply. For wiring and energization tests use `electrical-power.md` section 9.

**Performance figures.** Define counting before the start: period, measuring point, exclusions, treatment of partial failure. `Availability = (period − excluded time − downtime) / (period − excluded time)`. `Data completeness = valid records received / records expected`; late records that arrive with their original time count within the agreed delay. State in advance whether a failure stops the clock, extends the period or restarts it.

## 3. Order at one station

Identity and visual check, dead electrical tests, supply and protection, controller and time, inputs, outputs with the machine secured, interlocks from the real sensor, local operation, automatic mode, communication, alarms and data at the center, failure tests, restart after power loss, as-left settings and backup. Do not move an actuator before its area is clear and its stop is proven.

For many equal stations: test the first station completely as the reference, correct the design and the test cases, freeze the version, then repeat. Safety, interlock and end-to-end tests are done at every station and every point. Only repeated, low-consequence items may be sampled.

## 4. Sampling

This section is the common sampling rule; other references point here.

1. Use the plan that regulation, contract or authority sets. Otherwise choose an ISO 2859-1 plan, or a plan that must find no defect.
2. No-defect plan for a large population: `n = ln(1 − C) / ln(1 − p)`, rounded up, with C = confidence and p = defect share that must be detected. C = 95 % and p = 5 % give 59. For a small population use the exact hypergeometric calculation: 200 items with 10 possible defects need 51, and 40 items with 2 need 31.
3. C and p are a decision on risk, taken with the owner of the consequence and written down. They are not copied from an example.
4. Draw at random within groups of equal type, supplier, crew and environment. Do not let the installer choose.
5. A defect found: correct it, find its cause, and inspect the whole group that shares the cause.
6. To estimate an error rate instead: `n = z² × p(1 − p) / e²`, and for population N `n' = n / (1 + (n − 1) / N)`. Report the result with its interval.

## 5. Nonconformity and retest

- Class: `A` danger, or a required function fails: stop the affected test and do not go to the next stage; `B` required function is met only with a workaround or outside tolerance: correct before the exit of the stage or by written agreement; `C` minor: list with date. The owner of the requirement, not the tester, may accept a deviation.
- Record: number, test case, station and point, observed against expected, evidence, class, cause when proven, correction, responsible party, date, retest result.
- Retest: repeat the failed case and every case that the correction can affect. A change of program, setting, wiring or part needs an impact list first. A changed common program version means retest of the affected function on all stations that run it.
- The same case failing twice after correction stops the retest until the cause is proven. Repeating until it passes once is not a pass.
- Keep the failed result. The later pass is a new record.

## 6. Evidence per point

For each point or device: station, tag, serial number, program and configuration version, case number, expected, measured, unit, instrument with serial number and calibration validity, time, result, tester, witness, file reference (photo, trend, log, screenshot with clock). A summary count must be reproducible from the point records: `points required = passed + failed + not tested`.

## 7. Control of the tests (Project Management & Delivery)

- Schedule each stage with its entry conditions as predecessors, notice period to the witnesses, instruments, transport, outage window, and time for correction and retest. State the basis of that time.
- Gate per stage: the owner's technical result, open nonconformities by class, missing evidence, consequence for date and payment milestone, decision and decider. A witness who does not come is handled by the contract rule, not by assumption.
- Count progress by stations that finished a stage with complete evidence, not by tests begun. Report first-pass yield and repeated failures per supplier.
- A conditional pass has a list, owner, date and the effect on the next stage. Technical pass, customer acceptance and start of warranty are three separate dates.

## 8. Test records (Document & Operations)

- Dossier: approved test plan and cases, trace table, records per station in the order of section 3, calibration certificates, nonconformity register, program and settings version, signed minutes, list of open items, as-built references.
- Names and numbers follow the document register. Raw files stay unchanged with a checksum; a correction is a new revision with reason. Signatures are collected after completeness is checked: every point has a result and every attachment opens.
- The index shows for each station what is present, missing or superseded.

## 9. Stop conditions and output

Stop on danger, unexpected movement, a value past the stop limit, an unknown program version, an invalid instrument, or a missing way back. Output: test plan, trace table, cases with criteria, sampling basis, records, nonconformities, stage summary with unproven items, and the open decisions for the accepting party.
