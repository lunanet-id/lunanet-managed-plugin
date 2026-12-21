# CWS Service Integrity Validation Matrix

Use this matrix for candidate/release assurance and runtime acceptance. Static/source PASS does not prove install/runtime PASS.

## A. Identity, class and authority

1. CWS is OPERATIONAL_SERVICE, not Professional Skill.
2. Service Role = Operational Continuity Service Controller.
3. QA = SERVICE_INTEGRITY_QA, not Domain QA.
4. Current LUN-CWS-001 is dynamically resolved.
5. Current LUN-SKG-001/LUN-SKG-COL-001 are resolved when managed-Skill lifecycle is material.
6. Project truth comes from Project authority/Tracker, not CWS inference.
7. Historical CWS state cannot override current authoritative truth.
8. CWS has no Project/governance/business approval or master-orchestrator authority.

## B. Invocation and target resolution

9. Direct first-token `/cws` recognized.
10. Mention/question/example/quote/documentation does not execute.
11. Natural-language mapping requires deterministic authorized action+target.
12. Exact Session ID wins.
13. Explicit Session Name uses exact normalized then case-insensitive normalized equality.
14. One verified Current Operational Target supports omission only where grammar permits.
15. No verified target => STOP.
16. No target guessing from any file store or connector, or from latest/only/recency/Project/objective/chat title.
17. `/cws list` never selects a target.
18. Distinct Session IDs coexist without false conflict.
19. Same Session ID conflicting binding fails closed.
20. Attachment and operational target remain distinct.

## C. Help and command grammar

21. `/cws` aliases `/cws help`; NO_WRITE.
22. Help lists start/list/status/status full/update/handover/rollover/resume/stop/remove.
23. Help states status/update/handover/stop optional-ref rule.
24. Help states rollover/resume/remove require explicit ref.
25. Help states compact/full modes and reserved `full`.
26. Help states fail-closed ambiguity/no target guessing from any file store or connector.
27. Help states whole-session-folder STOPPED-only remove/archive; no ordinary physical delete.

## D. Status and minimization

28. Compact/full status are NO_WRITE.
29. Logical routing resolves Session Folder -> Manifest -> sole ACTIVE generation.
30. `full` parsed as mode token.
31. Ambiguous target stops.
32. Full status exposes only minimum session/storage/integrity/resume data.
33. No credentials/secrets/transcript/full Project/domain/source dumps.
34. PARTIAL/DEGRADED limitations disclosed.

## E. Start and identity allocation

35. Start requires explicit Session Name.
36. New context does not inherit another session Project binding.
37. Current template validated before creation.
38. Exactly 11 tabs verified.
39. Structural Schema 3.1 controls are verified and governing service authority is dynamically resolved; Service Version metadata is not used as an authority selector.
40. Complete current+archive identity enumeration required.
41. Next NNN=max valid historical+1; no gap recycle.
42. Incomplete discovery stops.
43. Pre-create and pre-INITIAL-COMMIT collision rechecks.
44. Creates exactly one Session Folder + minimal Manifest + G001.
45. INITIAL PREPARE/COMMIT and full checkpoint/snapshot read back.
46. Manifest/G001 identity and initial reconstruction coherent before ACTIVE/PASS.

## F. Lifecycle, attachment and disposition

47. Handover preserves ACTIVE lifecycle and detaches only after PASS.
48. Resume supports ACTIVE+DETACHED and STOPPED+DETACHED.
49. Resume works without handover.
50. Stop affects only CWS and creates STOP full boundary.
51. Repeated coherent stop idempotent.
52. Remove requires explicit target + STOPPED.
53. ACTIVE remove BLOCKED with stop next.
54. Remove archives the whole Session Folder including Manifest/generations.
55. Remove preserves Session ID/history and does not physically delete by default.

## G. Capacity preflight and row cap

