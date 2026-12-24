# LUN-SKG-001 method text, part 2: Skill conflict gate, build, release and runtime lifecycle

This file holds method text of LUN-SKG-001, moved verbatim by Director decision. LUN-SKG-001 points to it; it keeps the same normative force, section numbers and approval rule as that authority.

# 24\. SKILL CONFLICT RESOLUTION GATE

Before CREATE/UPDATE Skill, resolve Master Context → LUN-SKG-001 → Skill Roster → existing active sources, reusing still-valid current bindings/pointers instead of rediscovering them. Check exact-name collision, functional duplicate, semantic applicability/trigger overlap including keyword false-positive/false-negative and multimodal evidence cases, capability duplication, common-contract duplication, Skill Class collision/misclassification, false service classification, false Professional Responsibility Scope, Professional Responsibility / Service-Owned-State boundary conflict, professional role conflict, QA-model / QA-boundary conflict, governing-service-contract implementation overlap or unclear operational ownership, governance-contribution overlap, governance duplication, authorization conflict, connector/persistence-routing conflict, Joint Work/handoff conflict, competing substantive source-of-truth, service-state/SOT leakage, master-orchestrator leakage by a Professional Domain or Operational Service, capability/behavior regression, portfolio misalignment, source/runtime drift, and whether a platform-native/execution-provider capability already satisfies the execution need without justified recurring professional or operational-service ownership. Preserve four distinct layers: APPLICABILITY/TRIGGER \!= PROFESSIONAL RESPONSIBILITY / SERVICE-OWNED BOUNDARY \!= EXECUTION MECHANISM/PROVIDER \!= ACTION AUTHORIZATION. Professional Domain applicability/responsibility resolution MUST precede provider/tool selection where a current Professional Domain is materially applicable to the work. PLATFORM-NATIVE CAPABILITY OVERLAP MUST be considered before creating a new execution-only Skill.

Valid results: CREATE; UPDATE EXISTING; MERGE INTO EXISTING; NARROW / NORMALIZE; NO CHANGE; STOP — CONFLICT. Default is extend/update existing before overlapping new Skill.

# 25\. SKILL CREATE / UPDATE WORKFLOW

REQUEST → Reuse/Resolve Current Master Context Binding → LUN-SKG-001 → Skill Roster → Existing Source Check → Semantic Applicability/Trigger Resolution → SKILL CLASSIFICATION GATE → Class-Appropriate Professional Responsibility / Service-Owned Boundary Resolution → Execution Mechanism/Provider Resolution → Stage-Specific Action Authorization Check → Platform-Native Capability Overlap Check → Existing Capability \+ Common-Contract Inheritance Baseline → Explicit Legacy Constraint Disposition → No-Regression Gate → Conflict Gate → Skill Creator when a managed Skill is justified → Build/Modify Candidate → Class-Appropriate Capability Review → LUNANET Context Review → Class-Appropriate QA Review → Governance-Contribution Boundary Review → Static Validation → Trigger/Behavior/Boundary/Negative Applicability Validation → Cross-Skill Regression → Human-Quality Review → Package skill.zip → Candidate Release Record → Install/Replace only when separately authorized → ACTUAL Post-Install Functional Test → Source/Runtime Reconciliation → Promote ACTIVE only after PASS and required approval → Update Canonical Source/Roster only within authorized scope → Reconcile LUN-SKG-COL-001 ACTIVE Skill Profile / Change Log when separately applicable/authorized → preserve prior valid ACTIVE release as SUPERSEDED/HISTORICAL when applicable → Close lifecycle only after required documentation and validation are coherent. Individual Skills inherit the common LUN-SKG contract and MUST NOT mechanically duplicate it; execution-provider availability never grants EDIT, TEST, COMMIT, PUSH, PR, MERGE, DEPLOY, publication, payment, signature, approval, external-send, design mutation, or other state-changing authority.  
Candidate branch: if a candidate never validly reaches ACTIVE and is failed/rejected/withdrawn/abandoned/terminated, DO NOT RETIRE IT. Record the termination basis, complete applicable destruction impact/safety and protected-record checks, obtain explicit Director destruction approval, then remove/destroy candidate-only managed-Skill artifacts/control-plane entries and verify absence. If the failed candidate was an update to an existing valid ACTIVE Skill, preserve the existing valid ACTIVE Skill and its legitimate history.  
If the need is adequately served by a platform-native capability without durable recurring managed ownership of professional/domain responsibility or an operational service contract/state/lifecycle/QA responsibility, do not create an execution-only duplicate Skill.

