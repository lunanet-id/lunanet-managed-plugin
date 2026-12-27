# Data Processing Service

Processing of a client's data as a service: preparation, cleaning, tabulation, large volumes, satellite images, digitization of paper with mass OCR, and distributed ledgers. Engineering owns sections 1 to 8, Document & Operations section 9. The client owns the data, its meaning and the decisions made with it. Databases and migration: `data-database-and-migration.md`. Model development: `ai-contract.md`.

## Invariants

- PROCESSED != CORRECT. CONFIDENCE OF THE SOFTWARE != ACCURACY.
- RAW DATA IS NEVER CHANGED. Every result can be traced back to its source.
- EMPTY != ZERO != UNREADABLE != NOT APPLICABLE.

## 1. Agree the job

1. Purpose and the decision that depends on it, output format, delivery, period.
2. Inventory: files or boxes, count, volume, formats, period, language, known defects. Take a pilot sample across all types before promising speed or accuracy.
3. Data dictionary per field: name, meaning, type, unit, permitted values, required or optional, rule across fields, source of truth. The client approves it.
4. Quality target per field, set by consequence. A name, an amount or an identity number needs a stricter target than a remark. State the measure, such as share of wrong fields, not "99 % accurate" without object.
5. Personal or confidential data: role of the parties, ground, location, access, subcontractors, return and deletion come from the agreement and Legal & Compliance. Give access by role to the fields needed, mask what the operator does not need, log access and export, use no public tool without approval.

## 2. Pipeline and trace

- Stages: receive, register with count and checksum, stage as read-only raw, validate, transform, check, release. Each stage has input count, output count, rejected count and reason: `in = out + rejected + held`.
- Each record carries source identity (file, sheet, row; or box, document, page, field position), batch, processing version, time, and status.
- Scripts and settings are versioned. The same input and version give the same output. A repeated run does not create duplicates.
- Changes by a person are recorded with old value, new value, reason, person and time.

## 3. Cleaning and tabulation

1. Profile first: count, empty share, distinct values, minimum and maximum, pattern, duplicates, relation between tables.
2. Fix by rule, not by hand, where possible. Order: encoding and delimiter, type, unit and date format, spelling variants through an approved mapping, duplicates, contradictions.
3. Duplicates: exact key first, then similarity with a score. Merge only above an approved limit; send the middle band to a person; keep the link to all originals.
4. Missing values stay missing. Filling them needs a method approved by the client, a flag per value, and a comparison of results with and without it.
5. An outlier is checked against the source. It is removed only when shown to be an error, with a flag, not because it looks strange.
6. Tables: definition of population, period, unit, rounding and denominators; totals reconcile with the record count and with a second independent calculation. Suppress small groups when a person could be recognized.

## 4. Large volumes

Decide from measured size, growth, arrival speed, query pattern and deadline. Try one well-designed database or a single strong machine first; choose a distributed system when a test shows that it does not suffice. Partition by the filter used most, use columnar compressed files for analysis, process in restartable batches with checkpoints, limit retries, separate late data, and watch skew. Prove capacity on a realistic share of data and extrapolate with the measured curve. Give the cost per run and per stored month as a technical quantity to Finance.

## 5. Satellite images

1. Fix the question, area, dates, smallest object, and needed accuracy. An object needs several pixels to be recognized; when the pixel is too large, say so before starting.
2. Choose the source by spatial, spectral and time resolution, cloud cover, license and price. Radar sees through cloud but needs other interpretation. Record product identity, acquisition time, processing level and version.
3. Prepare: same coordinate system, geometric alignment with a measured residual, surface reflectance with the offset and scale of that product version, mask for cloud, shadow and water, equal season for comparisons.
4. Use an index or classification with training data separated from test data by location, not only by pixel.
5. Accuracy: reference points independent of the training, drawn at random per class; confusion matrix with overall, producer's and user's accuracy and confidence interval; area corrected for classification error. A map without this assessment is `UNVALIDATED`.
6. Deliver map with date, source, resolution, accuracy and limits. Land rights, boundaries or damage claims are not decided from the image alone.

## 6. Paper to data: scanning and mass OCR

1. **Prepare:** receive with count per box and signature, number each document and page, remove clips, mark damaged, two-sided and attached pages, keep order. Separate form versions; each version gets its own template.
2. **Scan:** decide resolution, color and format by a pilot with the smallest writing. ASSUMPTION for the pilot start: 300 dpi in color or gray, lossless or lightly compressed master; the measured OCR result decides. Check the scanner daily with a test page.
3. **Image check for every page:** page count equal to paper count, readable, complete edges, straight, not blurred, both sides, right order, no double feed. Automatic checks for blank, skew and size, and a person for the flagged ones. Rescan before the paper goes back.
4. **Recognize:** by field zones; separate printed text, handwriting, check boxes, codes. Keep the text, position and confidence for each field. Handwriting gets a lower expectation and more checking by persons.
5. **Validate each field:** type, length, permitted list, date and range, check digit, sum of lines equals total, relation between fields, lookup in a reference table.
6. **Send to a person:** each failed rule, each confidence below the limit, and each critical field. Set the confidence limit from the pilot: compare confidence with true errors and choose the value that meets the target. Show the image section next to the value. For critical fields use two independent entries and a third person for differences.
7. **Measure:** draw a random sample of released fields, blind to the OCR result, and compare with the image. Error rates per field and per form version, with interval:
   - field error = wrong fields / checked fields;
   - character error = (substituted + missing + extra characters) / characters in the reference.
   The sample size follows `test-commissioning.md` section 4, with the estimate formula. Example: to estimate an error share near 1 % within ±0.5 points at 95 %, about 1,520 values of that field are needed from a large population. Sample documents when errors cluster by page, and count the cluster in the calculation.
8. A batch above the limit is not released: find the cause (template, scanner, operator), correct, process the affected batch again, draw a new sample.
9. Return paper with the same count. Destruction needs written instruction of the client after acceptance.

## 7. Blockchain and distributed ledger

1. Ask first whether it is needed: several parties write, they do not trust one operator, and the history must be provable. If one trusted party can run the record, use a database with signed audit log or time stamp, and say so.
2. When needed, decide: public or permissioned, who runs nodes, identity and key custody, consensus and finality, throughput with test, cost per transaction, upgrade and exit.
3. Put only hashes and references on the ledger. No personal data or secrets: entries cannot be deleted. A salted hash is needed when the original could be guessed.
4. The ledger proves that an entry was not changed after writing. It does not prove that the entry was true. Control the input at its source.
5. Smart contracts: specification, independent review, test of failure and permission paths, limits, pause and upgrade procedure, key loss procedure.

## 8. Release checks and stop conditions

- Release only when counts reconcile, rules pass, the measured quality meets the target per field, exceptions are listed, a second person repeated a sample, and access and deletion rules are carried out.
- Stop when the source count does not match, the client's definition is contradictory, personal data arrives outside the agreement, the target cannot be reached with the material, or the trace to the source is broken.
- Results are data with stated quality. The conclusion from them remains with the client.

## 9. Delivery and records (Document & Operations)

Delivery package: data in the agreed open format, data dictionary with version, quality report (population, sample, method, error per field, interval, exceptions), reconciliation of counts, list of rejected and unreadable items, change log, processing version, checksum. Index scans by box, document and page so that every value leads to its image. Records of receipt, hand-over, return, deletion and access are kept for the agreed period. Scans meant to replace originals as records need the legal conditions from Legal & Compliance before any original is destroyed.