56. Physical last-used row, not allocated rowCount, drives capacity.
57. Hard ceiling is row 1000 including header on every canonical tab.
58. Preflight uses complete pending transaction row plan.
59. Preflight includes calculated minimum safe rollover-closure rows.
60. No arbitrary percentage/fixed unvalidated reserve substitute.
61. If any projection >1000, rollover occurs before semantic PREPARE.
62. Original transaction is re-preflighted after rollover.
63. No meaningful row >1000 is committed in normal Schema 3.1 storage operation.
64. Allocated rowCount=1000 with low used rows does not trigger rollover.

## H. Storage generation, Manifest and fencing

65. Session ID remains immutable across generations.
66. Session Folder remains stable.
67. Generation IDs monotonic G001..Gn.
68. Manifest is a native Google Sheet `00 - Session Manifest` with exactly one `00 - Manifest` Key|Value tab and the required fixed v1.0 keys; it is not second journal/SOT.
69. Manifest active pointer resolves exact Workbook/Generation and required rollover/fencing keys use the controlled vocabulary.
70. Manifest fresh-read + expected active Generation/Epoch + bounded update + immediate readback is enforced; Storage Epoch is verified before state-changing write.
71. Stale writer on superseded Epoch rejected.
72. Normal invariant exactly one writable ACTIVE generation.
73. Brief zero-active during cutover permitted.
74. More than one writable ACTIVE generation fails closed.
75. SEALED predecessor rejects normal writes.
76. SEALED is not falsely represented as WORM/tamper-proof.

## I. Rollover engine

77. Manual `/cws rollover` and automatic pre-write rollover use same engine.
78. Rollover preserves Session ID/name/objective/context/Project/lifecycle/attachment/Conversation lineage/authorization/current effective material instructions/material participant-accountable-function continuity including Professional continuity where applicable.
79. Rollover changes only storage identities/state such as Generation/Workbook/Epoch.
80. One deterministic correlation and successor allocated.
81. Semantic writes fenced before cutover.
82. Successor begins PREPARED/non-ordinary-writable.
83. Successor opening full reconstruction boundary complete and read back.
84. Global Event/Checkpoint/Snapshot/Decision/etc. sequences do not reset.
85. Predecessor closing boundary created where capacity permits.
86. Legacy exhausted predecessor is not forced to accept invalid closure rows.
87. Predecessor SEALED before successor ordinary ACTIVE.
88. Manifest pointer/Epoch advanced and read back.
89. Successor becomes sole writable ACTIVE generation.
90. `STORAGE_ROLLOVER` checkpoint/lineage resolves predecessor/successor evidence.
91. Interrupted rollover recognizes/reuses same successor/correlation.
92. Interrupted rollover never blindly creates G003/duplicate successor.
93. Zero-active with coherent in-progress evidence enters deterministic recovery.
94. Conflicting/multiple-active/unrecognized state fails closed.

## J. Journal, persistence and reconstruction

95. Every possible write classified NO_WRITE/BOUNDED_DELTA_EVENT/CHECKPOINT_REQUIRED.
96. Read-only work creates zero persistence.
97. QA labels alone do not create persistence.
98. Event Seq/ID unique and global-monotonic across generations.
99. Previous Event points to immediate predecessor across generation boundary as applicable.
100. COMMIT references exact PREPARE/correlation.
101. Required Event row complete.
102. Projection Source Event resolves.
103. Decision/WTR/Checkpoint/Snapshot IDs unique.
104. Checkpoint->Snapshot/Through Event/Previous Checkpoint resolve.
105. Prepared/uncommitted and orphan projections non-effective.
106. ACTIVE generation opening/latest full boundary + later commits reconstruct current state.
107. Normal resume from successor does not require predecessor.
108. Historical predecessors available for audit/forensic/recovery.
109. Corrupted prerequisite prevents FULL/VERIFIED/READY.
110. Immutable initial logical baseline mutation detected.
111. Historical corruption preserved; forward recovery without fabricated history.
112. RECONCILE BEFORE RE-EXECUTION for uncertain side effects.

