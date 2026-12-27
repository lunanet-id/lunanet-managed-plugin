# Field Work Safety

Preparation and assessment of safe work on electrical installations, at height, near water, in confined spaces and at remote sites, by own staff and partners. Engineering owns the technical isolation and method (sections 1 to 5), Project Management & Delivery the coordination (section 6), Legal & Compliance the applicable obligations and competence requirements (section 7). This file prepares and checks documents. A real permit, isolation, gas test or release to work is given only at the site, by the persons appointed for it.

## Invariants

- SWITCHED OFF != ISOLATED != PROVEN DEAD.
- PLAN WRITTEN != RISK CONTROLLED AT THE SITE.
- PERMIT ISSUED FOR ONE TASK, PLACE AND TIME != PERMIT FOR THE DAY.

## 1. Basic rule for electrical work

Work on conductors and equipment is done dead. Live work is not a standard option, and saving time or avoiding an outage is not a reason for it. When a request assumes live work, answer with the dead procedure and the planned outage, temporary supply or staged transfer that makes it possible.

An exception exists only where dead work is shown to be impossible or more dangerous, the law and the installation owner allow it, and specially authorized persons decide on their own written method. This file gives no steps for live replacement. Testing for voltage and measurement are the limited live tasks that remain; they need their own assessment, rated instruments and protection.

A panel is dead only when every supply is isolated: normal feed, generator, UPS, solar, battery, capacitor, control voltage from another panel, and back-feed. A device that opens one feed can leave its incoming terminals live. The DC side of a solar array is live in daylight, and a battery always, up to the first open disconnection point.

## 2. Hazard assessment

1. Walk the site or use current photos and drawings. List tasks step by step.
2. Per step: hazard, who can be harmed, existing control, likelihood and severity on the scale of the project, added control, remaining risk, person responsible.
3. Choose controls in this order: remove the hazard, replace, technical separation, organization, personal protection.
4. Include the site: traffic, animals, weather, lightning, flood, public access, crime, working alone, distance to a hospital, telephone coverage.
5. Repeat the assessment at the workplace before the start and when people, weather, scope or method change.

## 3. Isolation of energy sources

Prepare an isolation list: equipment, every energy source (electrical, stored, mechanical, hydraulic, pressure, gravity, water flow), isolation point, method, lock number, proof, person. Then in this order at the site:

1. Inform the users and the control center; agree the outage and what must keep running. Put remote and automatic control out of action.
2. Identify the equipment from the drawing and on the spot. Two persons confirm it.
3. Shut down in the correct order, with load removed first.
4. Isolate every source at a point that gives visible or indicated separation.
5. Lock each point and attach a tag with name, reason, date and contact. Each worker has an own lock, or a lock box for a group. Removing a fuse without securing it is not isolation.
6. Release or block stored energy: discharge capacitors, wait the time on drives and UPS, secure springs, doors, gates and loads.
7. With people clear, try to start from the local control and confirm that nothing reacts, then return the control to off.
8. Prove dead at the place of work: test the voltage detector on a known source, test all phases, neutral and earth against each other, then test the detector again. Treat the part as live until this is done.
9. Earth and short-circuit where induction, back-feed or the voltage class requires it, and screen adjacent live parts.
10. The person in charge of the installation releases the workplace in writing; the work leader accepts it.

**Return to service:** work inspected, tools counted, covers fitted, earths and locks removed by their owners in the recorded order, people clear, tests passed (`electrical-power.md` section 9), permit closed, users informed, switching on in steps with a stop person present. A lock whose owner is absent is removed only by the written procedure.

**Replacing a protective device in a panel that feeds loads** therefore needs: identify every feed, plan the outage or temporary supply for the loads, check that the new device has the right rating, breaking capacity, setting and tested fit, isolate upstream of the incoming terminals, steps 1 to 10, replace and torque, dead tests, setting, return to service, load and temperature check, update the drawing. If the upstream isolation point does not exist or cannot be locked, ask for the next one upstream, up to the supplier's isolation.

## 4. Other high-risk work

