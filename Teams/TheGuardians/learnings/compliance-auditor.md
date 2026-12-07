# Compliance Auditor — Learnings

<!-- Updated after each Guardian run. Record which controls this project consistently fails, which frameworks are actually in scope, gaps found on prior runs. -->

## Run: 2026-12-07 — Initial Audit

### Frameworks in Scope
Config specifies OWASP-ASVS L2 and SOC2-Type2. User request also added GDPR and ISO 27001.

### Controls This Codebase Consistently Fails
- **Authentication (all frameworks)** — No auth layer at all. This is the root-cause failure behind CC6.1/CC6.2/CC6.3, OWASP V2/V3/V4, ISO A.9. Resolving this unblocks ~8 other controls.
- **TLS/HTTPS** — Backend is plain HTTP, no termination configured.
- **Required audit events** — All 4 required events (`login_attempt`, `permission_denied`, `state_transition`, `data_export`) are absent or incomplete. The structured logger shape is correct but the event taxonomy is missing.
- **Encryption** — No crypto imports anywhere in Source/. Sensitive fields in config (email, password, token, secret, api_key) do not appear in the current WorkItem data model, but free-text title/description can carry PII from Zendesk intake.

### Controls That Are Non-Issues / Out of Scope for This Domain
- **CC8.1 Change Management** — The work-item `changeHistory` field partially satisfies this at the application level. SDLC change management is a process control outside static analysis scope.
- **Field-level encryption for WorkItem domain fields** — The current data model (title, description, type, status, priority) does not include PII fields by design. The gap is structural (no auth, no user model) rather than a missed encryption implementation.

### Ambiguous Framework Mappings Resolved
- OWASP-ASVS V7 (Error Handling): The `errorHandler.ts` correctly returns a generic `{error: "Internal server error"}` to clients. Logging `err.stack` server-side is acceptable; the gap is the missing audit event taxonomy, not error leakage.
- SOC2 CC7.1 partial pass: Prometheus metrics + structured JSON logging provide monitoring infrastructure. The gap is the missing security event taxonomy (no `event` field, no actor attribution).

### Webhook Findings
- `/api/intake/zendesk` — No HMAC-SHA256 `X-Zendesk-Webhook-Signature` validation. High severity.
- `/api/intake/automated` — No token/IP validation. High severity.

### Pagination Finding
- `GET /api/work-items?limit=N` — No upper bound. Easy fix: clamp to 100.

### Grade
D (10% compliance pass rate, 7 high-severity findings, root cause: no authentication layer).