## K. Project-first and Professional boundaries

113. PROJECT+BOUND material result updates Project/Tracker first when required.
114. Project fresh readback precedes CWS Project Continuity Integrity and CWS continuity write.
115. Project commit+CWS failure preserves Project validity; recovery verifies current Project/right-source state and persists only the missing CWS consequence.
116. Rollover alone does not alter Project identity/baseline/gate/progress.
117. CWS checkpoint never creates Project approval/gate.
118. One integrated resume uses one shared package.
119. All and only materially applicable Professional Skills reconstruct own state.
120. CWS never proxies Professional Review/QA/approval.
121. Handler IDs only reflect actual participation; NAMED != PARTICIPATED.

## L. Workbook/schema and legacy compatibility

122. Current template has exactly 11 required tabs.
123. `99 - Schema` states structural Schema 3.1 and separates it from dynamically resolved governing service authority; Service Version metadata is non-authoritative.
124. `99 - Schema` includes help/status/rollover contracts.
125. `99 - Schema` includes Manifest/Generation/Epoch/fencing/row-cap/recovery semantics.
126. Checkpoint vocabulary includes STORAGE_ROLLOVER.
127. Existing coherent schema 1.1/1.2/2.0 remains readable.
128. Historical CWS-SNP IDs remain valid.
129. Existing workbook file ID preserved as G001 on adoption.
130. Safe legacy G001 may remain ACTIVE only after capacity+Schema 3.1-capable writer/fencing verification.
131. Over-cap/exhausted G001 can establish G002 from latest valid state without history rewrite/invalid closure writes.
132. Active legacy cutover prevents stale pre-Schema-3.0 writer bypass.

## M. Managed-Skill lifecycle and security

133. Candidate source distinguished from current active source/runtime.
134. Package PASS not treated as install/runtime/reconciliation/acceptance PASS.
135. Source-package recursive identity exact before PRE-INSTALL PASS.
136. Package contains one entrypoint and complete required resources.
137. YAML frontmatter contains only valid `name` and `description`.
138. No credentials/secrets in source/package.
139. Known-good prior accepted release/package rollback evidence remains durable until the replacement runtime is accepted.
140. Runtime acceptance requires fresh mounted resource resolution after install.
141. Actual installed runtime behavior tested for help/status/target/row-cap/rollover/recovery/legacy boundaries proportional to materiality.
142. Source/package/runtime reconciliation PASS before stability acceptance.
143. CWS Service Integrity POST/FINAL PASS before accepted runtime/stability state.
144. Registry/current profile not pre-promoted before actual acceptance.

## N. Prior accepted capability no-regression baseline

145. All still-valid prior accepted command behavior is retained unless explicitly strengthened by the current service contract.
146. Optional-ref grammar for status/update/handover/stop retained.
147. `status full` reserved token retained.
148. Help minimum payload retained and expanded for rollover.
149. Integrated resume/no-proxy behavior retained.
150. Full-status data minimization retained.
151. Project-first synchronization retained.
152. Persistence classification retained.
153. Immediate-predecessor PREPARE/COMMIT and forward recovery retained.
154. No historical deployment narrative becomes normative runtime behavior.

## O. Minimum Schema 3.0 storage scenario pack

155. Used row 994 + complete transaction/closure plan that would exceed 1000 => rollover before transaction.
156. G001->G002 keeps same Session ID and global sequences; G001 SEALED; G002 sole ACTIVE.
157. G002 opening full boundary reconstructs without G001.
158. Interrupted successor preparation recovers same successor/correlation.
159. Stale writer to G001 rejected after Epoch cutover.
160. Multiple active => fail closed.
161. Zero active + recognized in-progress rollover => deterministic recovery.
162. Legacy session already >1000 establishes G002 without rewriting/forcing predecessor rows.
163. Abrupt-loss resume with prior chats unavailable reconstructs same logical Session from ACTIVE generation.
164. `/cws remove` archives complete STOPPED Session Folder.
165. Project/domain truth remains pointer-first and not copied wholesale.

