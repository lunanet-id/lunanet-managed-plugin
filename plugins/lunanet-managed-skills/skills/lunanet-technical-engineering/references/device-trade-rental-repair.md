# Devices for Sale, Rental and Repair

Technical handling of computers, network, communication and similar devices from receipt to delivery, return, repair and reuse. Engineering owns sections 1 to 6, Document & Operations section 7. Price, contract, deposit and charge for damage belong to Finance & Procurement, Commercial and Legal; the case follows `business-service-admin.md` in `lunanet-document-operations`.

## Invariants

- RECEIVED != MATCHES THE ORDER != TESTED.
- FACTORY RESET != DATA ERASED. ERASE COMMAND FINISHED != ERASURE VERIFIED.
- REPAIRED != FAULT CAUSE REMOVED.

## 1. Receipt of new goods

1. Before opening: number of packages, seals, damage, with photos. Note damage on the carrier's document.
2. Compare with the order line by line: make, exact model and variant, quantity, serial numbers on box, device and firmware, accessories, power plug and voltage, license, language, region.
3. Compare specification with the data sheet and with what the device itself reports (processor, memory, storage, ports, radio bands, firmware). A substitute model is a deviation, also when it seems better. Return it to the person who owns the specification.
4. Check origin and warranty: authorized supply, manufacturer's warranty lookup by serial number with start, end and place of service, required device certificate or label from the rule in force. A doubtful serial number or label means quarantine.
5. Power on and run the basic test of the device type. Sample size for large lots: `test-commissioning.md` section 4. Serial number check covers every unit.
6. Result per unit: `ACCEPTED`, `ACCEPTED WITH NOTE`, `QUARANTINE`, `RETURN`.

## 2. Condition record before hand-over

One record per unit with serial number and asset number: photos of each side, screen and defects; cosmetic grade with a written definition per grade; function test with values; battery full-charge capacity against design capacity and cycle count; storage health and hours; firmware and system version; accessories with numbers; settings, locks and accounts; seal. The receiver sees and signs the same record. It is the baseline for judging damage later.

Prepare rental units with a clean standard image, updated firmware, unique credentials, encrypted storage, management or tracking only as the agreement and Legal allow, and no data of an earlier user.

## 3. Return from rental

Order matters: data protection comes before repair and before the unit goes back into stock.

1. Match serial number and accessories with the hand-over record. A different serial number or changed part is reported before anything else.
2. Set the unit apart as `RETURNED, NOT CLEARED`. Do not connect it to the company network and do not look through the customer's files.
3. Check for a hold: a dispute, a lost-data request from the customer, an investigation. With a hold, do not erase; preserve by `digital-forensics.md`.
4. Confirm that the customer has what it needs and has signed out: device lock, account binding, management enrollment, firmware password. A unit that stays bound to an account cannot be rented again.
5. Record condition against the baseline with photos and tests. Separate normal wear, damage and missing items as facts; the charge is decided by others.
6. Erase (section 4), then test, repair, clean, install the standard image, and run the final test (section 5).
7. Release: `READY FOR RENTAL` needs all of these: condition record, erasure certificate, final test passed, no lock, accessories complete, register updated. Otherwise `REPAIR`, `PARTS` or `RETIRE`.

## 4. Proven data erasure

1. List every storage part by serial number: drives, memory cards, embedded storage, SIM, also the settings and logs of routers, printers, recorders and phones.
2. Choose by confidentiality, type of medium and next use, with the current NIST SP 800-88 as method: `clear` (overwrite through the normal interface or the device's reset), `purge` (the device's own sanitize, block erase or cryptographic erase command), `destroy`. A unit that goes to another customer needs at least a method that also reaches spare areas; overwriting alone does not do that on solid-state storage. Cryptographic erase counts only when the data was encrypted from the start and all keys are destroyed.
3. Verify the outcome: completion status, errors, device health, and that the whole capacity was addressed. Then decide whether the result is accepted. An error, an unreachable area or an unsuitable method means repeat with a stronger method. As an added check of this method, read back samples from start, middle, end and random positions, and look for file systems or old partitions.
4. A drive that is broken or cannot be verified is removed and destroyed, not sent out under warranty with data.
5. Certificate per medium: device and medium identity (make, model, serial and asset number), type, source, method and technique, tool and version, verification method and result, date, place, person who erased and person who checked.

## 5. Diagnosis, repair and final test

1. Record the complaint in the customer's words, then reproduce it. Not reproduced is a result: record conditions and duration of the attempt.
2. Protect data and people: ask about data and backup before work, isolate power, use static protection, treat swollen batteries as a fire risk.
3. Find the failed layer from simple to deep: power, connection, environment, configuration, software, part. Change one thing at a time. State the cause as proven or probable.
4. Quote the options with technical facts: repair, replace the part, replace the unit, not economical, with effect on data and warranty. Begin after approval.
5. Parts: exact part number and compatibility, source, new, refurbished or used stated openly, serial number old and new, warranty. Batteries, chargers and safety parts only to the manufacturer's specification. Keep replaced parts until the case closes, or as agreed.
6. Final test: the original complaint, every function that the repair touched, the basic test of the device type, a load or endurance test with stated duration, electrical safety after work on mains parts, and the cosmetic check. The person who tests is not the one who repaired, where staffing allows.
7. A repeat of the same fault opens the earlier case and requires the cause again. Several units with the same fault are reported as a pattern to purchasing and the manufacturer.

## 6. Checks and stop conditions

Stop and set the unit aside when identity does not match, ownership is disputed, there are signs of theft or an investigation, data cannot be erased with proof, or a battery or mains part is unsafe. Do not issue a certificate for a step that was not carried out.

## 7. Records (Document & Operations)

- Register key: serial number with one asset number. Fields: model, configuration, owner, custody, location, state, condition record, warranty, customer and agreement, hand-over and return dates, repairs, parts, erasure certificate, disposal. Owner and custody are separate fields.
- States follow one path, each change with date, person and evidence: `RECEIVED`, `ACCEPTED`, `IN STOCK`, `HANDED OVER`, `RETURNED, NOT CLEARED`, `IN REPAIR`, `READY FOR RENTAL`, `RETIRED`. Skipping a state needs a recorded exception.
- Documents: receipt report, condition record signed at both hand-over and return, work order, test sheet, erasure certificate, hand-over record. Give the customer a copy of those that concern it.
- Count the stock periodically against the register, and settle each difference as a case. Retain records for the period given by the company vault, or by Legal when the vault is silent.

**Output:** unit record, comparison with order or baseline, test values, erasure certificate, repair report with cause and parts, state decision, and open items with owner.
