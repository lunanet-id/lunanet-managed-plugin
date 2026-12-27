# Design-Build Schedule

Schedule and control method for projects in which one contract covers design, fabrication, installation and commissioning of panels, power, control and similar systems. It uses the logic and calendar rules of `planning-and-critical-path.md`, the contract dates of `bid-workplan-calendar.md` and the site control of `field-rollout.md`. Technical design, durations of tests and readiness are facts of their owners.

## Invariants

- DRAWING SUBMITTED != DRAWING APPROVED FOR CONSTRUCTION.
- MATERIAL ORDERED != MATERIAL ON SITE. PANEL FABRICATED != FACTORY TEST PASSED.
- INSTALLATION FINISHED != ALLOWED TO ENERGIZE.

## 1. Inputs

Contract scope, dates, review periods, milestones and damages; deliverable list with drawings; approver per document; long-lead items with written supplier time; supply application state with the electricity company; permits and access; interfaces with other contractors; test stages and conditions; calendars, rain season, holidays and outage windows; partners and their capacity.

Each duration carries its basis: `CONTRACT`, `SUPPLIER QUOTE`, `REGULATION OR PROVIDER`, `MEASURED`, `ESTIMATE` with quantity and rate, or `ASSUMPTION`. An assumption gets an owner and a date for confirmation, and is visible in the schedule. Without a basis give the sequence and leave the duration open.

## 2. Chain of the work

`Survey and data → basis of design → calculation and drawings → review cycle → approval for construction → order of long-lead items → shop drawings → fabrication → factory test → delivery → installation → dead tests → supply and operating certificate → energization → site test → integrated test → performance test → handover → defects period`

Split it per system and area, so that one late approval holds only its own part. Civil works, foundations, cable routes and network run in parallel where their inputs are final.

## 3. Drawing review cycle

1. List every document with number, purpose, reviewer, approver and the activity that waits for it. Order them by need date.
2. One cycle = preparation + internal check + transmission + review period of the contract + answer to comments + second review. Plan at least the cycle that the contract describes, and one return for documents with a history or risk of comments. State the assumed number of returns.
3. Dates: `need date of the approval = start of the activity that uses it − ordering or preparation time`. Count back from there to the latest submission.
4. Review results have a consequence: approved, approved with comments (which work may start), revise and resubmit, rejected. Only the approved revision goes to the workshop and the site.
5. Limit how many documents reach a reviewer at once, against his capacity.
6. Silence is approval only when the contract says so. Record the date received and the reply, and send reminders before the period ends.
7. Starting fabrication before approval is a decision with a named risk owner, not a schedule trick.

## 4. Procurement, fabrication and delivery

- Long-lead list: transformer, generator, switchgear, circuit breakers, drives, UPS and battery, controller, special sensors, imported goods. Per item: approved data sheet, order date, manufacturer's time, factory test, export and import, transport, customs, storage, need date, float.
- Fabrication milestones: material complete, enclosure, assembly, wiring, internal test, factory test, correction, release for shipment. Ask for evidence per milestone, not a percentage.
- Factory test needs approved drawings, test plan, program version and witnesses; plan the notice period and correction time.
- Check at arrival, storage conditions, shelf life of batteries, lifting equipment and road limits.

## 5. Electricity supply and operating certificate

1. Name who applies and holds the contract with the electricity company, normally the owner of the site. Fix this before the plan.
2. Steps with their own dates: load and single-line diagram final, application, survey by the provider, offer and payment, network extension or substation by the provider, installation of the customer side by the partner, inspection by an accredited body, operating certificate (SLO), supply agreement, meter and connection, energization.
3. Take the required documents, order and service times from the regulation and the provider's official channel on the day of planning, and record the date. Ask the regional office in writing for the network extension: it often decides the time. Until there is an answer it is an open external dependency with a range, not a date.
4. The certificate depends on completed installation, as-built drawing and test records. Correction and repeat inspection need time.
5. Energization has these predecessors: certificate and supply, dead tests passed, protection set, safety plan and permit, written release by the authorized person, communication to all contractors. Temporary supply for tests is a separate, protected solution with its own approval.

## 6. Interfaces with other contractors

One line per interface: subject, physical point, giver, receiver, information or work, need date, agreed date, evidence, state. Typical: foundation and conduits, openings, building power, network and address data, control points of others' machines, crane and access, shutdown, water level or gate operation. Both sides confirm the date. An interface without a giver goes to the employer as a decision, with the date on which it starts to delay the work.

## 7. Tests in the schedule

- Factory, site, integrated and performance tests are separate activities with entry conditions as predecessors (`test-commissioning.md` in `lunanet-technical-engineering`). Include witnesses, instruments, correction and retest.
- Integrated test waits for the last needed station, network and center, not for the average.
- The performance test has a fixed length from the contract. It cannot be shortened by adding people. Show what happens to the end date when it has to restart.
- Training, manuals, spares, as-built drawings and certificates have activities with dates before taking-over, not after it.

## 8. Analysis and control

1. Calculate the critical path and every path with little float: approval, long-lead item, supply connection and performance test are the usual candidates. Say which one governs and why.
2. Test three cases: one extra review return, late long-lead item, late supply connection. Give the change of the end date and the preventive action.
3. Compare milestone payments with the real state: progress by approved documents, passed tests and installed quantities. Finance uses the dates for cash flow.
4. Weekly look-ahead with the constraint of each activity: approval, material, access, people, permit, outage. An activity with an open constraint is not promised.
5. When a delay arises, record the cause, the date noticed, the affected activity and the notice period of the contract. Legal judges the claim.
6. Recovery options with their cost and risk: partial approval by area, temporary supply, alternate equipment after Solution and Engineering agree, second crew, changed order of sites. Leaving out a test or a safety step is not an option.

## 9. Checks, stop conditions and output

Check: every deliverable has an activity; every drawing has a user; no fabrication before approval without a decision; energization has all its predecessors; the end includes the performance test; each duration has a basis; calendars are right; no open interface on the critical path without an owner.

Hold a promised date while the approval period, the long-lead time or the supply date is unknown and governs. Give the sequence, a range with the assumptions, and the question that closes it.

Output: schedule with logic and basis per duration, document need list, long-lead list, supply chain with state, interface register, critical path with the three cases, and open decisions.
