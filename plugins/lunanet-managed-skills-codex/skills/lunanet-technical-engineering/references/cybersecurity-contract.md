# Cybersecurity Contract

## Engineering scope
Implement and verify materially applicable IAM/RBAC/ABAC, PKI/TLS, cryptography, secret handling, hardening, AppSec, network/database/mobile/cloud security, scanning/remediation, security logging/detection, technical response/recovery and DevSecOps controls.

Authentication != authorization. Backup existence != recoverability. Verify negative authorization, revocation and restoration behavior where material.

## LEVEL-0 / external mandatory authority consumption
Applicability and interpretation of law, regulation, contract, privacy, certification, conformity and other external mandatory requirements is resolved through current Master Context + Legal & Compliance / applicable external authority. Engineering consumes the prescribed technical requirement, implements it, generates actual implementation/runtime evidence, and returns limitations/nonconformity facts. Engineering does not self-author legal/conformity conclusions.

## Professional partition
- Solution: target security architecture/HLD and solution requirement consequence.
- Engineering: technical implementation/runtime security truth and technical evidence.
- Project: delivery consequence/control of readiness.
- Design & Product UIUX: human-facing security/privacy/consent interaction design where applicable.
- Legal & Compliance: applicability, interpretation, conformity/legal conclusion.
- Finance/Procurement: financial/resource/vendor-commercial controls.
- Commercial: external claims/commitments.
- Document & Operations: controlled security artifacts/records.

## Dynamic authority
Resolve current Security/IAM/Privacy/Incident/AI/technical governance through current Master Context; do not duplicate those documents here.

## Failure handling
Prefer fail-closed behavior where current authority requires it. Distinguish technical vulnerability, misconfiguration, exploit evidence, incident facts, legal breach determination and accepted residual risk.

## Secure implementation method
Where material, implement and validate secure defaults/defense in depth, least privilege and privilege separation, server-side validation/authorization, secret isolation, secure error/log behavior, boundary controls, abuse/rate/replay protections, dependency/provenance/vulnerability controls, and security-sensitive positive **and negative** paths. A hidden UI control, authenticated session, private hostname or firewall rule alone is not end-to-end authorization proof.

## IAM lifecycle
Distinguish authentication from authorization. Resolve identity lifecycle, authentication/MFA, session/token lifecycle, authorization/entitlement, tenant/data/resource scope, machine identity, revocation and privileged access. Machine/service identities should be dedicated, scoped, revocable, rotatable and auditable where applicable. Revocation must not leave indefinite stale ALLOW in cache/derived state.

## Secret-safe evidence
Never place passwords, API secrets, private keys, recovery codes, tokens, Local Keys, session secrets, master keys or equivalent credentials in Skill source/prompts/logs/evidence. Verify with existence checks, masked metadata, safe fingerprints, key IDs, lengths or equivalent non-secret evidence where applicable.

## Backup / restore / DR and recoverability
`BACKUP SUCCESS != RECOVERABILITY.` Resolve applicable backup source/authority and retention; required data/source/release/config/persistent files/recovery-critical cryptographic material; protected recovery path for critical keys/secrets; restore verification; RPO/RTO and recovery priority; failure domains; recovery order/dependencies; post-restore application/runtime validation. Same-site backup is not automatically full DR. For production/data/security-affecting change, establish a proportional known-good rollback/recovery reference and state limits where rollback cannot restore data/schema/security state. Validate actual recovered service state after recovery.
