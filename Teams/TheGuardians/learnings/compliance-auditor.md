# Compliance Auditor — Learnings

<!-- Updated after each Guardian run. Record which controls this project consistently fails, which frameworks are actually in scope, gaps found on prior runs. -->

## Run: 2026-12-28

### This project's consistent failure patterns
- **Authentication is entirely absent.** There is no auth layer, no JWT, no session. Every OWASP-ASVS V2 and SOC2 CC6.x control fails as a cascade of this single architectural omission.
- **No authorisation middleware.** State-transition endpoints (approve, reject, dispatch) require no role check.
- **Audit logging is operational-only.** `logger.info` is used throughout but no typed security-event audit trail exists. The four required events (`login_attempt`, `permission_denied`, `state_transition`, `data_export`) are all absent or incomplete.
- **No security packages installed.** `helmet`, `cors`, `express-rate-limit` are absent from `package.json`. Adding them is low-effort and high-impact.
- **In-memory store with soft-delete only.** No hard-delete / GDPR Right to Erasure path exists.

### Framework mapping observations
- **OWASP-ASVS V6.1.1 (encryption at rest)** is N/A for this project — the data model (`WorkItem`) contains no PII fields (email, password, token, etc. from sensitive_fields config). This is a workflow-tracking engine, not a user-data store.
- **SOC2 CC8.1 (change management)** is partially met because `changeHistory` on each WorkItem captures field-level changes with timestamps and reasons. However, the actor field is a system role string (`'manual-override'`, `'assessment-pod'`), not a verified user identity, so it cannot be fully credited until authentication is in place.
- **ISO27001 and GDPR** were not in `security.config.yml` but were requested by the user. They are worth including: GDPR Art. 17 and ISO27001 A.18.1.3 highlight the missing hard-delete path.

### Controls that are architectural non-issues for this domain
- V6.1.1 (sensitive field encryption at rest) — no PII in data model.
- Webhook auth (COMP-006) is independently fixable before the full auth layer lands.
