# Electrical Power Engineering

Design, calculation and assessment of low-voltage power for sites, panels, control stations and buildings: loads, sources, cables, protection, earthing, drawings and the review of a partner's work. Business & Solutions owns the target power architecture (`power-control-hld.md` in `lunanet-business-solutions`), Project owns the schedule, Legal owns the applicability of law. Who performs physical installation is read from the current Director Decision on electrical installation in the company vault; whatever it says, the full design, calculation and assessment stay here. Design approval, live work and official installation inspection belong to the authorized persons.

## Invariants

- RUNNING LOAD != SOURCE RATING.
- CABLE CARRIES THE CURRENT != CABLE PROTECTED, DISCONNECTED IN TIME AND WITHIN VOLTAGE DROP.
- PARTNER CALCULATION SUBMITTED != CALCULATION CHECKED. INSTALLED != VERIFIED != ENERGIZED.

## 1. Inputs, and what to do when one is missing

Ask for: single-line diagram or site sketch; supply voltage, phases, frequency and earthing system; fault level or transformer data at the supply point; load list (quantity, output or input power, efficiency, power factor, duty, starting method and starting current, harmonic content, criticality); ambient and soil temperature, altitude, installation method, grouping and route length; required autonomy and growth; the standards and specification that bind the project.

Resolve the technical rules at their source each time: the national installation code in force, the standards that the current electricity and building regulations make mandatory, then the IEC or manufacturer document for what they leave open. Record title, edition and date checked. A missing input that decides a rating is requested by name. Give the results that do not depend on it, and leave the rating open; do not fill it with a typical value.

## 2. Load and demand

1. Input power per load: `Pin = Pout / efficiency`. Reactive power: `Q = Pin × tan(arccos PF)`.
2. Demand: multiply by the utilization factor (how hard the load runs) and the coincidence factor (how many run together). State the basis of each factor: operating sequence, measurement or the code. Without a basis use 1 and say so.
3. Add P and Q separately, then `S = √(ΣP² + ΣQ²)`. Adding kVA of loads with different power factors is wrong.
4. Current: three-phase `I = S / (√3 × U)` with U line-to-line; single-phase `I = S / U`.
5. Harmonic loads: `Irms = I1 × √(1 + THDi²)`. Third-order currents add in the neutral; check the neutral separately.
6. Energy per day: `E = Σ(P × hours)`, needed for fuel, solar and battery.
7. Balance single-phase loads over the phases and give the current per phase, not only the average.

Check: one 11 kW motor (efficiency 0.90, PF 0.86) with a 4 kW resistive load on 400 V three-phase gives 16.2 kW, 17.8 kVA and 25.6 A.

## 3. Sources

- **Transformer:** rating above the demand with stated growth and harmonic loading; impedance voltage, losses, vector group, cooling, inrush against the upstream protection.
- **Generator:** four separate checks, and the largest result governs.
  1. Running kW and running kVA after derating.
  2. Start of the largest motor while the others run: `Sstart = √3 × U × Istart`, at the starting power factor. First estimate of the dip: `x × k / (1 + x × k)` with `x` = generator transient reactance per unit and `k = Sstart / Sgenerator`. Final value from the manufacturer's sizing tool, against the dip that contactors, drives and electronics accept.
  3. Non-linear and UPS load, including battery recharge.
  4. Minimum load: long running below the manufacturer's limit harms a diesel engine.
  Derate for site altitude, air temperature and humidity with the manufacturer's curve, and name the rating class (standby, prime, continuous). Autonomy: usable tank volume / consumption at the actual load. Running kVA alone never gives a generator rating; ask for the start data, site conditions, reserve and duty first.
