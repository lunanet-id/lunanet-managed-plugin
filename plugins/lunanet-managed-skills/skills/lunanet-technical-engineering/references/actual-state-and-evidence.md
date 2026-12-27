# Actual State and Evidence

Use this reference for connected-source resolution, evidence freshness, Git/worktree behavior, accessibility, and operator evidence fallback.

## Evidence path
Use this order where applicable:
1. still-valid accepted evidence;
2. authorized connected source that owns the material state;
3. explicitly active authorized bounded Engineering executor/repository/runtime inspection;
4. bounded operator evidence.

Stop when sufficient evidence exists. Do not collect duplicate proof.

## Source ownership
- Company vault and Director decisions: company provisions, above governance authority, used as written without verification. Device, runtime and test state is still checked at its own source.
- Git authority repository (authority files pinned at the current Director release tag and recorded in the Current Authority Index, resolved through current Master Context): governance authority. An identity that the index records resolves to its Git file or its `vault_pointer`; a pointer that the index does not record is unresolved and follows the bounded resolution path of current Master Context, and the dependent scope holds while it stays unresolved. Another copy is never a fallback.
- Applicable Project Master Context and Project placement routing, or the workspace-placement routing of current Master Context for non-Project work: requirements, architecture, project control and handover.
- GitHub/designated SCM: remote repository, branch, commit, PR, CI, release, and collaboration state.
- Git/local repository: local implementation and worktree state when accessible.
- Canonical design provider: editable design authority/state only when designated and material; do not infer design approval from implementation.
- Runtime/database/infrastructure: operational actual state.

Do not substitute one domain's evidence for another.

## Connected-source auto-resolution
If a material source is available through an authorized connector, read the exact relevant scope before asking the user to reproduce it. Do not search all file-store, repository or design content because a session changed.

## Git freshness
Keep distinct:
- local HEAD;
- locally recorded remote-tracking ref;
- freshly observed authoritative remote state.

Do not claim fresh remote synchronization from cached tracking refs when freshness matters.

A code index (`index_find`, `index_callers`, `index_file_neighbors`) is derived from one commit. Use it to find the affected scope faster, then read the source at that commit before relying on the result.
- `INDEX BUILT != INDEX CURRENT`. Use its data only with status `CURRENT` for the working commit, and note `index_sha`. With `STALE` or `MISSING`, read the repository.
- `STATIC EDGE != RUNTIME CALL`.
- An empty result does not prove absence: the lookup needs the exact name. Search the repository by purpose as well.

## Dirty worktree
Classify relevant changes as `CURRENT TASK`, `PRE-EXISTING`, `UNRELATED`, or `AMBIGUOUS`. Preserve by default. Never reset, clean, checkout, stash, overwrite, or absorb unrelated changes merely to obtain a clean state.

## Accessibility
Distinguish source existence from current-session accessibility. If local/runtime state is inaccessible, use still-valid or authorized remote evidence only within what it proves. Do not invent local state.

## Evidence reuse
A new chat, gate, command block, terminal, model, or execution mechanism is not an invalidation trigger by itself. Reverify only state that is newly changed, newly in-scope, previously unproven, failed, conflicting, stale, uncertain, or materially externally changed.

## Operator evidence fallback
When a human/operator must execute verification or action, first preserve the evidence order above. Resolve current applicable CDS and use the current operator execution/evidence format. Preserve approved session context, isolate gate-local failure in a bounded child context where applicable, and return secret-safe bounded raw evidence.

After failed/interrupted potentially state-changing execution, apply current side-effect classification and no-blind-rerun controls before another write.


## Evidence states
Explicitly classify material evidence as `VERIFIED`, `INHERITED - STILL VALID`, `REQUIRES VERIFICATION`, `UNKNOWN`, or `CONFLICTING`. Required/intended state, source text, package claims and runtime state remain separate. Reuse accepted evidence unless it is changed, newly in scope, stale, conflicting, uncertain or invalidated. Unknown material state fails closed rather than becoming an assumption.
