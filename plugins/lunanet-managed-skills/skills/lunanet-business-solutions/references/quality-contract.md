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

## Optimization assurance
When required, apply the ordered control:

`IMPORTANT + ESSENTIAL + SUSTAINABILITY -> EFFECTIVE -> EFFICIENT`

Assess objective effectiveness, minimum-sufficient work, reuse/known-good preservation, duplication/waste, affected-scope discipline, sustainability, end-to-end performance and explicit stop conditions. `EFFICIENT` cannot override Important/Essential/Sustainability controls.

A strict managed-Skill assurance PASS also requires:
- **No Ecosystem Capability Loss** — no accepted capability, method, specialist anchor, triggerability, discoverability, testability or correct ownership is removed, hidden or materially weakened.
- **Zero Ecosystem Compatibility Loss** — preserve semantic routing, multimodal evidence, dynamic 1..N/FULL-roster behavior, Joint-Work/no-proxy, progressive loading, one-Skill lifecycle isolation, affected-scope failure containment, source/package/runtime state separation, typed impacts, provider/runtime compatibility and acceptance boundaries.
- capability/method/specialist-anchor conservation has an equal-or-stronger target home when anything is moved/merged/rehomed; duplicate wording may be removed, capability may not.
- current evidence is sufficient for the assessed lifecycle stage; source/candidate PASS never proxies package/install/runtime/ACTIVE/accepted state.
- remediation, when authorized, changes only affected scope and reruns impacted regression.

Use `solution-domain-qa.md` for the detailed Solution QA method and `acceptance-scenarios.md` for candidate regression.