## P. Project Continuity Integrity, abrupt-loss and version-separation pack

166. Valid current Project-controlled continuity with sufficient right-source evidence passes bounded Project Continuity Integrity and may enter affected semantic PREPARE.
167. Missing materially required Project evidence blocks affected semantic PREPARE; no assumption fills the gap.
168. Stale or superseded Project evidence blocks affected semantic PREPARE until current truth is resolved.
169. Conflicting Project controls fail closed for the affected continuity action; CWS does not select the substantive winner.
170. A Project Tracker pointer does not substitute for owning Professional/domain actual-state evidence when the latter is materially required.
171. Unsupported or inferred Professional truth cannot be promoted into CWS continuity evidence.
172. Project Domain QA PASS and CWS Project Continuity Integrity PASS remain distinct and neither proxies the other.
173. Project Continuity Integrity with no reconstructive continuity consequence is `NO_WRITE`.
174. A material integrity blocker may persist one bounded CWS-owned issue/event when needed for reconstruction, without duplicating Professional reasoning.
175. `PROJECT AHEAD OF CWS` preserves valid Project truth, verifies current Project/right-source state, and persists only the missing CWS continuity consequence.
176. A newer CWS storage/service Event is not interpreted as newer Project progress.
177. Professional Handler identity alone is not evidence that Professional Review/QA occurred.
178. PROJECT+BOUND resume may be CWS-service reconstructed but must not be marked integrated-work READY until materially required current Project continuity passes bounded integrity verification.
179. Durable stale prior `ACTIVE+ATTACHED` after abrupt conversation loss enters recovery rather than requiring fabricated historical DETACH.
180. Stale `ACTIVE+ATTACHED` with no genuine current same-Session concurrency may forward-recover to a new Conversation Ref while preserving historical attachment evidence.
181. Genuine or unresolved concurrent same-Session attachment/binding conflict during abrupt-loss recovery fails closed.
182. Abrupt-loss recovery never rewrites historical conversation/attachment state solely to make the current state look orderly.
183. Structural Schema Version 3.1 remains distinct from release/package identity and governing authority; prior coherent Schema 3.0 remains backward compatible.
184. Governing `LUN-CWS-001` authority is dynamically resolved and never selected by fixed Service Version metadata.
185. Release/package identity, Schema Version, Manifest Version, vendor/platform versions, and historical evidence versions remain separate version classes.

## Project CWS Session Registry acceptance scenarios

- PROJECT+BOUND first use resolves exactly one canonical Registry container; NON_PROJECT does not require it.
- A Registry Session row is not fabricated before valid INITIAL committed Session identity exists.
- Successful INITIAL CWS start followed by failed Registry registration preserves valid CWS truth and returns REGISTRATION_REQUIRED/RECONCILIATION_REQUIRED for integrated Project-bound continuation.
- Exactly one Registry row exists per Project ID + CWS Session ID; duplicate competing rows fail closed.
- Project-controlled synchronization is Project first -> CWS second -> Registry third.
- CWS-only lifecycle/storage change updates Registry after CWS readback without manufacturing Project progress.
- Registry stale/unavailable/conflicting state never overrides owning Project/CWS/Professional sources.
- Registry cannot select a CWS target, create Project Gate/approval truth, mutate CWS, proxy Professional QA, or choose conflict winner.
- Registry failure after valid Project/CWS commit does not roll either source back.
- STOP projects STOPPED/DETACHED without implying remove. REMOVE retains historical Registry identity and projects ARCHIVED without physical-delete/disposal inference.
- Existing PROJECT+BOUND sessions and Project-specific Registries migrate/reconcile in place without Session ID, Event, Checkpoint, Snapshot, Manifest, Project Tracker or historical identity loss.



## Q. General Continuity Schema 3.1 acceptance pack