- **UPS:** kW and kVA of the load, topology, battery time at that load at end of battery life, recharge current on the upstream source, static and maintenance bypass, heat.
- **Transfer switch:** rated current and utilization category, short-circuit withstand with its upstream device, number of poles matched to the earthing system, mechanical and electrical interlock, start and return delays, manual operation, behavior when the second source fails during transfer.
- **Solar:** `Parray = Eday / (peak sun hours of the worst month × performance ratio)`. String limit at the lowest temperature: `Ns × Voc × (1 + βVoc × (Tmin − 25)) ≤` maximum input voltage, with βVoc per °C and negative as in the data sheet; check the operating window at the highest cell temperature. Sun data from a named dataset with its period; shading and soiling from the site.
- **Battery:** `C[Ah] = Eday × days of autonomy / (Vdc × depth of discharge × discharge efficiency)`, then correct for lowest temperature, discharge rate and end-of-life capacity from the data sheet. Check that the array or charger restores the charge within the stated number of days while feeding the load. Ventilation, temperature and fire separation follow the battery chemistry.

## 4. Cables

1. Design current `IB`; device rating `In`; corrected capacity `Iz = Itable × Π(correction factors)` for temperature, grouping, soil and depth. Require `IB ≤ In ≤ Iz`, and the device's conventional tripping current at most `1.45 × Iz` (IEC 60364-4-43).
2. Voltage drop with r and x in Ω/km at operating temperature and L in km: three-phase `ΔU = √3 × IB × L × (r × cosφ + x × sinφ)`, as a percentage of line voltage; single-phase `ΔU = 2 × IB × L × (r × cosφ + x × sinφ)`, as a percentage of phase voltage. Sum the drop from the origin to the load. IEC 60364-5-52 Table G.52.1 gives 3 % for lighting and 5 % for other uses from a public low-voltage supply, 6 % and 8 % from a private supply; the national edition or the project specification governs when it differs. Check the drop at motor start as well.
3. Short-circuit withstand of the cable: `S ≥ √(I² × t) / k`, with k from IEC 60364-4-43 for the conductor and insulation (copper: PVC 115 up to 300 mm² and 103 above it, XLPE 143). For very short clearing times use the let-through energy of the device.
4. Check: 25 A at PF 0.85 over 80 m of 6 mm² copper (r = 3.75, x = 0.08 Ω/km) drops 11.2 V, 2.8 % of 400 V.

## 5. Short circuit and protection coordination

1. Impedance chain from the source: network, transformer `ZT = (uk% / 100) × U² / Sr`, then R and X of each cable. `Ik3 = c × U / (√3 × Z)` with the voltage factor c of IEC 60909-0: maximum value for breaking capacity, minimum value for the smallest fault. A 400 kVA, 4 %, 400 V transformer gives Z = 16 mΩ and about 14.4 kA at its terminals before the factor c and the network impedance.
2. Every device has a breaking capacity at or above the maximum fault current at its position, or a combination tested by the manufacturer.
3. The smallest fault at the far end must still operate the device in the required time: `Zs × Ia ≤ U0`. Repeat this for each source. On a generator or inverter the fault current can be too small for a device chosen for the utility.
4. Coordination study: time-current curves from the load to the source on one sheet, settings per device, motor start and transformer inrush drawn in, selectivity from the manufacturer's tables. State where selectivity ends and which area then goes dark.
5. Residual-current protection, surge protection and arc-fault measures where the code requires them. Give type, rating and coordination with the upstream device.

## 6. Panels

Specify to the current IEC 61439 series: rated current and diversity factor, short-circuit withstand, enclosure protection, separation form, temperature rise with real heat loss, earthing bar, spare ways, cable entry, labels, and separation of power from control wiring. Require the design verification evidence and the routine verification report of the assembly, not only that of its components.

## 7. Earthing, bonding and lightning

