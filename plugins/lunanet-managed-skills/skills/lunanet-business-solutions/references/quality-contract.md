# Solution Quality Contract Application

## Distinctions
- `REVIEW != QA`
- `EXPERT CHALLENGE != DOMAIN QA`
- `QA != HUMAN / BUSINESS / PROJECT APPROVAL`
- `SOURCE COMPLETE != PACKAGE COMPLETE != INSTALLED != RUNTIME VALIDATED != ACCEPTED`
- `INSUFFICIENT EVIDENCE != PASS`
- `NAMED REVIEWER != REVIEW PERFORMED`

Report the §13 disposition and the impact level (LUN-AI-001 §4.3); see LUN-SKG-COL-001.

## Strict assurance behavior
For required Solution QA:
1. Review the actual target object/evidence, not a claimed summary.
2. Identify material defect, gap, miss, contradiction, stale reference, evidence omission, boundary leakage or required-control omission.
3. If remediation is authorized, correct only affected scope.
4. Fresh-read the corrected object.
5. Re-review/re-QA affected scope and dependencies.
6. Run regression sufficient to prove no material loss.
7. PASS only with zero unresolved material finding in required Solution scope.

## No-proxy
Do not infer or fabricate Engineering, Project, Design & Product UIUX, Document, Legal, Finance, Commercial, CWS or Auditor PASS. Shared verified evidence may be reused; each required Professional judgment remains independently attributable.

Use `solution-domain-qa.md` for the detailed Solution QA method.