## 25.1 INDIVIDUAL MANAGED-SKILL TRANSACTION & FAILURE ISOLATION

When a governed transformation requires multiple managed Skills to be reconstructed, validated, installed or promoted, each Skill/service MUST remain an individually controlled lifecycle transaction unless current authority explicitly defines a different safe atomic unit. ONE MANAGED SKILL TRANSACTION \= one accepted current baseline \+ one bounded candidate \+ class-appropriate PRE assurance \+ static/package validation \+ separately authorized install when applicable \+ actual runtime functional validation \+ source/package/runtime reconciliation \+ class-appropriate POST QA \+ one accepted boundary.

# 

BATCH RECONSTRUCTION, BATCH INSTALL or BATCH ACTIVE PROMOTION MUST NOT be used when they would prevent independent evidence, rollback, failure isolation, source/runtime reconciliation or class-appropriate acceptance. A failed candidate/install/runtime transaction stops that transaction. Unrelated known-good ACTIVE Skills/services remain controlling and MUST NOT be invalidated merely because another transaction failed.

# 

If the failed transaction may materially invalidate another accepted transaction through an actual shared dependency, stop only the materially affected dependency chain, establish the impact with current evidence, and preserve all unrelated known-good state. Do not advance a dependent next transaction until the failed state is reconciled or explicitly deferred by proper authority.

# 

Operational dependency ordering does not create governance or class hierarchy. Where an approved Project/transition plan requires an OPERATIONAL\_SERVICE to reach validated stability before Professional Skill runtime mutation, that dependency controls execution order only; it does not create Professional Domain, governance, Project, reconciliation or approval authority for the service.

# 

## 25.2 DETERMINISTIC MANAGED-SKILL BUILD-TO-FINAL LIFECYCLE

## APPROVED/FROZEN CANDIDATE

## → AUTHORIZED BUILD

## → EXACT BUILT SOURCE

## → BUILD READBACK / SOURCE IDENTITY

## → DURABLE BUILT-SOURCE CHECKPOINT \+ READBACK

## → STRICT PRE

## → PACKAGE BUILD / PACKAGE VALIDATION

## → DURABLE EXACT-PACKAGE UPLOAD \+ HASH/SIZE/FILE-ID READBACK

## → SOURCE↔PACKAGE RECONCILIATION

## → DELIVER EXACT skill.zip

## → INSTALL AUTHORIZATION / INSTALL

## → existing lifecycle continues unchanged.

## 

## DURABLE BUILT-SOURCE CHECKPOINT REQUIREMENT

## Before build/release STRICT PRE may close PASS, the exact built source object being assessed MUST be durably retrievable from the canonical managed-Skill release/evidence plane or another explicitly authorized durable repository location. Minimum deterministic identity: Skill/release/candidate ID; repository path and commit, or the exact locator in that authorized durable repository location; file manifest/count; source identity/hash manifest where applicable; candidate/frozen lineage; readback PASS.

## NO DURABLE EXACT BUILT SOURCE \= STRICT PRE NOT COMPLETE.

## 

## DURABLE EXACT-PACKAGE REQUIREMENT

## Before package delivery/install authorization, the exact package bytes MUST be durably retained in the Skill Roster repository under a release tag; record tag/commit, SHA-256, size and package-member count where applicable.

## NO DURABLE EXACT PACKAGE \= NO DELIVERY / INSTALL AUTHORIZATION.

