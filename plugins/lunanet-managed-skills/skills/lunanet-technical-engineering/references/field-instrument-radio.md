# Field Instruments, Site Security Devices and Radio

Selection, installation, calibration and evidence of field sensors, level and discharge measurement, intrusion, fire and lock devices at sites, and LoRa or cellular links. Hydraulic modelling is outside this file. Center monitoring of alarms and video: `video-surveillance-vsaas.md`. Controller, signals and data storage: `ot-control-telemetry.md`.

## Invariants

- SENSOR READS A VALUE != VALUE IS TRACEABLE TO A REFERENCE.
- LEVEL MEASURED != DISCHARGE KNOWN.
- LINK WORKS TODAY != LINK HAS MARGIN.

## 1. Choosing a sensor

1. Write the purpose first: quantity, range, needed uncertainty, response time, and the decision that depends on it.
2. Compare principles against the site: contact or non-contact, foam, sediment, floating debris, waves, vapor, temperature gradient, lightning, vandalism, access for maintenance, power. For water level: radar is hardly affected by air temperature but needs a free beam; ultrasonic needs temperature compensation; submerged pressure needs air-pressure compensation and drift checks; a float is simple but needs a stilling well; a staff gauge is the independent reference in any case.
3. Check output, supply, protection class, surge protection, certificate, service in the country, spare parts and consumables.
4. Uncertainty budget: list sensor, installation, datum, conversion, resolution and environment as standard uncertainties, then `u = √Σu²` and `U = 2 × u` for about 95 %. Take the values from certificate, data sheet or test, and name the source of each.

## 2. Installation and calibration

- Record location, elevation, orientation, distances, serial number, cable, settings and photos. Keep the beam or flow free of structures as the manual requires.
- Compare with a reference that is itself calibrated through an unbroken chain to national standards and is clearly better than the limit to be checked. State the reference uncertainty; when it is large against the limit, tighten the pass limit by it.
- Take readings before any adjustment (as found) and after it (as left), at 5 points over the range, rising and falling. As-found errors show since when data may be wrong.
- Calibration record: device, reference with certificate and validity, conditions, readings, error, uncertainty, limit with source, result, person, date, next date. Set the interval from observed drift and consequence; until there is history, use the manufacturer's interval and label it.

## 3. Water level and discharge

**Zero and datum.** Tie the gauge zero to at least two stable benchmarks by levelling, and repeat after floods, repairs or a jump in the data. For a downward-looking sensor: `stage = sensor elevation − measured distance − gauge zero elevation`. Read the staff gauge at each visit and compare at the same moment. The WMO stream gauging manual (WMO-No. 1044) sets overall stage accuracy at 0.003 m or 0.2 % of effective stage, whichever is greater; use the project limit when it is stricter.

**Rating curve.** Method standard: ISO 18320.
1. Measure discharge by an accepted method at stages spread over the whole range, with stage at the start and end, section, instrument and uncertainty.
2. Fit `Q = C × (h − e)^β`, with h = stage and e = stage of zero flow, on logarithms. Use a separate segment where the control changes, such as overbank flow.
3. Show the residual of each gauging in percent, the standard error `s = √(Σ(ln Qmeasured − ln Qcurve)² / (N − p))` for N gaugings and p fitted parameters, and the 95 % band. ISO 18320 treats uncertainty above about 10 to 15 % at 95 % confidence as a reason for more gaugings in the range concerned.
4. State the valid range: from the lowest to the highest gauging, the period, and the control condition. Beyond it the value is `EXTRAPOLATED`, shown with a wider uncertainty, and not used alone for a decision with safety or payment effect.
5. A level error grows in discharge: `u(Q)/Q ≈ β × u(h) / (h − e)`, combined with the curve uncertainty. Low flow is therefore the weakest part.
6. Check with new gaugings on a schedule and after floods, dredging, weed or gate work. Several residuals with the same sign mean the control has shifted: start a new curve with its start date, and keep the old one for the old period.

A single level gives no valid discharge where a gate, tide or downstream level controls the flow, or on a fast flood wave with a loop. Use level difference with gate opening, or measured velocity, and calibrate that relation.

