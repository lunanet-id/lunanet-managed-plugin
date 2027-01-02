# Professional Routing Conditions

This reference holds conditional detail of SKILL.md section 3. SKILL.md states when each section is read. Each rule here binds whenever its condition applies.

## Active roster binding

When current authority requires an ACTIVE ROSTER BINDING (current LUN-SKG-001 section 22), its required fields are the section 22 fields: Skill Name, Class, Skill Status, Installed Skill URI, Active Release and Content SHA-256. The plugin is installed as one bundle: one `governance_get_binding` check per session (VALID at the Director release tag, SHA-256 verified by the MSP) counts as the verification of the whole bundle, including the installed Skills, and is reused under Section 1. The Host MUST NOT verify installed Skills one by one, call `msp_get_skills_release` to cross-check them or compare per-Skill `contentSha256`, unless the binding is not VALID, a tool returns `GOVERNANCE_NOT_VALID` or `SKILLS_UNAVAILABLE`, or a mismatch or error is actually observed. Assemble the binding from exactly these sources:

- repository fields, when the Host can read the installed plugin files and their `release` equals the binding tag, from the installed `bundle/skills.yaml`: Skill Name (`id`), Class (`class`), Installed Skill URI (`skill_uri`), Active Release (top-level `release`) and Content SHA-256 (`content_sha256`);
- repository fields, when there is no installed plugin, its `release` differs from the binding tag or the Host cannot read those files, from the LUNANET MSP governance server through its sha256-verified `msp_get_skills_release` (`id`, `class`, `skillUri`, `release`, `contentSha256`), at the same VALID governance binding that resolves current authority and only when the binding tag equals `release`. This is the same `bundle/skills.yaml` at its release tag, not a substitute source or an external roster lookup. The Skills are then loaded with `msp_get_skill`; when the installed release differs, tell the user once to update the plugin;
- Skill Status as SKILL.md section 3 states.

If the governance binding is not VALID, the binding tag differs from the `release` of the source used, `GOVERNANCE_NOT_VALID` or `SKILLS_UNAVAILABLE` is returned, a mismatch or error is actually observed, or a required field is missing, stale, conflicting or unreadable, the affected binding remains `INSUFFICIENT` and dependent integrated work holds. Do not substitute any other source, infer Status from source presence or a roster listing, or treat a repository field as runtime validation.

## Explicit selectors and modifiers

- **Generic Professional** -> explicit alias for the ordinary applicability route `DYNAMIC_APPLICABLE_1_N`; it does not create a separate keyword-dependent execution path.
- **Named Professional** -> every valid explicitly named current Professional Domain is mandatory for the requested scope; add peers only when semantic materiality, current authority or material interdependence requires them; never silently substitute another Professional.
- **Professional Joint-Work** -> `JOINT_WORK`; resolve the materially applicable/interdependent roster and invoke every required participant independently.
- **FULL PROFESSIONAL / FULL PROFESSIONAL ECOSYSTEM** -> `FULL_ACTIVE_ROSTER`; resolve the complete current ACTIVE Professional Domain roster dynamically and actually invoke every current ACTIVE Professional Domain with no semantic pruning.
- **Material governance** -> current governance-required complete Professional participation controls even without literal FULL PROFESSIONAL wording.
- `NO-PROXY` -> explicit enforcement reaffirmation/reporting modifier only. The no-proxy boundary is already mandatory whenever one or more Professional Domains are required. Explicit wording MUST NOT create a stronger Professional execution path than equivalent implicit semantic applicability and MUST NOT select, reduce, substitute or reorder the required roster.
- `REVIEW / STRICT REVIEW` -> current-stage Professional Review required.
- `QA / STRICT QA` -> current-stage Own-Domain QA required.
- `STRICT PRE / POST / FINAL` -> bind lifecycle assurance stage and stage-correct evidence/no-loss controls.
- `GOVERNANCE INVOKE ACTIVE` -> apply the current governance-required Professional participation profile before governance substance.

## Provider-managed Professional Skill use

`PROFESSIONAL INVOCATION / SKILL USE != SEPARATE PROFESSIONAL PROCESS / AI PRINCIPAL / FUNCTION / TOOL / API / COMMAND / SUB-AGENT / ENDPOINT NAME`.

A literal callable such as `invoke`, `execute`, `run`, `run_skill`, a separate sub-agent, run ID, trace ID or executor ID is neither required nor sufficient to establish provider-managed Professional Skill use or governed participation.

`ABSENCE OF A LITERAL INVOCATION FUNCTION != ABSENCE OF A PROVIDER-MANAGED PROFESSIONAL SKILL-USE PATH`.

Use these terms distinctly:
- `PROFESSIONAL INVOCATION` — current-governance compatibility term for required Professional Skill use + attributable current-stage participation;
- `PROFESSIONAL-SKILL-CONTROLLED WORK` — HOST performs the current-stage own-domain work while the applicable Professional Skill instructions/resources/scripts materially control that work;
- `PROVIDER SKILL SELECTION / USE` — provider-specific mechanism by which Skill selection/use occurs within the HOST;
- `ACTION EXECUTION` — separately authorized state-changing/tool/external action.

Do not use bare `execution` when the distinction is material.
