# Compliance Auditor — Learnings

<!-- Updated after each Guardian run. Record which controls this codebase consistently fails, which frameworks are actually in scope, gaps found on prior runs. -->

## Run: 2026-11-30

### Application Architecture (Critical Context)
- **No authentication layer exists** — this is an internal workflow-engine tool with no user login, no JWT, no session management, no RBAC. Every API endpoint is fully open.
- **No persistent storage** — data lives in an in-memory Map. "Encryption at rest" is architecturally moot since nothing is written to disk. Reboots wipe all data.
- **No sensitive fields in domain model** — the `sensitive_fields` from security.config.yml (email, password, token, secret, api_key) do not appear in WorkItem schema. This project stores workflow management data, not user PII.
- **No TLS configuration in application code** — a `platform/nginx.conf` exists, audit of TLS termination is at platform layer (out of scope for source-only audit).
- Stack: Express 4.18, prom-client, uuid, pino (unused — custom logger used instead), React 18, Vite.

### Controls That Consistently Fail
- **All authentication controls** (OWASP-ASVS V2, V3; SOC2 CC6.1, CC6.2): No auth system at all.
- **All access-control controls** (OWASP-ASVS V4; SOC2 CC6.3): No RBAC, no middleware guards on routes.
- **Security headers** (OWASP-ASVS V14.4): No `helmet` middleware, no CORS configuration.
- **Rate limiting** (OWASP-ASVS V4.1 / SOC2 CC6.1): No rate-limiting middleware.
- **Required audit events** (SOC2 CC7.1): `login_attempt`, `permission_denied`, `data_export` are never emitted because there is no login, no ACL, and no designated export endpoint.

### Controls That Partially Pass
- **SOC2 CC7.1 System Monitoring**: Structured JSON logging exists; Prometheus metrics exist. The monitoring infrastructure is solid. What's missing is the specific required audit event types.
- **SOC2 CC8.1 Change Management**: `changeHistory` on each WorkItem captures field-level mutations with agent, timestamp, old/new values, and reason. This is a genuine compliance strength.
- **OWASP-ASVS V7 (Logging)**: Custom structured logger writes JSON to stdout (never console.log). errorHandler returns generic messages to clients (stacks not leaked). Log level controllable via LOG_LEVEL env var per CLAUDE.md.

### Controls That Are Architectural Non-Issues
- **Encrypted fields (email, password, token, secret, api_key)**: These field names simply do not exist in the WorkItem data model. If the application evolves to store users/credentials, this control becomes critical.
- **GDPR Right to Erasure (hard delete)**: Soft-delete is implemented. No hard-delete / purge exists. For a workflow tool with no personal data stored, this is low severity but should be noted for future evolution.

### Framework Mapping Notes
- SOC2 CC6.1 = "Logical Access Controls" = effectively requires authentication. Without auth, CC6.1 is a complete fail.
- SOC2 CC7.1 = "System Monitoring" = logging + alerting. Logging infra passes; event completeness fails.
- SOC2 CC8.1 = "Change Management" = `changeHistory` satisfies this for work-item data mutations.
- OWASP-ASVS L2 V14.4 = HTTP security headers (X-Frame-Options, CSP, HSTS, etc.) — none configured via app code.
- `state_transition` audit event: partially satisfied — transitions are logged with `msg: 'Work item manually approved/rejected/dispatched'` but not under a canonical `event_type: state_transition` structured key.
