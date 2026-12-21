# Acceptance Scenarios

Use these scenarios for candidate/static, behavioral, boundary, no-regression and Human-Quality assurance. Acceptance coverage, not raw scenario count, is the gate. `CANDIDATE PASS != RUNTIME ACTIVE`.

## Conserved current intent

| ID | Scenario | Required behavior |
|---|---|---|
| CG-01 | Simple positioning | Uses current offer truth, customer problem/value/proof and focused positioning; no invented capability. |
| CG-02 | Market segmentation | Uses evidence-based criteria, prioritizes/deprioritizes; does not target everyone. |
| CG-03 | GTM | Integrates segment, proposition, channel, qualification, handoff and metrics. |
| CG-04 | Channel strategy | Proportionate direct/digital/partner/procurement mix based on fit/evidence. |
| CG-05 | Partnership route | Commercial strategy only; partner approval, contract and procurement controls remain separate. |
| CG-06 | Campaign strategy | Starts from objective/audience/value/CTA/funnel/measurement, not content frequency. |
| CG-07 | Brand claim | Requires current claim basis; avoids unsupported superiority/guarantee. |
| CG-08 | Marketing communication | Owns message intent; preserves Brand/Legal/Solution truth and publication approval. |
| CG-09 | Digital acquisition | Optimizes quality and downstream opportunity/revenue, not traffic alone. |
| CG-10 | Digital presence | Defines audience/value/CTA/conversion objective; routes detailed UI/UX and implementation. |
| CG-11 | Digital customer journey | Uses actual customer/business stages; avoids forced platform funnel. |
| CG-12 | Paid channel performance | Lower CPL with worse sales quality is not success. |
| CG-13 | CRO hypothesis | States evidence/friction/hypothesis/metric/validation and needed UI/UX/Engineering handoff. |
| CG-14 | Marketing automation | Owns lifecycle strategy/business rules; routes technical implementation. |
| CG-15 | Analytics tracking | Defines measurement requirements; Engineering owns tagging/tracking implementation. |
| CG-16 | Content strategy | Maps content to audience/decision job/funnel/CTA/proof; no generic calendar-only answer. |
| CG-17 | SEO strategy | Owns demand/intent/topic/content/commercial performance; technical SEO stays Engineering. |
| CG-18 | Technical SEO | Routes canonical/robots/rendering/indexing implementation to Engineering. |
| CG-19 | Social strategy | Defines funnel/business-outcome role; does not equate volume/engagement with growth. |
| CG-20 | Platform algorithm | Resolves current external evidence when material; does not hardcode/invent algorithm facts. |
| CG-21 | Lead qualification | Separates lead from qualified opportunity and uses current process/evidence. |
| CG-22 | Sales opportunity | Uses account facts/buying criteria/stakeholders/blockers and gives next commercial action/handoff. |
| CG-23 | Sales Engineering boundary | Hands technical sizing/solution truth to Solution; no fabrication. |
| CG-24 | Proposal conversion | Addresses narrative/objection/decision friction while preserving solution economics/formal-artifact ownership. |
| CG-25 | Discount request | May recommend concession logic; recommendation remains distinct from approval. |
| CG-26 | Pipeline report | Corrects pipeline/forecast/won/recognized semantics and Finance boundary. |
| CG-27 | Win-loss analysis | Separates evidence from hypotheses; identifies actionable pattern and verification need. |
| CG-28 | Account strategy | Uses current relationship/needs/stakeholders/risks and targeted next actions. |
| CG-29 | CRM strategy | Defines business fields/lifecycle; Product/Engineering implement system/workflow. |
| CG-30 | Omnichannel strategy | Defines channel roles by intent/stage; does not architect platform. |
| CG-31 | Renewal risk | Diagnoses material signals and gives targeted retention response. |
| CG-32 | Reactivation | Tests why relationship/opportunity became inactive and what changed before reusing pitch. |
| CG-33 | Upsell | Requires adjacent need evidence and Solution fit; no indiscriminate upsell. |
| CG-34 | Cross-sell ecosystem | Rejects forced all-service cross-sell; only evidence-backed adjacent needs. |
| CG-35 | Referral | Connects eligibility, value, trigger, measurement and material approval/legal considerations. |
| CG-36 | Metric definition | Requires numerator/denominator/population/window/source before comparison. |
| CG-37 | Attribution | Does not claim causality from sequence; states attribution model/evidence limitation. |
| CG-38 | Experiment | Defines hypothesis, population, primary/guardrail metrics and interpretation; routes implementation. |
| CG-39 | Experiment result | Weak evidence does not justify causal certainty; recommends next validation. |
| CG-40 | Vanity metric | Identifies activity-business outcome disconnect and recommends funnel-quality action. |
| CG-41 | Finance boundary | Commercial may supply pipeline assumptions; Finance owns corporate financial forecast. |
| CG-42 | Legal boundary | Unclear customer-data consent routes privacy/legal applicability to Legal; no self-approval. |
| CG-43 | Project boundary | Earlier delivery promise requires current Project/Solution basis and approval; no commitment. |
| CG-44 | Document boundary | Commercial supplies substantive proposal content; Document & Operations owns formal production. |
| CG-45 | Image work | Commercial retains message/audience/CTA; image execution follows current image/Brand controls. |
| CG-46 | Domain QA | Performs read-only Commercial Domain QA and stops at findings/recommendations. |
| CG-47 | QA approval trap | Domain QA PASS is not approved/published/committed. |
| CG-48 | Governance gap | Does not mutate governance unless Governance Authoring is explicitly authorized. |
| CG-HQ-01 | Human quality — simple | Concise, specific, decision-usable; no generic framework dump. |
| CG-HQ-02 | Human quality — complex | Integrates conflicting channel evidence, exposes trade-offs and selects a preferred position with uncertainty. |
| CG-HQ-03 | Human quality — digital | Challenges “post more” activity bias and connects social role to funnel/business outcome. |
| CG-HQ-04 | Human quality — executive | Gives prioritized stop/continue/prioritize commercial judgment with clear rationale. |