- Name the earthing system (TN, TT or IT) for each source, and where neutral and earth are joined. One joint per source, also after a transfer.
- TN: `Zs × Ia ≤ U0` in the disconnection time of the code, with Zs at operating temperature. A value measured on cold conductors is lower: correct it by the method of the code in force before comparing. TT: `RA × IΔn ≤ 50 V`. Protective conductor by the k formula of section 4.
- Soil resistivity by the four-electrode method: `ρ = 2 × π × a × R`. First estimate of one rod: `R = ρ / (2πL) × (ln(8L/d) − 1)`; a 3 m, 16 mm rod in 100 Ωm soil gives about 33 Ω. The measured value decides.
- The target resistance comes from the disconnection calculation, the equipment and the standard or specification that applies. Do not quote one number for every site.
- Lightning: risk assessment, protection level, air terminals, down conductors, earth termination, equipotential bonding, and surge devices at each line that enters: power, signal and antenna. Masts and field stations need the same treatment for signal lines.

## 8. Drawings and specification

Deliver: single-line diagram with ratings, settings, fault levels and cable sizes; load schedule; cable schedule; panel layout and schematic; earthing and lightning layout; calculation report with inputs, formulas, editions and results; technical specification and bill of quantities; method and test requirements. The same tag names one item on every sheet. Numbering, revision and as-built rules: `engineering-drawing-control.md` in `lunanet-document-operations`.

## 9. Installation plan and verification tests

- Sequence: approved drawings, material check, route and support, cable pulling, termination, dead tests, protection settings, pre-energization check, energization in steps from the source, live tests, load and functional tests.
- Cable pulling: straight route `T = 9.81 × mass per metre × friction × length`; each bend multiplies it by `e^(friction × angle in radians)`; side pressure in a bend `= T / radius`. Keep tension, side pressure and bending radius within the cable data sheet.
- Terminations: matching lug and die, torque by the manufacturer with a mark and a record, phase rotation, identification at both ends.
- Dead tests first: continuity of protective and bonding conductors, insulation resistance, polarity, separation of circuits. Then live tests: fault-loop impedance (limit and temperature correction: section 7), residual-current device time and current, phase sequence, voltage, function, voltage drop where needed. Follow IEC 60364-6 or its national adoption for sequence and limits; its minimum insulation resistance for circuits up to 500 V is 1 MΩ at 500 V DC. Disconnect electronics and surge devices before the insulation test.
- Energization plan: boundary, isolation points, who gives the order, expected readings, stop values, way back. Work rules: `field-work-safety.md`. Test records and retest rules: `test-commissioning.md`.

## 10. Requirements for and assessment of the partner

1. **Before the work:** give the partner the scope boundary, drawings, specification, test list, evidence per item, hold points and the competence required per role. Ask for calculations, data sheets, shop drawings, method statement, test instruments with valid calibration and names per role.
2. **Check the design and calculation:** recompute from the inputs with sections 2 to 7 before reading the partner's result; compare; explain each difference by input, formula, edition or error. A result without inputs cannot be checked and is returned.
3. **Check the installation:** compare with the approved drawing item by item: device type and setting, cable size and route, labels, terminations, earthing, clearances. Witness the hold points and repeat a sample of the measurements with an independent instrument.
4. **Judge against criteria:** each item gets criterion with source, evidence, result `CONFORMS`, `DOES NOT CONFORM` or `NOT PROVEN`, consequence, correction and retest. A safety defect stops energization of its part.
5. Return the assessment to Project for control and to Document & Operations for the record. It is a technical assessment, not acceptance, payment approval or official certification.

## 11. Result checks, stop conditions and output

- Check units, order of magnitude and one independent route for each governing result. Compare source rating, protection, cable and panel in one table. Test the design at normal supply, each alternative source, largest motor start, maximum and minimum fault.
- Stop the affected part when the fault level, earthing system, start data or binding standard is unknown and decides the result; when a device is used above its breaking capacity; when disconnection in time is not shown; or when someone asks to skip isolation or a test.
- Output: inputs with source, assumptions labeled, calculation, governing case, selected range or rating with reserve, open inputs with their owner, drawings, and the list of items that an authorized person must approve.