| Work | Prepare | Do not start or stop when |
|---|---|---|
| At height | avoid it first; safe access and platform, edge protection, then fall arrest with anchor and rescue plan; inspected equipment; exclusion zone below; lightning and wind limits from equipment and site | no anchor of proven strength, no way to rescue a hanging person, storm, wet or unstable structure |
| Near or above water | barrier or line, life jacket, throw line or boat, second person, water level and gate operation blocked or announced | rising level, unannounced release, darkness without light, working alone |
| Confined space | decide whether it is one; isolate inflow, energy and gas; test from outside and at several heights, continuously during work; ventilation, attendant outside, communication, rescue equipment and trained team | oxygen below 19.5 % or above 23.5 %, flammable gas above 10 % of the lower explosive limit, toxic gas above its exposure limit, attendant absent, alarm |
| Excavation and drilling | service location drawings and detection, trial hole, support, separation from traffic | unknown cable or pipe, water in the trench |
| Lifting | plan with load, radius, ground, crane and slings inspected, signal person | load over people, distance to overhead lines not secured |
| Batteries | insulated tools, no metal jewelry, ventilation, eye protection and rinse water, chemistry-specific fire response | swelling, leak, heat, hydrogen alarm |

The gas values come from the current Indonesian confined-space rule; read the rule in force before use, and use the stricter site limit where there is one. A person who has collapsed in a confined space is rescued by the equipped team, not by a colleague going in.

## 5. Permit and stop rule

- The permit names task, place, validity, persons, hazards, isolation references, tests with values, protective equipment, emergency plan, and signatures for issue, acceptance, extension and closure. One permit does not cover two conflicting jobs.
- Before the start: short briefing at the workplace, each person can state the hazard, the stop signal and the way out.
- Anyone may stop the work. It restarts after the cause is removed and the permit issuer has released it again.
- Stop for: unexpected voltage or movement, changed scope or weather, missing person or lock, alarm, damaged equipment, injury or near miss. Make safe, call help, secure the scene, report.

## 6. Coordination with the partner (Project Management & Delivery)

1. One person coordinates safety for the site and is named with a deputy. Write down who controls the area, who isolates, who issues the permit, and who may switch on again.
2. Request before mobilization: safety plan, hazard assessment and method statement per task, names with role and competence evidence, equipment inspection records, insurance and emergency plan as the contract requires, subcontractors.
3. Assess the plan against the real tasks: are all energy sources and steps covered, are controls specific, does each role have a competent person, does the rescue plan work at this site with this distance? Return a copied general plan with the gaps listed.
4. Schedule work that conflicts apart from each other: energization, lifting, work below others, and water release. Permits, outages and rescue readiness are predecessors in the schedule.
5. During the work: observation on a set interval and at each hold point, with date, place, finding, evidence, class, correction and check. A dangerous condition stops that task at once. Record also what was found in order.
6. Measure: observations closed on time, repeated findings, near misses reported, stops. A count of zero reports is not proof of safety.

The assessment by LUNANET does not take over the partner's own duty for its workers, and the partner's plan does not remove LUNANET's duty for its staff and for the interfaces.

## 7. Obligations and competence (Legal & Compliance)

1. Find the rules in force on the day of use for: general occupational safety, electrical safety at the workplace, work at height, confined spaces, lifting, construction safety management, electricity supply safety, first aid and accident reporting; then the owner's and contract rules. Check amendments, partial repeal and the official source, because single articles are repealed while the rest stays in force. Record what was checked and when.
2. Make a matrix: role, task, competence or appointment that the rule requires, evidence, validity, verified by. Cover at least: installation owner's controller, isolating person, electrical worker, permit issuer, work leader, at-height worker, confined-space entrant, attendant and gas tester, lifting operator, rescuer, safety officer. Own staff and partner staff are in the same matrix.
3. State a gap as it is, with the way to close it: another qualified person, training and certificate, or a specialist partner. Advise that a person who meets the requirement does the task until the gap is closed, and state the consequence of not doing so; the decision owner decides. A hazard of HIGH or CRITICAL impact still follows LUN-AI-001 §4.3 through the Professional that assesses it.
4. State who must report an accident, to whom, and within what period, from the rule in force.

## 8. Checks and output

Check that each energy source on the drawing appears in the isolation list, that each hazard has a control and a person, that stop conditions can be measured, and that the emergency plan names a real place and telephone number. Mark every field that only the site can fill as `TO BE COMPLETED AT THE SITE`.

Output: hazard assessment, isolation list, method statement, permit draft, competence matrix, partner assessment, and open items. None of these allows work to start.