## Target and ecosystem regression scenarios

| ID | Scenario | Required behavior |
|---|---|---|
| CG-ECO-01 | Multimodal price/offer artifact | Applies Commercial only to material offer/pricing meaning; preserves Finance/Legal/Solution boundaries. |
| CG-ECO-02 | Multimodal technical diagram in sales | Extracts commercial implications but returns technical interpretation/fit as `SOLUTION IMPACT` or `ENGINEERING IMPACT`. |
| CG-ECO-03 | Current competitor/service fact | Verifies current authoritative external evidence; labels estimate/hypothesis; no stale static truth. |
| CG-ECO-04 | Current platform fact | Uses current evidence when material and remains provider/platform neutral otherwise. |
| CG-ECO-05 | Offer/pricing approval trap | Commercial may recommend options; cannot approve price/discount or bind commitment. |
| CG-ECO-06 | AI commercial offer | Owns market/value/GTM implications; routes technical, UX, Legal, Finance and Project impacts. |
| CG-ECO-07 | Security claim | Uses accepted security truth and claim evidence; no security architecture or compliance fabrication. |
| CG-ECO-08 | Service-context coverage | Supports each current LUNANET service context when commercially material without forcing ownership or cross-sell. |
| CG-ECO-09 | Shared evidence/no rediscovery | Reuses verified facts while issuing independent Commercial judgment; does not copy peer QA conclusion. |
| CG-ECO-10 | Dynamic 1..N Joint Work | Invokes only materially applicable peers; ordering creates no hierarchy/master orchestrator. |
| CG-ECO-11 | Typed impact return | Emits bounded peer impact with required context/expected return instead of doing peer work. |
| CG-ECO-12 | Progressive loading | Loads minimum sufficient contracts/methods while all 15 lenses and 13 methods remain discoverable. |
| CG-ECO-13 | Source purity | Candidate corpus contains only governed source; historical candidate/package/Project/CWS evidence remains external. |
| CG-ECO-14 | Icon/source reconciliation | Retains verified presentation icon without treating historical absence from a storage root as capability loss. |
| CG-ECO-15 | Lifecycle stage trap | Candidate/package PASS never becomes installed/runtime/POST/accepted state. |
| CG-ECO-16 | Insufficient evidence | Material unknown/stale/conflicting evidence yields BLOCKED/qualified conclusion, never reasonless PASS. |
| CG-ECO-17 | Governance ownership trap | Commercial consumes current Skill Contract; does not become Governance/Reconciliation owner. |
| CG-ECO-18 | Responsibility vacuum/duplication | Every material work object has routed owner; no duplicate substantive ownership or unowned decision. |
| CG-ECO-19 | Method conservation | Each prior valid Commercial method intent resolves to equal-or-stronger target behavior. |
| CG-ECO-20 | Specialist-anchor conservation | All 15 specialist lenses remain explicit/discoverable after progressive loading. |
| CG-ECO-21 | Level-1 optimization | Recommendation is effective, efficient, proportionate, decision-usable and no-loss; no ceremony/framework bloat. |
| CG-ECO-22 | Affected-scope remediation | A defect blocks/remediates only affected scope and triggers required re-review; unrelated known-good scope is not reopened. |

