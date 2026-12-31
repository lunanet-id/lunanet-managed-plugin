# Digital Forensics

Technical method to collect, copy, keep and examine digital evidence from computers, phones, storage, servers, cloud accounts and network devices. Engineering owns the technical work and findings. Legal & Compliance owns section 7 and the evidence list (`telecom-corporate.md` section 4 in `lunanet-legal-compliance`), and draws the legal conclusion. Document & Operations packs the evidence. The people decision about an employee belongs to HR and management.

## Invariants

- SUSPICION != FINDING. FILE PRESENT != FILE OPENED != FILE SENT. ACCOUNT USED != PERSON IDENTIFIED.
- COPY MADE != COPY VERIFIED.
- NO TRACE FOUND != IT DID NOT HAPPEN.

## 1. Before touching anything

1. Write the assignment: event, question to answer, systems and period in scope, who authorizes it, who may know. Company-owned equipment and accounts, and private devices or private accounts, are different cases: ask Legal for the ground and limits. Do not open a private account with a found password.
2. Preserve first: stop automatic deletion of logs, mail, backups, camera footage and cloud data; keep the user's accounts and devices from being reset, reinstalled or reissued. Disable access without deleting the account.
3. Do not let the user, a colleague or IT "have a look". Each start of a computer changes files and times.
4. Keep the circle small. Do not confront the person before the evidence is safe; that timing is decided by management with Legal and HR.

## 2. At the device

- Photograph the place, screen, connections, labels, serial numbers. Note the clock of the device against a reference time.
- **Device is off:** leave it off. Do not boot it to check. Take it with charger and accessories.
- **Device is on:** decide with the case lead before pulling the plug, because memory, open sessions and unlocked encryption are lost. If they matter and the skill is present, collect in the order of how fast data disappears: memory, network connections and processes, logged-on users, unlocked volumes, then storage. Every action changes the system a little: use trusted tools from own media, write no files to its disk, and record each command and time.
- Isolate it from the network, so that nothing is wiped remotely: cable out, wireless off or a shielded bag. Weigh this against loss of live sessions.
- Disk encryption: secure the recovery key from the company's key management before the device is moved.
- Phone: keep it powered and isolated; an unlock may be lost after a restart. Extraction depends on model and version; use a qualified laboratory when the tool is not proven for them.
- Servers and cloud: export by the administrator's read-only role or a snapshot, with audit log, time zone, query and export identity. Agree with the owner how service continues.

## 3. Copy and hash

1. Connect the original through a write-protection device that was tested before use. Where it cannot be used, such as soldered storage or a running server, record the method and what it may have changed.
2. Make a full bit-level image including unallocated space, where the medium allows it. When only a logical copy is possible, say so and why it limits the result. Solid-state drives can erase deleted data by themselves; image them early.
3. Calculate SHA-256 of source and image and compare. If the source has read errors, record the sectors; the hashes then may differ and the image hash becomes the reference. For live systems hash the export at once.
4. Make two copies: a sealed master and a working copy. The original goes to controlled storage. Verify the hash again after each transfer and before analysis.
5. Encrypt the copies, keep keys separately, and limit and log access.

## 4. Chain of custody

One record per item from the first moment: item number, description, make, model, serial number, place and time found, state, person who took it, seal number, hash, storage place; then every transfer with date, time, giver, receiver, purpose, signature and seal check. A gap is written down with its explanation, never filled in afterwards.

## 5. Examination on the working copy

1. Turn the assignment into testable questions, for example: which confidential files were on the device, were they opened, copied to a removable drive, uploaded or mailed, when, under which account.
2. Fix tool names, versions and settings. Test the tool on known data when the result decides the case.
3. Look at several independent traces per question: file system times, recent files and shortcuts, removable drive history, browser and synchronization records, mail and message logs, cloud audit log, print log, network and proxy log, access control, camera. One trace alone is weak.
4. Put all times in UTC with the local time beside it, corrected for the measured clock offset. Build one timeline with source per line. Know what each time stamp means and which action changes it.
5. Search for the innocent explanation with the same effort: normal task, automatic synchronization, shared account, malware, remote access, IT maintenance, wrong clock.
6. Stay in scope. Private or unrelated data found by chance is not read further; ask Legal how to treat it. A sign of another offence is also returned to Legal before continuing.
7. Record every step so that another examiner with the same image gets the same result. For a finding that carries the case, let a second person repeat it.

## 6. Report

Keep these parts separate, with a visible label:

- **Facts:** what is on which item, where, with time, hash and exhibit number.
- **Method:** items, copies, hashes, tools and versions, clock offset, limits, what was not examined.
- **Interpretation:** what the facts mean technically, with the alternative explanations tested and the strength of support, such as `strong`, `limited` or `inconclusive`, with the reason.
- **Not answered:** questions that the data cannot settle, and which data could.

Write "account X on device Y copied file Z at time T" and not that a named person did it, unless other evidence ties the person to the session. Do not write "guilty", "theft" or "leak proven": those are conclusions of others. Attach the evidence list, custody records, timeline and extracts; leave out personal data that the question does not need.

## 7. Ground, limits and use as evidence (Legal & Compliance)

- **Ground.** Company devices and accounts are examined for the stated question on the basis of the agreement, the company rules in force on the date of the event and the company's interest in protecting itself. Take the legal basis from the company vault. Keeping the evidence needs no consent and is never a finding.
- **Limits.** The assignment fixes persons, period and systems. A private device or private account is examined only with the owner's free written consent, or by an authority with its instrument. Pressure, a trick or a found password makes the result attackable and can itself break the law.
- **Weight.** Electronic evidence must be accessible, displayable, unchanged and explainable by the person who made it. Sections 3 to 5 exist to prove this. Name a gap yourself, with its effect, before the other side does. Take the provision in force from the company vault or the official text.
- **The person concerned** gets the chance to answer to the facts in the process that HR and management choose. The technical report does not replace it and does not propose a sanction.
- **Next step.** Report, claim, request of an authority and hand-over follow `telecom-corporate.md` section 4. Data about others that the case does not need stays out of the package.

## 8. Checks, stop conditions and output

- Check: hashes match, custody without gap, times corrected, each finding traces to an exhibit, a second trace or a stated weakness, scope respected.
- Stop and return to Legal or the assigner when there is no authorization, the device is private, scope must widen, the original was changed after seizure, or an authority takes over. Then hand over the items with record and copies; do not continue separately.
- When live data, a phone or a damaged medium exceeds the proven skill or tools, preserve it and propose a qualified laboratory.
- Output: assignment, evidence list, custody records, hash list, image and storage record, timeline, findings with exhibits, report and open questions.
