# Building Electrical Function Inspection

Preparation, execution support and assessment of the functional worthiness of the electrical systems of a building. Engineering owns sections 1 to 7, Document & Operations section 8. The statement that a building is fit for function, its signature and its certificate belong to the authorized inspector and the authority. Who holds which competence certificate is read from the company vault.

## Invariants

- LOOKS UNDAMAGED != MATCHES THE DRAWING != WORKS AS REQUIRED. Record the three separately.
- SAMPLE PASSED != EVERY ITEM INSPECTED.
- NO MEASUREMENT != MEASUREMENT PASSED. Never fill in a reading that was not taken.

## 1. Basis

1. Classify the building: function, complexity, height and number of floors, permanence, occupancy, new or existing, and first certificate or renewal. The items to inspect depend on this.
2. Find the rules in force on the day of use, in this order: building law and its implementing regulation, the ministerial rule and form for functional worthiness with its amendments, regional rule, electricity safety, workplace electrical and lightning safety, fire protection, then the national standards they name. For each, note title, number, edition or amendment, status, official source and date checked. Legal & Compliance settles status or conflict. When the status cannot be confirmed, write `UNVERIFIED` and continue with the inspection work that does not depend on it.
3. Take the form from the rule. If it has no field for a system in section 3, add an annex instead of leaving the system out.
4. The scope of the electrical inspector follows the national competence standard for that role. In it, "protection system" means lightning protection and earthing; fire protection has its own inspector and is examined jointly at the interfaces.

## 2. Documents and access

Request: previous certificate and report, as-built drawings and single-line diagram, load data, equipment list, manuals, operating certificates of the installation, maintenance and test records, incident and modification history, fire and evacuation drawings. Compare the drawing date with later modifications.

A missing or outdated as-built drawing is a finding, not a reason to guess. Sketch the actual state for the inspected part, mark it as an inspection sketch, and require the owner to produce the drawing.

## 3. Systems and checks

| System | Visual | Conformity with drawing and specification | Measurement and function |
|---|---|---|---|
| Power source: utility intake, transformer, generator, transfer switch, UPS, battery, solar | heat marks, leaks, corrosion, access, ventilation, warning signs | ratings, connections, protection settings, interlocks | voltage, current and balance, thermal image under load, start and transfer time, autonomy at actual load |
| Distribution: panels, feeders, final circuits, sockets | damage, missing covers, overloaded or improvised wiring, labels, penetrations | device rating against cable, circuit list, separation | continuity, insulation, fault loop, residual-current device, load current, terminal temperature |
| Earthing and bonding | corrosion, loose or missing bond | layout, conductor size, bonding of metal parts | electrode resistance, continuity of bonds |
| Lightning protection | air terminals, down conductors, test joints, surge devices | layout, protection level, added roof equipment | earth resistance, continuity, surge device status |
| Communication and data | racks, cable support, power, cooling | as-built, separation from power | link test, coverage or service test per function |
| Public address and voice alarm | speakers, amplifiers, batteries | zones, priority of emergency message | level and intelligibility per zone, backup supply, takeover from background music |
| Fire detection and alarm | detectors, call points, panel state, isolated zones | zones, type and spacing, cause-and-effect list | trigger a sample per zone, signal at the panel, sounders, interfaces, battery duration, jointly with fire protection |
| Security: intrusion, access control, video | device condition, tamper, enclosure | locations, coverage, door release on alarm | event per device type, recording, escape doors open on alarm and power loss |
| Building automation | controllers, field devices | points list, sequences | sample of points end to end, alarms, manual override, behavior on lost controller or network |
| Lighting, including emergency and exit lighting | broken units, blocked signs | type, circuit, emergency units | illuminance on the working plane, emergency level and duration, automatic change-over |

Test methods and electrical limits: `electrical-power.md` section 9 and the standard it names. Take every other limit from the rule or standard of that system, and write its source beside the reading. Without a source, record the reading as information and the criterion as open.

## 4. How many items to inspect

- Inspect all of these: intake, main and distribution panels, each emergency source and transfer switch, main earthing point, lightning test joints, fire alarm panel, and any item with an earlier finding.
- Sample only items that repeat: final circuits, sockets, luminaires, detectors, speakers. Use the number set by the regulation, authority or contract. If none is set, choose the plan and state its basis with `test-commissioning.md` section 4. A form with rows for samples 1, 2 and 3 is a layout, not a sample size.
- Split each population by floor, age, environment and use, and draw at random within each group. Note location and identity of every sampled item.
- One dangerous defect, or more defects than the plan allows, means inspecting that whole group.

## 5. Working in an occupied building

1. Agree the plan with the building manager: areas, times, escorts, systems out of service, occupants to inform, and who may restore.
2. Tests of generator, transfer switch, UPS, alarm and emergency lighting can interrupt services. For each: impact, sensitive loads (medical, server, lift, pump), time window, notice, way back, and a person at the restart point. Inform the alarm receiver and the fire service contact before an alarm test, and confirm restoration after it.
3. Do not begin a test that has no recovery when it fails. Record it as `NOT TESTED` with the reason and the condition for doing it. Never disconnect a protective or earthing conductor of an energized installation to measure it: use a method that leaves it connected, or isolate the installation first.
4. Isolation, live measurement and access: `field-work-safety.md`.
5. Record instrument, serial number, calibration validity, and prove its function before and after use. A reading from an instrument with expired calibration does not count as evidence.

## 6. Grading

Use two separate scales.

- **Condition of the component**, with the words of the applicable form, for example none, light, moderate or severe damage. Take the definition from the rule.
- **Priority of the finding**, set by consequence. This scale is the method of this file:
  - `P1` immediate danger to people or fire: tell the manager at once, recommend isolation of that part, and confirm in writing the same day;
  - `P2` a safety function or legal requirement is not met, without immediate danger: correct before the certificate or by an agreed date with interim protection;
  - `P3` deviation or deterioration that does not affect safety now: maintenance plan;
  - `P4` documentation gap or improvement.

A component without visible damage can still carry a `P1` finding, such as a residual-current device that does not trip.

## 7. Findings, correction and re-inspection

One finding has: number, location and item, system, evidence (photo, reading, instrument), criterion with source, condition grade, priority, risk, corrective action, responsible party, due date, result of re-inspection with new evidence, status. Separate the observation from its cause; the cause stays open until proven.

After correction repeat the failed check and the checks that the repair could affect. Close the finding only on evidence from the re-inspection. An invoice or photo of new parts alone does not close an electrical finding.

## 8. Report (Document & Operations)

1. Identity: building, owner, manager, classification, dates, team and role, purpose.
2. Basis: rules and standards with status and date checked, documents received and missing.
3. Method: scope, sampling with population, size and basis, instruments and calibration, limits and items not tested.
4. Results per system and floor, in the three separate columns: visual, conformity, measurement and function.
5. Findings by priority, corrections and re-inspection.
6. Summary: which systems meet their criteria, which do not, and what stays unproven. The conclusion on functional worthiness is a separate field, left for the authorized inspector.
7. Annexes: completed forms, raw readings, photos with location, sketches, calibration evidence, drawing list.

Every statement in the summary points to a finding or a reading. Draft and reviewed versions carry a revision; the signed version is frozen with its annexes.

## 9. Stop conditions and output

Stop the affected part on immediate danger, missing isolation, an unknown source feeding the circuit, refused access, or a test without recovery. Output: inspection plan, checklists per system, sampling table, finding register, report draft, and the list of decisions and signatures that remain with the authorized persons.