## A reconstructed/repacked archive MUST NOT be relabeled as the prior accepted exact package unless byte identity is proven.

## 

## For each accepted Managed Skill release, the Skill Roster repository MUST preserve one durable release unit containing or deterministically pointing to:

## 00 Release Manifest;

## 01 Exact Built Source;

## 02 Exact Package;

## 03 Build/Source Identity;

## 04 Strict PRE;

## 05 Package Validation;

## 06 Install/Runtime Evidence;

## 07 Strict POST;

## 08 Activation/Roster/Active-Source Reconciliation;

## 09 Strict FINAL;

## 10 Closeout/Recovery.

## skills/ in the Skill Roster repository holds current ACTIVE source only; release evidence stays outside skills/.

## PROJECT / CHAT / TEMP SESSION MAY PRODUCE RELEASE EVIDENCE; THEY MUST NOT BE THE SOLE LONG-TERM HOLDER OF AN ACCEPTED RELEASE.

## 

# For an EXISTING managed Skill whose exact candidate/baseline has completed the applicable candidate approval/freeze gate and whose implementation/build is explicitly authorized, the controlled build/release execution order is mandatory:

# APPROVED/FROZEN CANDIDATE → AUTHORIZED BUILD → EXACT BUILT SOURCE → BUILD READBACK / SOURCE IDENTITY → STRICT PRE → PACKAGE BUILD / PACKAGE VALIDATION → DELIVER EXACT skill.zip \+ RECORDED SHA-256 → INSTALL AUTHORIZATION / DIRECTOR-OR-AUTHORIZED-OPERATOR INSTALL → INSTALL READBACK → ACTUAL RUNTIME FUNCTIONAL VALIDATION → SOURCE/PACKAGE/RUNTIME RECONCILIATION → STRICT POST → REQUIRED ACTIVATION/ACCEPTANCE APPROVAL → ACTIVE SKILL ROSTER PROMOTION → skills/ CURRENT-ACTIVE RECONCILIATION → MATERIALLY APPLICABLE ROSTER / RELEASE / RUNTIME / PROJECT / LUN-SKG-COL CURRENT-PROFILE SYNCHRONIZATION → STRICT FINAL → APPLICABLE CONTROLLED CLOSEOUT.

# BUILD/RELEASE STRICT PRE OBJECT \= the exact built source intended to be packaged and delivered. Any earlier candidate/readiness assurance does not substitute for this build/release STRICT PRE.

# NO STRICT PRE PASS \= NO PACKAGE DELIVERY.

# PACKAGE PASS \!= INSTALL AUTHORIZATION.

# INSTALL CONFIRMATION \!= RUNTIME PASS.

# RUNTIME PASS \!= STRICT POST PASS.

# STRICT POST PASS \!= ACTIVE PROMOTION.

# ACTIVE PROMOTION \!= SYNCHRONIZED.

# SYNCHRONIZED \!= STRICT FINAL PASS.

# The package delivered for human/operator installation MUST be the exact package built from the STRICT PRE-passed source and MUST retain deterministic package identity, including SHA-256 while within controlled lifecycle/evidence scope. Any material source change after STRICT PRE invalidates the affected PRE/package identity and requires affected lifecycle re-entry before delivery.

# STRICT POST assesses the actual installed/runtime result and reconciliation evidence. Only after STRICT POST PASS and the applicable human/Project activation or acceptance approval may the replacement release be promoted to ACTIVE and reconciled as the current ACTIVE source. STRICT FINAL assesses the actual ACTIVE \+ synchronized state and MUST NOT be run against candidate-only, package-only, installed-unverified, runtime-only, POST-only or unsynchronized state.

# Each managed Skill/service remains an individually controlled transaction under §25.1. Batch ordering MUST NOT collapse independent evidence, rollback, failure isolation, approval, acceptance or FINAL assurance.

# 26\. RELEASE, PACKAGE & RUNTIME STATE