**Data check.** Keep raw data unchanged. Flag, do not delete: out of range, stuck value, impossible rate of change, disagreement with the staff gauge or a neighboring station, low battery, late clock. Correct in a separate series with reason, period, person and method.

## 4. Intrusion, fire and lock devices at sites

- Zone list: device, location, detection type, normal state, alarm, tamper, line supervision, response. Use supervised loops so that a cut or shorted cable is reported.
- Choose detectors by the real false-alarm sources at the site: animals, sun, vegetation, rain, vibration. Confirm an intrusion with a second signal or video before dispatch. Run a soak test and report false alarms per zone.
- Fire detection follows the fire standard and the authority. Detector type and spacing, backup time, sounders and interfaces come from there. Do not merge the fire panel's function into an access or telemetry controller; take a monitored signal from it.
- Electronic locks: decide per door whether power loss unlocks (fail-safe) or keeps it locked (fail-secure). An escape route must open from inside without power, key or network. Test door release on fire alarm. Keep a mechanical override and a record of who holds it. Credentials are unique, revocable and logged, and work offline for a stated time.
- Power and communication loss is itself an alarm at the center.

## 5. Radio and cellular link

**Budget.** `Prx = Ptx − feeder loss + Gtx − path loss + Grx − feeder loss`. Free-space loss (ITU-R P.525): `32.4 + 20 log f[MHz] + 20 log d[km]`, for example 105.7 dB at 922 MHz over 5 km. Add losses for terrain, vegetation, building and polarization from a model or measurement. `Margin = Prx − receiver sensitivity`. Calculate both directions: the weaker one decides.

**Path.** First Fresnel zone radius (ITU-R P.530): `17.3 × √(d1 × d2 / (f × d))` in m, with f in GHz and km for distances; 20 m at mid-path for 922 MHz and 5 km. Keep at least 60 % of it clear for near free-space loss, including tree growth. If that is impossible, calculate the diffraction loss.

**LoRa.** Sensitivity `≈ −174 + 10 log(BW) + NF + SNRmin`; at 125 kHz, NF 6 dB and SNR −15 dB (spreading factor 10) about −132 dBm. Use the chip's data sheet value for design. Symbol time `Ts = 2^SF / BW`. Payload symbols `= 8 + max(⌈(8PL − 4SF + 28 + 16CRC − 20IH) / (4(SF − 2DE))⌉ × (CR + 4), 0)`, with PL payload bytes including protocol header, IH = 1 for implicit header, DE = 1 for low data rate mode and CR = 1 for coding rate 4/5. Airtime `= (preamble + 4.25 + payload symbols) × Ts`. For 20 bytes, 125 kHz, CR 4/5 and 8 preamble symbols: 0.37 s at SF10, 1.32 s at SF12.
- Multiply airtime by messages, repeats and devices for channel load; collisions rise with load, so a full-site alarm is the design case.
- LoRa suits small measurements. Do not use it as the only path for an interlock, a time-critical command or video.
- Frequency, power, bandwidth, duty limits and device certificate come from the spectrum rules in force; Legal & Compliance confirms them.

**Cellular backup.** Measure each operator at the antenna position, with signal, quality, latency and data loss at different hours. Two SIMs of operators that share a tower are not independent. Use a private network or tunnel, no public inbound address, a data limit alarm, and a tested switch and return with its time.

**Propagation test.** Same antennas, heights and settings as the design; at least the worst site, the farthest site and one site per terrain type; 24 hours or longer at fixed sites; record position, received level, SNR, packets sent and received, weather. Report `packet delivery = received unique / sent`, with the margin at the worst hour. Change antenna, height, repeater or path when the margin does not meet the target, not only the spreading factor or power.

**Masts.** Structure, lightning, earthing and work at height: `electrical-power.md` section 7 and `field-work-safety.md`.

## 6. Stop conditions and output

Do not release data as valid without datum, calibration and valid range. Do not promise coverage from a calculation without a field test. Output: sensor choice with reasons, uncertainty budget, installation and calibration records, rating curve with range and uncertainty, zone list, link budget per site, test results, maintenance plan and open items.
