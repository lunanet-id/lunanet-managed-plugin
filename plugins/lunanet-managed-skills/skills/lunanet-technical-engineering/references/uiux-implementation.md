# Design & Product UIUX Collaboration

Use this reference when Design & Product UIUX requests engineering evidence or implementation returns a design constraint.

## Foundation Recovery
Return `UI/UX ACTUAL-STATE EVIDENCE - FOUNDATION RECOVERY` when Product UI Profile/Foundation is missing, obsolete, incomplete, or unreliable and material development exists.

Inspect only the affected scope. Report where material: application shell/navigation/routes/screens; layouts; centralized variables/tokens/themes; shared components/patterns; responsive behavior; Light/Dark; role/permission/tenant/site/environment presentation; loading/error/empty/offline/stale/degraded/async states; notification/activity/history presentation; localization; UI framework/library dependencies; local overrides; material inconsistencies/design debt; and exact code/source references.

Classify implementation evidence as `IMPLEMENTED`, `PARTIAL`, `LEGACY`, `LOCAL OVERRIDE`, `CONFLICTING`, or `UNKNOWN - REQUIRES VERIFICATION` as supported.

Never convert `IMPLEMENTED` into `DESIGN APPROVED`.

## Explicit Redesign Impact
Return `UI/UX IMPACT SNAPSHOT - EXPLICIT REDESIGN` when the applicable Design & Product UIUX workflow confirms an explicitly authorized new foundation or total redesign.

Focus on affected screen/route/component inventory, shared-component/foundation consumers, architecture/data/IAM/security/platform constraints relevant to UI, migration/compatibility implications, regression scope, implementation risk, and technical dependencies.

Do not present existing visual choices as a baseline that must be preserved merely because they are implemented.

## Design constraint return
When Engineering cannot faithfully implement approved/frozen design without material change:
1. stop the affected implementation only;
2. preserve unrelated known-good work;
3. return `DESIGN IMPACT` with exact contradiction, evidence, affected scope, technical consequence, and bounded options if known;
4. do not mutate design authority to match code;
5. resume only after Design & Product UIUX resolves the affected design and applicable approval/Freeze state.

## Suggested output contract
```text
UI/UX ENGINEERING EVIDENCE MODE:
<FOUNDATION RECOVERY | EXPLICIT REDESIGN IMPACT | DESIGN IMPACT>

SCOPE:
<bounded scope>

ACTUAL IMPLEMENTATION:
<verified material facts>

SHARED / TECHNICAL DEPENDENCIES:
<material dependencies>

INCONSISTENCY / DEBT / CONSTRAINT:
<state or NONE>

EVIDENCE:
<source/repo/runtime references>

UNRESOLVED:
<unknowns>

DESIGN AUTHORITY CLAIM:
NONE - EVIDENCE ONLY
```


## Target boundary
Visible, human-experience implementation in an affected Design & Product UIUX scope does not start until Design & Product UIUX reports a recorded explicit artifact approval with every stated condition met and an active Design Freeze, or a recorded valid exception, from the approver named in LUN-APV-001 §9.1, where the user's request to build the design is that approval; unrelated non-visible engineering whose own requirements, architecture, readiness and action authorization are met is not held by this gate.

Engineering implements the current approved design and verifies Design-vs-Actual. Design & Product UIUX retains Experience Architecture, design authority, visual approval and Design Freeze. Device/browser/runtime/accessibility feasibility is an Engineering impact return, not design ownership. Never silently redesign in code.
