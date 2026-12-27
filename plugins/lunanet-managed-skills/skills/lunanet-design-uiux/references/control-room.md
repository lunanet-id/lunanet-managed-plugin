# Control Room and Alarm Experience

Experience method for operators who watch and control many sites: alarm list, overview, remote operation, delayed data, hand-over and video wall. It adds to `interaction-state-recovery.md` (states, confirmation), `screen-visual-data-density.md` (data) and `accessibility-human-factors.md` (human factors). Engineering owns alarm limits, control logic, interlocks and who holds control (`ot-control-telemetry.md` in `lunanet-technical-engineering`). The service owner decides the response to an alarm.

## Invariants

- ALARM = SOMETHING THE OPERATOR MUST ACT ON. An event without an action goes to the log.
- COMMAND SENT != EXECUTED. The screen shows both, separately.
- OLD VALUE WITHOUT A MARK IS A WRONG VALUE.

## 1. Know the work first

Inputs: number of operators per shift, sites and points per operator, other tasks, alarm history (count per hour, most frequent, standing for long), response instruction per alarm, consequences and time to respond, communication failures, room, light, distance to screens, language and terms. When there is no history, ask Engineering for the alarm list with cause, consequence and time, and design from that. Do not invent alarms.

For each alarm, the list must say: what happened, consequence if nobody acts, action, time available, who acts. A row without an action is not an alarm. Return it to its owner.

## 2. Priority

1. Set priority from two things: the consequence and the time left to act. Not from the technical type or the wish of the equipment owner.
2. Three levels, four at most. Every level differs in color, shape, text and position; sound only for those that need interruption. Critical is rare.
3. ISA-18.2 and IEC 62682 give benchmarks per operator: about 80 % low, 15 % medium and 5 % high priority; about one alarm in 10 minutes in steady operation; more than 10 in 10 minutes is a flood. Use them to judge the design, take the limits from the current edition, and test with the real team.
4. Sort by priority, then time. The newest does not push a more serious one off the screen.

## 3. Alarm list and alarm states

- Row: priority, site, equipment, plain message, time at the source, duration, state, holder, next action. No codes without explanation.
- States: new, acknowledged and still active, returned to normal but not acknowledged, suppressed with reason and end time, out of service. Acknowledge means "I have seen it and take it", not "solved".
- Acknowledge per alarm or for a visible, limited group. No single button that acknowledges everything at all sites.
- Selecting an alarm opens the site with cause, trend around the time, related alarms, instruction and contact, without losing the list.
- Shelving has a reason, a limit in time, the name of the person, and its own visible list. It returns by itself.

## 4. When many alarms arrive at once

Design for the worst case first, for example power or network loss in a region that hits all sites of an operator.

1. Group by common cause: one parent line such as "Region North: link lost, 23 sites", with the children one step away. The relation comes from Engineering's cause list.
2. While a site is unreachable, its derived alarms are held under the parent and marked `unknown`, not `normal`.
3. Collapse repeats of the same alarm into one line with a counter and first and last time.
4. Keep a fixed area for critical alarms that no flood can push away.
5. Show that a flood is in progress, how many are hidden by grouping, and the way to all of them. Nothing is dropped silently.
6. One sound for the group, with silence that does not acknowledge.
7. After the flood: a list of what came during it and is still open.

## 5. Overview of many sites

- First screen answers in a few seconds: is everything under control, where not, what first. Calm gray and neutral for normal, color only for deviation.
- Show each site always in the same place, by region or process. Use a map only when place matters for the action; combine it with a ranked list.
- Levels: all sites, region, site, equipment. Path back is always visible.
- Site tile: name, worst active alarm, control holder, data age, communication, power. No decoration that looks like a state.
- State the total: sites reporting, delayed, lost, in maintenance. The sum equals the number of sites.

## 6. Delayed and missing data

| State | Meaning | Presentation |
|---|---|---|
| Live | within the agreed age | value |
| Delayed | older than the limit, link may work | value with age and mark, in every place it appears |
| Lost | no contact | last value muted with time, state `unknown`, no green |
| Backfilled | arrived later with original time | trend filled and marked, no new alarm sound |
| Bad or manual | sensor fault, or entered by a person | mark with source |

The age limit per value comes from Engineering. Totals and maps state how many sites are missing in them. Never draw a straight line across a gap. Show time zone and whether the time is from the source or the center.

## 7. Remote operation with consequences

1. Before the command the operator sees: site and equipment by full name, current position and data age, mode and control holder, interlocks, people or maintenance on site, expected effect.
2. Operation in two steps: select, then execute, with the target and value repeated on the button ("Open gate 3 at Station A to 40 %"). A generic "Are you sure?" does not protect. Extra authorization by a second person only for consequences where the hazard study asks for it.
3. Disabled with the reason when data is stale, control is held at the site, an interlock is active or permission is missing.
4. Then show the chain: sent, accepted or refused with reason, moving, reached, or timeout. No success message before feedback. Repeat is blocked while the state is unknown.
5. Stop is always within reach and needs no confirmation when stopping is the safe direction.
6. A command for several sites lists them, shows the result per site, and can be stopped between steps. Keep dangerous controls apart from navigation.

## 8. Local and remote hand-over

- Show the holder everywhere as text: `LOCAL: panel`, `REMOTE: name`, `AUTO`, `MAINTENANCE`. One holder.
- Request, accept, refuse and expiry are visible to both sides, with reason and time. The person at the machine decides about giving control to the center.
- After a communication loss control does not return to the center by itself. The operator sees the present state first, then asks for control.
- Shift hand-over: open alarms, shelved alarms, overrides, sites under local control, running work and notes, confirmed by the incoming operator.

## 9. Video wall

- Purpose: shared overview and coordination. Every action happens at a workstation. Do not enlarge a normal dashboard.
- Content: overall state, critical alarms, chosen map or process view, chosen camera, time. Name who selects the content and what appears automatically at a critical alarm.
- Size from distance: `character height = distance × tan(viewing angle)`. ASSUMPTION for the first layout: 20 arc minutes, which gives 29 mm at 5 m; confirm with the display ergonomics standard in force and a test from the farthest seat.
- No fast rotation of pages, no essential information in the lower part that desks hide, no burn-in of fixed bright elements. State on the wall when its data source is lost. Visitors must not see personal or security data.

## 10. Accessibility and long use

Color never alone; alarm colors reserved for alarms; contrast tested in the real light, also at night; sound level and pitch distinguishable, with a visible equivalent; full use by keyboard; text enlargement; calm motion, with flashing only for unacknowledged critical alarms and at most 3 flashes per second (WCAG 2.2 AA); consistent terms with the site panel and the instruction.

## 11. Validation

Test with operators and realistic data, not with an empty screen: one critical alarm among many low ones; regional loss with alarms from all sites; stale value during a command; refused command; simultaneous request for control from site and center; return of data after an outage; shift change; night. Measure: time to notice, correct first action, wrong site selected, missed critical alarms, understanding of data age. Set the pass limits with the service owner before the test, from the time each alarm allows.

Stop and return to the owner when an alarm has no action, the safe direction of a command is unknown, or the data age cannot be delivered. Output: alarm presentation rules, screen structure with states, command and hand-over flows, stale-data rules, wall layout, test scenarios with results, and open points per owner.
