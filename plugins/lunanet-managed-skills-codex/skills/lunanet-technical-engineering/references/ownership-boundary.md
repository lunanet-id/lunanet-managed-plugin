# Ownership Boundary

## Engineering-controlled objects
Actual technical implementation/runtime state; implementation, integration, technical change, deployment, migration, operation, troubleshooting, recovery, maintenance, evolution and decommissioning; Implementation/Runtime/Deployment Architecture; LLD; physical database/data-pipeline realization; actual topology; code/module/environment/CI-CD/observability/recovery/AV-media/AI-runtime/edge-device architecture; technical validation and Engineering Domain QA; actual-state/platform/version/runtime evidence.

## Excluded responsibility
- Business & Solutions: need/opportunity, target Technical/Solution Architecture, HLD, target sizing/value and solution-option ownership.
- Project: scope/WBS/schedule/milestone/resource/control, delivery acceptance, handover/closure.
- Design & Product UIUX: journeys, IA, interaction/state design, canonical editable design, visual approval, Design Freeze.
- Document & Operations: artifact formatting, document control, records/publication.
- Legal/Compliance: legal/regulatory/contractual/privacy/certification/conformity interpretation/ownership.
- Finance/Procurement: accounting/tax/budget approvals, authoritative economics, sourcing/award/payment.
- Commercial/Growth: market/GTM/positioning/pricing/offer/negotiation/sales/account/customer commitment/revenue.
- CWS: Operational Service continuity only.
- Governance, signature, human approval and business/UAT acceptance remain external.

## Action authorization
A request for analysis/review/QA does not authorize mutation. READ/EDIT/TEST/COMMIT/PUSH/PR/MERGE/DEPLOY/INSTALL and equivalent actions are distinct and require current authorization as applicable.

## External Business/Product interface
Engineering returns implementation feasibility, actual behavior, dependency/capacity/constraint and technical lifecycle evidence. It does not define product/business policy, commercial promise, business acceptance or market/customer commitment.

## External Service Management interface
Engineering returns runtime health, technical incident/problem facts, maintenance/recovery evidence, observability/capacity state and technical remediation constraints. It does not assume service-management governance, SLA/customer communication or business acceptance.

Resolve current external authority dynamically; never invent a universal owner when current authority does not establish one.