186. GEN-01 Director Requirement Persistence: valid material Director requirement with future continuity effect persists even when introduced in ordinary conversation.
187. GEN-02 Director Prohibition Persistence: valid material prohibition changing permitted continuation persists as effective control boundary.
188. GEN-03 Preservation Boundary: valid material preservation boundary survives resume/rollover and prevents unauthorized loss/rewrite.
189. GEN-04 Tone Is Not Trigger: capitalization, harshness, emphasis, or repetition alone creates no persistence.
190. GEN-05 General Conversation Material Delta: non-Professional conversational form does not suppress persistence when valid authority + material future continuity effect exists.
191. GEN-06 Superseded Instruction: superseded/invalidated/resolved instruction lineage is preserved and stale instruction is not treated effective.
192. GEN-07 Independent Assurance Participant: bounded Independent Assurance continuity routes without converting Auditor into Professional Skill.
193. GEN-08 No Auditor Proxy: CWS never performs/fabricates Independent Auditor assurance, findings, evidence register, working paper, or report.
194. GEN-09 Non-Professional-Only Resume: integrated continuation reconstructs materially non-Professional participant-only state without fabricated Professional participation.
195. GEN-10 Missing Required Accountable Function: unavailable/unresolved materially required accountable function prevents false Integrated Work Continuation READY.
196. GEN-11 Mixed Participant Resume: Director/authorized user, Professional, Project, Operational Service, Independent Assurance and other accountable participants remain correctly typed and independently attributable.
197. GEN-12 Professional Attribution Regression: exact Professional Handler semantics and NO-PROXY controls remain intact.
198. GEN-13 Project Regression: Project-first synchronization, Project Continuity Integrity and Project CWS Registry controls remain intact.
199. GEN-14 Legacy Schema Compatibility: coherent Schema 3.0 and earlier supported sessions remain readable without historical rewrite; Schema 3.1 is additive.
200. GEN-15 No Duplicate Persistence: one material continuity consequence creates only semantically required projections and never a duplicate substantive source of truth.
201. Event Log retains existing Professional fields in original positions and appends the four generic participant fields after Storage Epoch.
202. Work Tracker retains Professional participant fields and appends the four generic responsibility/next-participant fields.
203. Checkpoints retain Professional Participant Summary and append Continuity Participant Summary + Material Instruction / Constraint Ref.
204. State Snapshots add semantic categories without requiring new physical columns.
205. Material instruction record is not treated as proof of execution or implemented state.
206. Generic participant fields do not satisfy required Professional attribution when Participant Type includes PROFESSIONAL_DOMAIN.
207. Missing materially required non-Professional participant/function is not proxied by CWS or a Professional Skill.
208. Independent Assurance pointers remain bounded to IAS-authorized continuity and do not duplicate substantive assurance records.
209. Schema 3.1 source/package/template alignment is required before runtime acceptance; candidate/package PASS does not imply installed runtime support.
210. All prior still-valid cases 1-185 and Project CWS Session Registry acceptance scenarios remain required unless explicitly superseded by stronger Schema 3.1 wording above.


## R. Governance / reconstruction / New Chat acceptance pack

