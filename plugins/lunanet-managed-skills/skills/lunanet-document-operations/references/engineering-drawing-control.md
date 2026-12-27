# Engineering Drawing Control

Control of drawings and technical documents from first issue to as-built, with transmittals, test and calibration records and bilingual manuals. General records rules stay in `document-control-and-records.md`, bid and contract registers in `bid-package-control.md`. The engineer who owns the content decides whether a drawing is right; this method decides which one is valid, who has it and how it changed.

## Invariants

- LATEST FILE DATE != VALID REVISION. Validity comes from the register.
- ISSUED FOR REVIEW != APPROVED FOR CONSTRUCTION != AS-BUILT.
- MARKED-UP PRINT != AS-BUILT DRAWING.

## 1. Number, title block and revision

1. One number for the whole life of a document. Example of parts: project, area, discipline, type, sequence, sheet. Use the contract's scheme when it has one. Do not put status or revision into the number.
2. Title block: owner, project, title, number, sheet and total, revision, status, scale, size, date, drawn, checked, approved, reference drawings. ISO 7200 names the common data fields.
3. Revision and status are two fields. Revision counts the changes. Status says what the document may be used for: `FOR INFORMATION`, `FOR REVIEW`, `APPROVED FOR CONSTRUCTION`, `AS-BUILT`, `SUPERSEDED`, `VOID`. Follow the codes of the contract where given.
4. Each new revision has a revision table entry with date, reason, change, number of the request or change it carries, and names, and the change marked in the drawing (cloud and triangle), with marks of the earlier revision removed.
5. An issued revision is never overwritten. Even a small correction gets a new revision.
6. Editable file and released PDF carry the same number and revision. The PDF is what people use; the editable file is kept with its linked files and fonts.

## 2. Register: one valid revision

One master register with: number, title, discipline, owner, current revision and status, date, transmittal in and out, review result, next action with date, replaced by, file pointer with checksum, holders of controlled copies.

- At any time exactly one revision of a number is valid for construction. A new approval turns the earlier one to `SUPERSEDED` in the same step.
- The site uses one source: the released folder or a controlled print with stamp, date and copy number. When a new revision is issued, holders confirm that the old one is withdrawn. A superseded sheet kept for history is marked across the page.
- Work already done to an older revision is listed for the engineer to assess.
- A copy in mail or chat is information, not a controlled copy. Say so in the transmittal.

## 3. Transmittal

- Every formal exchange has a transmittal: number, date, from, to, project, list of documents with revision and status, purpose (review, approval, construction, information), form and count, reply needed by, reference. The receiver confirms; time starts with the proof of receipt that the contract defines.
- Check before sending: numbers, revision and status equal in file, title block, file name and register; every listed file opens; no internal notes or hidden comments; authorized sender.
- Reply: result code per document, comments numbered. Each comment gets an answer: accepted and where changed, or not accepted with reason by the content owner. A document is not resubmitted while a comment has no answer.
- Overdue replies are reported to Project with days open and the affected work.

## 4. Changes during construction

1. A question or conflict from the site gets a number (request for information), with drawing, location, proposal and need date. The answer is given by the content owner in writing.
2. A change on the site needs approval before it is built, except when safety requires immediate action; then record it the same day. Approval route and effect on price and time belong to Project and the authorized persons.
3. Each accepted change names all affected documents: single-line, layout, cable list, program, calculation, manual. The set is updated together.
4. Red-line set: one marked set per area at the site, in red for added and another agreed color for removed, with measured values, name and date. Update it on the day of the work, and check it at each inspection, before anything is covered.

## 5. From construction drawing to as-built

1. Freeze the red-line set of an area after installation and inspection.
2. Compare drawing, red-line and reality at the site by the engineer or partner responsible: positions, cable numbers and lengths, device type and setting, terminals, serial numbers, earthing, buried routes with coordinates and depth.
3. Draw the changes in the editable file. Issue with a new revision and status `AS-BUILT`. A statement "no change" is also checked and signed.
4. Content owner checks and signs; Document & Operations checks completeness: every drawing of the register is as-built, void or explicitly not needed.
5. Link the as-built set to program and settings version, test records and equipment list, so that the same tag gives the same item everywhere.
6. Sample at the site before handover, chosen at random by someone else than the drafter. A deviation leads to a check of that area.

An as-built is a record of what exists. Never derive it only from the approved design. Areas that could not be checked are marked on the drawing.

## 6. Test and calibration files

- One file per item with document number, equipment tag and serial number, test case, program version, date, result, persons, instrument with certificate number and validity. Raw data stay unchanged beside the report, with a checksum.
- Calibration register: device, certificate, laboratory, date, next date, range, result, as found and as left, place of use. Warn before expiry. When a device is found outside its limit, list all tests done with it since the last good calibration, and hand the list to Engineering.
- A failed test stays in the file, linked to the retest.

## 7. Manuals in two languages

1. Content: safety, description, operation in normal and failure cases, alarms with action, maintenance with interval, parts with order numbers, settings, drawings, contacts. Written for the installed version, not a collection of general catalogs.
2. Choose the governing language from the contract; the other is a translation of the same revision. Both carry the same section numbers, figures and warnings.
3. Fix a term list first with Engineering: device names, screen texts, units, warning words. Texts on the panel and screen are written exactly as they appear there.
4. The content owner checks the technical meaning in both languages; a second reader follows safety and operating steps in each language at the equipment or simulator. A machine translation is a draft.
5. A change in one language opens the same change in the other. Until it is done, mark the older version as not current.

## 8. Handover set, checks and stop conditions

- Handover: register, as-built drawings as PDF and editable files, manuals, calculations, test and calibration records, certificates, program and settings backup, equipment and spare list, warranties, open items. Test the medium: open files from the copy that is handed over, compare counts and checksums, and let the receiver sign the list.
- Check: no number twice; one valid revision; register, title block and file agree; no open comment; every referenced drawing exists; holders have the current one.
- Stop the release and inform the owner when two files claim the same revision, approval evidence is missing, or a document in use at the site is superseded.
- Do not correct technical content silently. Return it as a finding.

Output: register, transmittals, comment log, change list, as-built status per area, calibration register, manual status and handover index.