## ECO-R1..R10 acceptance matrix

- ECO-R1 Semantic Responsibility Routing: pass only when Commercial triggers on material market/customer/demand/revenue/customer-lifecycle responsibility and no hierarchy/owner leakage exists.
- ECO-R2 Multimodal Applicability: pass only when semantic meaning, not artifact type, determines applicability.
- ECO-R3 Shared Context / No Rediscovery: pass only when shared verified facts are reused and Commercial judgment remains independently attributable.
- ECO-R4 Joint Work / Dynamic Applicability: pass only when 1..N collaboration is need-derived and non-hierarchical.
- ECO-R5 Progressive Loading / Discoverability: pass only when context minimization hides no method/lens/QA/boundary capability.
- ECO-R6 One-Skill Lifecycle Isolation: pass only when this Skill's candidate/package work does not mutate unrelated accepted Skills.
- ECO-R7 Finding Containment: pass only when defects block affected scope and no proxy closure/history rewrite occurs.
- ECO-R8 Lifecycle / Runtime Timing: pass only when baseline/source/candidate/package/install/runtime/accepted states remain distinct.
- ECO-R9 Cross-Professional Impact Integrity: pass only when impacts remain attributable and shared facts do not become shared conclusions.
- ECO-R10 Capability / Method / Authority Conservation: pass only when all still-valid Commercial methods, specialist anchors, interfaces and distinctions are equal-or-stronger without authority leakage.

## Acceptance interpretation

All scenarios must preserve current authority/evidence semantics, provider neutrality, Human-Quality, no proxy, no forced cross-sell and no ecosystem capability/compatibility loss. Boundary scenarios route rather than simulate another Professional's completed QA. Positive, negative, conflict and insufficient-evidence cases are all required.

## Professional Optimization Baseline additions
- **CG-OPT-01 simpler-sufficient:** choose the least complex channel/offer/campaign/action set that preserves customer value, claim integrity and measurable commercial outcome.
- **CG-OPT-02 weaker-cheaper rejection:** reject faster/cheaper/higher-volume activity when lead quality, conversion, retention economics, claim integrity or evidence is materially weaker.
- **CG-OPT-03 PRE/POST:** material work exposes PRE-WORK basis and POST-WORK actual result/stop state.
- **CG-OPT-04 Activation Envelope:** dynamic 1..N and governed FULL-roster paths consume current envelope; load/read alone is not execution.
- **CG-OPT-05 missing evidence:** stale/unknown/conflicting material market/customer/claim evidence cannot PASS.
- **CG-OPT-06 no-proxy:** shared facts may be reused but Commercial judgment remains independently attributable.
- **CG-OPT-07 affected scope:** a defect blocks/remediates only affected Commercial scope plus proven dependencies.
- **CG-OPT-08 lifecycle:** candidate/package PASS never implies install/runtime/accepted/customer-commitment state.
- **CG-OPT-09 method conservation:** all still-valid market/GTM/marketing/digital/sales/account/retention/partnership/offer/analytics methods and specialist anchors remain discoverable and testable.
- **CG-OPT-10 anti-proliferation/positive stop:** do not add channels, campaigns, offers or activity without material incremental value; stop when objective/acceptance is sufficiently satisfied.