211. Valid still-current destination Master Context binding is reused without unnecessary full rediscovery.
212. Missing/invalidated/materially changed destination Master Context binding requires rebind before dependent material continuation.
213. Material pre-existing work is reconciled before START when required; START does not discard current instruction/decision/open-work truth.
214. NON_PROJECT continuation never invents Project identity or Project-controlled state.
215. PROJECT+BOUND continuation resolves current Project-owned reconstruction before Integrated Work Continuation can become READY.
216. Current downstream authority resolution is all-and-only materially applicable; stale or unrelated authority is not loaded as governing truth.
217. Stale CWS continuity cannot override current Master/Project/domain/runtime authority.
218. CWS Service Resume PASS remains distinct from Integrated Work Continuation READY.
219. Missing required participant/accountable function yields DEPENDENT / NOT READY without proxy.
220. Missing required Professional participation yields DEPENDENT / NOT READY without CWS/Host Professional synthesis.
221. Exact material instruction meaning and attribution survive UPDATE/HANDOVER/RESUME without invented rationale.
222. Executor/action authorization remains external to CWS and is not inferred from continuity or capability.
223. Revalidation is bounded to NEW/CHANGED/INVALIDATED/STALE/UNCERTAIN/CONFLICTING materially dependent scope.
224. Supported Schema 3.1 and backward-compatible prior sessions remain readable after strengthened behavior.
225. Recoverable incomplete continuity boundary is forward-reconciled without historical rewrite.
226. False `FULL` and false `READY` are prevented when required evidence/dependency remains unresolved.
227. Required external input may remain unresolved while only dependent outputs/actions are held.
228. A materially complex boundary reconstructs for a fresh authorized operator/AI without unstored transcript, hidden memory, guessed authority/rationale/evidence/authorization/dependency/next action, or material rediscovery.
229. Deliberately under-detailed material record is rejected even when structurally valid.
230. Compact material record is accepted only when controlled-assumption reconstruction (LUN-AI-001 §3.1) remains complete.
231. Historical concise record remains historical; required current sufficiency is repaired forward.
232. Detailed record preserves current instruction/decision, known-good work, open work, blocker, evidence, attribution, lifecycle, authorization, preservation/no-loss and Exact Next Safe / Authorized Action where material.
233. Planned New Chat HANDOVER reconstructs one integrated continuation package from the durable HANDOVER boundary and exact Session ID without prior-chat transcript or hidden memory.
234. Abrupt-loss New Chat RESUME reconstructs from latest valid full snapshot plus later valid committed operations without planned HANDOVER.
235. New Chat does not inherit transient attachment or Current Operational Target implicitly.
236. Destination New Chat identity is established only from a valid continuation package carrying exact Session ID or explicit valid session reference; no recency/latest guessing from any file store or connector.
237. New Chat reconstruction preserves current instructions, decisions, known-good work, open work, blockers, evidence pointers, participant/accountable-function state, Professional attribution, authorization boundary and Exact Next Safe / Authorized Action.
238. Materially applicable Professional Skills independently reconstruct their own Professional state; CWS does not proxy Professional reconstruction/Review/QA/judgment.
239. CWS Service Resume PASS with unresolved required Professional/participant/authority/evidence/Project dependency reports Integrated Work Continuation DEPENDENT / NOT READY.
240. New Chat continuation does not materially depend on unstored transcript, hidden state, assumed memory, implicit target guessing from any file store or connector, or unnecessary broad rediscovery.
241. Every material New Chat path applies `IMPORTANT + ESSENTIAL + SUSTAINABILITY -> EFFECTIVE -> EFFICIENT` before READY.
242. Every material CWS continuity decision exposes attributable IMPORTANT basis/result/disposition and preservation consequence.
243. Every material CWS continuity decision exposes attributable ESSENTIAL basis/result/disposition and mandatory-control consequence.
244. Every material CWS continuity decision exposes attributable SUSTAINABILITY basis/result/disposition and durability/recovery consequence.
245. Every material CWS continuity decision exposes attributable EFFECTIVE basis/result/disposition and objective/acceptance consequence.
246. Every material CWS continuity decision exposes attributable EFFICIENT basis/result/disposition only after the first four remain satisfied.
247. EFFICIENT reduction is rejected when it removes detail/control required by IMPORTANT, ESSENTIAL, SUSTAINABILITY or EFFECTIVE.
248. Legitimate NO_WRITE produces no durable CWS event solely to evidence five-principle application; owning output/evidence remains sufficient.
249. BOUNDED_DELTA_EVENT and CHECKPOINT_REQUIRED records include or deterministically point to required five-principle evidence.
250. Candidate/source/package/install/runtime/ACTIVE/reconciliation/acceptance states remain distinct; source PRE cannot satisfy package/install/runtime acceptance.
