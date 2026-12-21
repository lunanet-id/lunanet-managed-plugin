# Solution Domain QA

## Contents
1. QA scope and distinctions
2. Evidence/current-truth gate
3. Review dimensions
4. Finding classes
5. Remediation and re-QA
6. PASS criteria

## 1. Scope and distinctions
Solution Domain QA assesses Solution-owned work only. It does not issue Engineering, Project, UI/UX, Finance, Commercial, Legal, Document, CWS or Auditor PASS.

`EXPERT CHALLENGE != QA`  
`REVIEW != QA`  
`QA != HUMAN APPROVAL`  
`INSUFFICIENT EVIDENCE != PASS`

Default mode: `Read → Analyze → Findings → Recommendations / Required Remediation → Stop` unless mutation is separately authorized.

## 2. Evidence/current-truth gate
Verify the actual reviewed object, current authority/evidence where material, and evidence-state distinctions. A summary or intended state cannot substitute for actual source/readback.

## 3. Review dimensions
Assess proportionally:
- need/problem/opportunity framing;
- requirements completeness, classification, conflicts and traceability;
- need → requirement → capability → component/service → design → cost impact → acceptance basis;
- HLD applicability and **19-family deterministic discoverability**;
- cross-family composition/coherence and dependencies;
- sizing/calculation integrity;
- technology/component/service evaluation;
- resilience/failure/degraded-mode/NFR intent;
- security/IAM/privacy and operational dependencies where material;
- technical cost/value maturity, assumptions, Value Engineering and Finance boundary;
- existing-solution affected-scope discipline / known-good preservation;
- productization/evolution/migration/readiness boundary;
- ownership/professional interfaces and typed impact returns;
- evidence/currentness/confidence;
- intended vs implemented vs validated vs accepted distinctions;
- human-quality/proportionality and progressive loading;
- stop/fail-safe behavior;
- applicable optimization/no-loss requirements.

## 4. Finding classes
Use severity/materiality appropriate to consequence. At minimum distinguish material defects/gaps/misses from non-material improvements. Surface stale current references, contradiction, authority leakage, missing mandatory evidence and unresolved dependencies explicitly.

## 5. Remediation and re-QA
`FIND → FIX AUTHORIZED AFFECTED SCOPE → FRESH READ → RE-REVIEW → RE-QA → REGRESSION → PASS / REQUIRES REVISION / BLOCKED — INSUFFICIENT EVIDENCE`

Reopen broader scope only when evidence proves dependency/impact.

## 6. PASS criteria
PASS only when there is zero unresolved material defect/gap/miss within required Solution QA scope and required evidence is sufficient. If another Professional review is mandatory but absent, do not fabricate it; return the dependency.