Skill Status for a managed Skill that has completed a valid ACTIVE promotion: ACTIVE; SUSPENDED; RETIRED. RETIRED is reserved exclusively for a Skill that previously achieved valid ACTIVE state and is later withdrawn from forward-looking routing/current class-appropriate QA. Legitimate retirement preserves only the historical semantic/release/source/evidence lineage required by applicable records, audit and governance controls and does not transfer former ownership by default.  
Release Status for retained release history: CANDIDATE; ACTIVE; SUPERSEDED; FAILED; ARCHIVED. Candidate failure does not by itself create a Skill retirement state.  
Runtime Validation: NOT INSTALLED; INSTALLED — UNVERIFIED; PASS; DRIFT; UNKNOWN.

NEVER-VALIDLY-ACTIVE CANDIDATE RULE: a Skill candidate that never completed a valid ACTIVE promotion and is failed, rejected, withdrawn, abandoned, or otherwise terminated MUST NOT be classified as RETIRED. Its lifecycle disposition is candidate termination followed by controlled destruction/removal from the current managed-Skill ecosystem. It MUST NOT remain as a current Skill Roster entry, Trigger Map target, current managed-Skill profile, current collaboration participant, current routing dependency, or future ecosystem dependency solely for candidate-history purposes.  
Controlled destruction MUST NOT silently erase protected corporate/audit/legal/acceptance evidence. Before physical destruction, complete a Skill Destruction Impact & Safety Review covering lifecycle eligibility, runtime/current dependency, ownership/routing dependency, authoritative evidence dependency, retention/privacy/legal-hold/security requirements, exact target manifest, rollback/reference implications, and post-destruction verification. Physical deletion/destruction requires explicit Director authorization after the review reaches PASS — SAFE TO DESTROY.  
If an update candidate for an already valid ACTIVE Skill fails post-install validation or another lifecycle gate, terminate/destroy only that failed candidate as applicable; the existing validated ACTIVE release remains controlling unless separately changed under authorized governance.  
Candidate/static validator PASS does not automatically replace ACTIVE. ACTIVE promotion requires the complete applicable release/runtime acceptance gates, including actual installed-runtime functional evidence where required.

Every candidate/active package uses filename skill.zip and SHA-256 is recorded while that release is within controlled lifecycle/evidence scope. Living canonical Skill source does not use arbitrary Final/Latest/version/date filename patterns merely for convenience.

## 26.1 RELEASE-STATE SEPARATION & ACCEPTANCE CHAIN

# Candidate authoring/readiness, candidate approval/freeze, implementation/build authorization, exact built source, build/source validation, build/release STRICT PRE, package build/validation, package delivery, installation authorization/installation, install readback, runtime validation, source/package/runtime reconciliation, STRICT POST, activation/acceptance approval, ACTIVE Skill Roster promotion, current ACTIVE source reconciliation, current-profile/current-control synchronization and STRICT FINAL are distinct states and MUST NOT be collapsed into one PASS label. For an approved/frozen existing managed-Skill candidate after implementation/build authorization, the mandatory build/release execution order is §25.2. Any earlier candidate/readiness PRE or candidate assurance remains valid only for its own lifecycle object and MUST NOT substitute for build/release STRICT PRE against the exact built source.

# 

CANDIDATE PASS \!= ACTIVE. PACKAGE PASS \!= INSTALL PASS. INSTALL PASS \!= RUNTIME PASS. RUNTIME PASS \!= SOURCE/PACKAGE/RUNTIME RECONCILIATION PASS. QA PASS \!= HUMAN/DIRECTOR APPROVAL. Current operational inventory, source, package/release evidence, installed runtime and collaboration/profile truth remain separate sources and MUST agree before final lifecycle closure where each is applicable.

# 

A candidate may be prepared under an approved candidate-authoring scope without creating install/runtime authority. A known-good ACTIVE release remains controlling until the replacement transaction completes its applicable acceptance chain and explicit activation/promotion boundary.

# 

# 27\. SKILL RELEASE VALIDATION

# REQUIRED PROPERTY DETERMINES EVIDENCE METHOD.

