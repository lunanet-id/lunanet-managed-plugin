# Power and Control HLD

Target architecture for the power supply and the control of sites, stations, panels and field equipment. It extends `architecture-infra-connectivity.md` section 4 and `architecture-edge-security.md` section 2. Business & Solutions decides what must exist and why; Technical & Engineering calculates, details and proves it (`electrical-power.md`, `ot-control-telemetry.md`, `field-instrument-radio.md` in `lunanet-technical-engineering`).

## Invariants

- TARGET CAPACITY CLASS != CALCULATED RATING != INSTALLED RATING.
- AUTONOMY REQUESTED != AUTONOMY PROVEN AT END OF BATTERY LIFE.
- TWO SOURCES != REDUNDANT SUPPLY when they share one panel, cable, tank or transfer switch.

## 1. Who does what

| Subject | Business & Solutions (HLD) | Technical & Engineering | Partner |
|---|---|---|---|
| Need, operating scenarios, criticality, acceptance intent | decides with the customer | checks feasibility | |
| Source concept, redundancy, autonomy, control philosophy | decides | returns limits and alternatives | |
| Load calculation, ratings, cables, short circuit, protection, earthing, panel detail, program | gives inputs and target | owns | submits its detail for checking |
| Electrical installation | sets the boundary and the acceptance intent | requirements, technical coordination, inspection of the result | installs when the current Director Decision says so |
| Schedule, permits, contract, price | technical dependency and quantities | duration facts | offer and evidence |

LUNANET designs, coordinates, inspects and receives the result. The division for physical electrical installation is read from the current Director Decision in the company vault. A partner in the chain does not reduce the design: the HLD covers the complete power and control system.

Draw the boundary in the HLD at physical points: supplier's meter, incoming terminals, panel, field terminals, network port. For each point name both sides, who supplies, who installs, who tests and who maintains.

## 2. Inputs

Ask for these first. Each one gets value, source, date and state (`GIVEN`, `MEASURED`, `ASSUMPTION`, `OPEN`).

- Purpose of the site, consequence of an outage per function, required service hours.
- Loads per function: power, duty in a day, start behavior, voltage, growth.
- Autonomy: hours or days that each function must run without its main source, and what may be shed.
- Supply: available grid with capacity, distance and outage history, or none; fuel access and theft risk; sun data for the location with worst month and shading.
- Site: temperature, humidity, altitude, flood level, lightning, salt, space, foundation, road access, security, noise.
- Process: equipment to control, safe state of each, who may command, from where; travel time for a person to reach the site.
- Communication: available paths, their failure history, data and alarm delay needed.
- Rules, customer standards, interfaces with other contractors, maintenance capability, budget envelope.

A site without a grid cannot be sized without load, autonomy and sun data. Return the concept, the options and the sizing sheet with these cells open, and name who supplies each. Do not put example capacities in the result.

## 3. Power architecture

1. Classify functions by consequence, for example: protection and safety, control and communication, process, comfort. The class sets source, autonomy and shedding order.
2. Compare source concepts on the same basis: grid with battery; grid with generator; solar with battery; solar, battery and generator; dual feed. Criteria: autonomy, failure modes, fuel and maintenance trips, theft, noise and emissions, life and replacement, life-cycle cost inputs, time to repair.
3. State the single points of failure and which are accepted. Independence needs separate source, path, protection and switching.
4. Target sizing in the HLD is the energy and power balance: daily energy per class, peak with coincidence, autonomy, recharge time, reserve for growth and aging. Hand it to Engineering for calculation; take back the result and check that the concept still holds.
5. Define the operating states: normal, grid lost, transfer, generator running, battery low, load shed, black start, maintenance bypass. For each: what runs, for how long, who is informed, how it returns.
6. Requirements passed on: earthing concept per source, lightning and surge zones, metering points, monitoring points (voltage, current, state of charge, fuel, door, temperature), safe isolation points, spare space, access for replacement.

## 4. Control architecture and philosophy

1. Layers: field devices, controller at the site, operator panel at the site, communication, center, users. Everything needed to stay safe and to operate runs at the site; the center supervises, optimizes and records.
2. Write the control philosophy per function in this form: objective; measured values; automatic rule; limits; modes and who holds control; interlocks; safe state on loss of sensor, power, controller and communication; alarms; manual operation; data recorded.
3. One holder of control at a time, with priority at the site. The center can be lost for days without loss of safety.
4. Redundancy only where the consequence needs it: controller, power supply, sensor, communication path. State the failure it covers, the switching time and how it is tested.
5. Data: points, interval, quality, retention, time source, store and resend after an outage, interfaces to other systems.
6. Zones and trust: control network separated from the business network, remote access path, identity of users and devices.
7. Safety functions are listed separately with their hazard and the required proof. The needed integrity level comes from a hazard study by competent persons.

## 5. Acceptance intent

Write each criterion with starting condition, trigger, visible result, effect that must not occur, and proof (`need-qualification-requirements.md` section 6). Cover at least: autonomy with the real load at the agreed battery condition; transfer and return of sources; every safe state; loss and return of communication with complete data; manual operation; largest load start; alarms at the center; isolation for maintenance; availability over the agreed period. Test stages: `test-commissioning.md` in `lunanet-technical-engineering`.

## 6. Checks before handover

- Every function has a class, source, autonomy and safe state. Every load is in the energy balance once.
- Each failure (source, transfer switch, battery, controller, link, sensor) has an answer. Two failures that one event can cause together, such as flood or lightning, are examined.
- The concept is compared with a simpler one, and the reason for each added part is written.
- Numbers from Engineering are marked as such. Open inputs are visible in the HLD, on the drawing and in the quantities.

**Hold** the affected part when load, autonomy, sun data, supply capacity or the safe state is open and decides the concept; when the boundary between two parties is unclear; or when a hazard has no owner.

**Output:** need and scenarios, boundary table, block diagram of power and control, option comparison, energy balance with input states, philosophy per function, state table, requirements for Engineering and the partner, technical quantities with maturity, acceptance criteria, risks and open decisions.
