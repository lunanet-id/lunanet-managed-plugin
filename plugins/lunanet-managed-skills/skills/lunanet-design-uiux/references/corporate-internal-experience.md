# Corporate Internal-Tools & Workplace Experience

Experience methods for the company's own internal business and corporate operations platform: internal portal and sign-in, personal work hub, administration and settings, the internal design system, and employee self-service on mobile. Customer-facing channels, portals and customer-project experience stay with `self-service-and-consent.md` and the scope-specific design. This lens carries no approval, HR, policy or system-owner authority; it designs the intended experience and returns typed impacts.

## Invariants

- INTERNAL TOOL != LOWER EXPERIENCE BAR: accessibility, state/recovery and trust floors apply in full.
- UI FIELD OR SETTING != OWNERSHIP of the rule, policy, permission or record behind it.
- ITEM SHOWN IN MY WORK != ITEM TRUE IN ITS SOURCE SYSTEM (source and freshness stay visible).
- CONSENT CAPTURED != CONSENT VALID; PERMISSION PROMPTED != PURPOSE UNDERSTOOD.
- ROLE-BASED VIEW != AUTHORIZATION (permissions, approval limits and segregation of duties come from their owners).

## 1. Internal portal, internal sign-in and My Work

- Resolve users, roles, work domains and the source systems that feed the portal before any layout; unknown role or permission models stay `UNKNOWN / REQUIRES VERIFICATION`.
- Portal shell and navigation: one entry point grouped by work domain, permission-aware visibility, active context (company unit, period, environment) always visible; method in `information-navigation.md` (application shell, permission-aware navigation, functional mapping).
- Internal sign-in: apply the Security & Digital Identity Experience capability; design sign-in, session expiry, reauthentication, locked and denied states without hiding the reason class; identity architecture and policy stay with their owners.
- My Work: a personal queue of tasks, approvals, requests and notifications aggregated from source systems. Per item show type, source, owner context, due state, last update and the deep link that completes the task in its source. Distinguish actionable, waiting-on-others, overdue, done and failed-to-load; never mark an item done before the source confirms it. Journey method in `journey-task-architecture.md`; states and notification fatigue in `interaction-state-recovery.md`.

## 2. Administration and settings experience

- Settings information architecture: group by scope (organization, unit, role, personal) and by domain; show the current value, its scope, who can change it and where it is inherited from.
- Material administrative change follows Configure -> Review Change (before and after) -> Confirm -> Execute -> Result/Recovery (`forms-and-input.md`); confirmation is risk-proportional (`interaction-state-recovery.md`); change history and actor are visible where the audit source provides them.
- Password policy experience: show the active requirements before input, give per-requirement feedback while typing that does not rely on color alone, support show/hide, paste and password managers unless security authority restricts them, and design reset, expiry and forced-change journeys with clear recovery. Policy values and enforcement belong to Engineering and the security authority; the design consumes them and never states them as its own.
- Administrative density follows the compact operations/admin mode (`responsive-adaptive-input.md`, `screen-visual-data-density.md`).

## 3. Internal design system

- Resolve whether internal tools inherit the company foundation or need an internal Product UI Profile; do not fork a second foundation without explicit authority.
- Apply the design-system chain, component contract, reuse-before-screen-work and drift controls in `foundation-and-design-systems.md`; record internal patterns (work queue item, approval card, settings row, request status, self-service form) as shared patterns, not local screens.
- Engineering owns the code component library and its runtime; Design-vs-Actual follows `design-qa-and-usability.md`.

## 4. Employee self-service on mobile

- Attendance: design check-in and check-out with explicit states (ready, permission needed, location or biometric unavailable, offline queued, recorded, rejected, duplicate) and a correction-request path; never show "recorded" before the source confirms it.
- Self-service requests (leave, data change, document request): status tracking from submitted to resolved with the next actor visible; REQUEST SUBMITTED != REQUEST RESOLVED.
- Biometric notice experience, jointly with Legal, with a separate consent step only where Legal bases the purpose on consent: plain-language explanation of what is captured and why, a second route when the match fails, withdrawal with the same effort as giving consent where consent applies, and a visible record of what was shown and when. Apply the consent method of `self-service-and-consent.md` section 3 to employees and the device-permission rules of `content-localization-trust.md`. Legal owns lawful basis, notice content and the impact assessment; Document & Operations owns the employee records; Engineering owns capture, storage and device behavior.
- Mobile recomposition, offline and safe-area behavior follow `responsive-adaptive-input.md`; accessibility follows `accessibility-human-factors.md`.

## 5. Experience support to Document & Operations workforce processes

Document & Operations owns these processes and their records; this lens supplies only the experience design.
- Biometric attendance and self-service: section 4.
- Recruitment to onboarding: applicant and new-hire journey, onboarding task checklist, document upload with per-file states and non-drag alternative (`forms-and-input.md`), no repeated input across steps.
- Talent, employee services and analytics: employee service request journeys; workforce analytics views apply the Governed-Data Experience capability (least-visible defaults, masking, purpose-bound export) and `screen-visual-data-density.md`.

## 6. Interfaces and typed impacts

- ENGINEERING IMPACT: identity and session behavior, source-system feeds and freshness, password policy values, settings persistence, mobile capture, component library.
- LEGAL / COMPLIANCE IMPACT: employee personal and biometric data, consent and notice content, monitoring transparency, accessibility obligations.
- DOCUMENT / ARTIFACT IMPACT: workforce records, request and approval records, notices and guidance.
- SOLUTION IMPACT: roles, permissions, approval limits and segregation-of-duties model; settings scope model.
- PROJECT IMPACT: delivery sequencing, acceptance and cutover of internal tools.
- FINANCE / PROCUREMENT IMPACT: payroll or payment items surfaced in My Work or self-service.
- REQUIREMENT GAP: any role, rule, policy or authority not yet set; name it, never invent it, and design the rest.

## 7. Evidence and acceptance

- Task-based checks for sign-in, My Work completion, an administrative change with recovery, password reset, attendance under offline and denied-permission conditions, and a consent then withdrawal.
- Verify source and freshness on aggregated items, non-color state meaning, and accessibility at the current baseline.
- Acceptance and Domain QA follow `quality-contract.md` and `design-qa-and-usability.md`; QA PASS is not approval.