# CURRENT-SESSION EVIDENCE is valid when it objectively proves the required behavior/property for the exact lifecycle object.

# FRESH / NEW CHAT is mandatory only when session independence, fresh bootstrap/discovery, prior-context isolation, stale-session refresh, or another materially relevant property requires a fresh session, or when current-session evidence cannot establish the requirement.

# STILL-VALID LAST KNOWN GOOD TEST EVIDENCE MUST BE REUSED unless proven materially invalidated.

# NEW RELEASE / NEW CHAT / REPEATED INVOCATION ALONE \!= EVIDENCE INVALIDATION.

# For every prior test, classify: STILL VALID; TARGETED REVALIDATION REQUIRED; INVALIDATED; NEW TEST REQUIRED.

# Retest only affected scope plus proven dependencies.

# A mandatory Fresh/New Chat matrix MUST NOT be imposed solely as lifecycle ritual when equivalent assurance is established by valid current-session or still-valid LKG evidence.

# MINIMUM-SUFFICIENT ASSURANCE MUST preserve IMPORTANT \+ ESSENTIAL \+ SUSTAINABILITY before EFFECTIVE \+ EFFICIENT optimization.

# 

Skill Release Validation is distinct from Domain QA or Service Integrity QA of LUNANET work products/service operations.

Applicable universal release acceptance includes STRUCTURE PASS; SKILL CREATOR VALIDATION PASS; SKILL CLASSIFICATION PASS; CLASS-APPROPRIATE CAPABILITY PASS; CLASS-APPROPRIATE QA PASS; LUNANET CONTEXT PASS; NO-REGRESSION PASS; TRIGGER PASS; BEHAVIOR PASS; BOUNDARY PASS; EXCLUSION PASS; CROSS-SKILL HANDOFF PASS; CROSS-SKILL CONFLICT PASS; HUMAN-QUALITY PASS; GOVERNANCE ALIGNMENT PASS; PACKAGE PASS; INSTALL PASS; POST-INSTALL FUNCTIONAL PASS; SOURCE/RUNTIME RECONCILIATION PASS. PROFESSIONAL\_DOMAIN additionally requires PROFESSIONAL ROLE PASS; PROFESSIONAL RESPONSIBILITY / BOUNDARY PASS; DOMAIN QA PASS. OPERATIONAL\_SERVICE additionally requires SERVICE CONTRACT ALIGNMENT PASS; SERVICE ROLE / STATE BOUNDARY PASS; PERSISTENCE / DURABILITY PASS when applicable; FAILURE / RECOVERY PASS; SERVICE INTEGRITY QA PASS; NO PROFESSIONAL DOMAIN RESPONSIBILITY LEAKAGE PASS; and NO MASTER-ORCHESTRATOR LEAKAGE PASS. CONTROL additionally requires BOOTSTRAP / BINDING PASS; ROSTER / PARTICIPANT PARITY GATE PASS; NO-PROXY PASS; PRECEDENCE PASS; and FAIL-CLOSED PASS. POST-INSTALL FUNCTIONAL PASS MUST be supported by actual execution evidence from the installed runtime for material behaviors being accepted. Source review, static validation, analytical scenario review, expected-behavior reasoning, package validation, or script self-test alone MUST NOT be represented as post-install functional PASS. Historical claims are requalified only when their evidence basis is shown to be insufficient.  
Where Professional-origin, invocation, no-proxy or participation-gate behavior is materially affected by a managed-Skill or governance change, POST-INSTALL FUNCTIONAL PASS MUST include actual runtime evidence for the materially applicable Professional-origin regression scenarios required by §12.1. Reading Skill resources, static source inspection, expected-behavior reasoning, package validation or analytical simulation alone is insufficient evidence of runtime Professional-origin integrity.

Validation depth is proportional to materiality and Skill risk. Candidate PASS \!= runtime ACTIVE until installation and post-install acceptance are complete.

# 28\. SOURCE / RUNTIME RECONCILIATION

