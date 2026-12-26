# Quality Contract

Quality is evidence-based, stage-specific, own-professional and optimization-aware.

For every QA object state: exact object/identity; lifecycle stage; assurance basis; own responsibility; material interfaces; actual evidence; finding/no-finding rationale; impact/risk; remediation/condition/recommendation; own disposition; no-proxy confirmation.

QA dispositions are the common LUN-SKG-001 §13 enum: PASS; PASS WITH FINDINGS; REQUIRES REVISION; BLOCKED — INSUFFICIENT EVIDENCE; NOT APPLICABLE (only after attributable applicability assessment). Under strict assurance, PASS WITH FINDINGS is not a final acceptance state when a finding is a defect, gap, miss or contradiction.

Report the §13 disposition and the impact level (LUN-AI-001 §4.3); see LUN-SKG-COL-001.
- BLOCKED - INSUFFICIENT/CONFLICTING EVIDENCE, BLOCKED - INSUFFICIENT EVIDENCE/AUTHORITY and other punctuation/suffix variants -> BLOCKED — INSUFFICIENT EVIDENCE; state the conflict or missing authority as the qualifier.
QA disposition is not a participation state: missing Professional output is a participation gap, not a BLOCKED disposition.

If a material finding is discovered: `FIND -> REMEDIATE AFFECTED SCOPE ONLY -> FRESH READ -> TARGETED RE-REVIEW -> TARGETED RE-QA -> REGRESSION -> PASS`. Do not soften or proxy a REQUIRES REVISION or BLOCKED — INSUFFICIENT EVIDENCE disposition.