PRE-ACTIVE / REPLACEMENT TRANSACTION:  
Exact STRICT PRE-passed release candidate source \= exact delivered package \= materially equivalent installed/runtime user-controlled Skill state → SOURCE/PACKAGE/RUNTIME RECONCILIATION PASS for the replacement transaction.  
Release candidate source/package/runtime mismatch → TRANSACTION DRIFT — STOP affected transaction and resolve provenance before ACTIVE promotion.  
POST-ACTIVE / CURRENT STATE:  
Canonical current ACTIVE source \= accepted installed/runtime user-controlled Skill state → CURRENT SOURCE/RUNTIME RECONCILIATION PASS.  
Canonical current ACTIVE source newer than accepted installed runtime → INSTALLATION DRIFT.  
Installed Skill materially newer/different from canonical current ACTIVE source → SOURCE DRIFT — STOP and resolve provenance before overwrite.  
A replacement candidate/source MUST NOT be called ‘canonical active source’ before valid ACTIVE promotion.

Platform-managed enrichment that does not materially alter user-controlled Skill behavior, trigger intent, or packaged source semantics is not source drift.

## 28.1 STRICT FINAL CURRENT-ACTIVE-SOURCE & STORAGE RECONCILIATION

# For a managed-Skill release transaction, STRICT FINAL requires the actual ACTIVE \+ synchronized state. In addition to applicable Professional/Service assurance, STRICT FINAL MUST verify all of the following when applicable:

# 1\. The Skill Roster identifies the exact current ACTIVE release, content SHA-256 and status.

# 2\. skills/\<skill\>/ at the current release tag is the canonical ACTIVE source and contains only the canonical Skill files.

# 3\. The current ACTIVE source is materially reconciled with the accepted installed/runtime user-controlled Skill state, subject only to explicitly classified non-material platform-managed enrichment.

# 4\. The release tag retains the release/package/hash/validation evidence outside skills/.

# 5\. 99\. Archive or another applicable protected historical/evidence location contains superseded/historical source and snapshots that must be retained, without those artifacts controlling forward-looking routing.

# 6\. LUN-SKG-COL current profile, current Project/control pointers, release/runtime references and materially applicable downstream routing reflect the accepted actual state and do not pre-claim future intent.

# 7\. No duplicate current source, stale active-release pointer, orphaned build artifact, package masquerading as source, snapshot/backup masquerading as current source, or historical artifact remains in a current-facing location.


# STRICT FINAL PASS proves the complete synchronized actual-state object within its assurance scope. It does not retroactively authorize an unapproved candidate, unauthorized build/install, missing activation approval, or earlier lifecycle divergence.

Part of this section stays in LUN-SKG-001 §28.1.

# LUN-AI-001 method text: subagent records and reporting

This section holds method text of LUN-AI-001, moved verbatim by Director decision. LUN-AI-001 points to it; it keeps the same normative force, section number and approval rule as that authority.

### 8.5.11 Records and Reporting

Each Professional output of a work step is one file whose header states the Professional, the governance binding (release tag and commit) and the sha256 of the inputs. The files are listed in a SHA256SUMS file and kept in Project records or, where none apply, with the work record.

Each report begins with the status line `Subagents: <number> · Tokens: <count> ACTUAL`. Where the host does not expose actual token use, it is `Subagents: <number> · Tokens: ACTUAL UNVERIFIED`, followed by ` · <count> ESTIMATE` where possible. The next line is the exceptions list, or `Exceptions: none`. It lists, with the controlling clause and whether a Director decision is needed: other subagent use, more than three subagents, high effort, tool gaps, reduced independence, reruns and HOLDs, and a statement disabling subagents.

A required receipt (§12.4) also records: number of subagents ("subagents: 0" where none); host and surface; effort; the governance binding where §8.5.7 applies; per subagent, the token estimate and the tokens used, by component (input, cache write, cache read, output) where exposed, as usage evidence only; and the exceptions with the outcome of reruns. A controlled working session (LUN-CWS-001) holds only a pointer to the receipt and checkpoint files.
