# Compliance Auditor — Learnings

<!-- Updated after each Guardian run. Record which controls this project consistently fails, which frameworks are actually in scope, gaps found on prior runs. -->

## Run: 2026-12-14 — Initial Audit (OWASP-ASVS L2, SOC2-Type2 CC6.x/CC7.1/CC8.1)

### Consistent Failures (architecture-level gaps)

1. **Authentication is entirely absent** — No middleware, no JWT, no session handling. All 10+ API endpoints are fully open. This is the single most significant compliance gap. Affects: OWASP-ASVS V2/V3/V4, SOC2 CC6.1/CC6.2/CC6.3.

2. **Required audit events never fire** — `login_attempt`, `permission_denied`, and `data_export` have no code path that emits them anywhere in the codebase. `state_transition` exists indirectly via change history but is not structured as an audit event. Affects: SOC2 CC7.1, OWASP-ASVS V7.

3. **No security HTTP headers** — `helmet` is not in `package.json`; no CORS configuration, no HSTS, no CSP, no X-Frame-Options. Affects: OWASP-ASVS V14.

4. **No rate limiting** — `express-rate-limit` absent. Brute-force and enumeration attacks are unmitigated. Affects: OWASP-ASVS V4.3.

5. **Soft-delete only, no hard delete** — GDPR Art. 17 (Right to Erasure) requires physical removal. Affects: OWASP-ASVS V8.3.

6. **In-memory store with no encryption at rest** — Data vanishes on restart; no DB, no encryption mechanism. Affects: OWASP-ASVS V8.1, SOC2 CC6.1.

7. **Pagination `limit` accepts unbounded values** — Caller can pass `limit=999999` to dump all records. Affects: SOC2 CC6.3 (least privilege on data access).

### Controls That Are Architectural Non-Issues for This Domain

- **Sensitive fields (email, password, token, secret, api_key)** — None of these appear in the current WorkItem domain model. The sensitive_fields list in security.config.yml is a forward-looking concern; at present there is nothing to encrypt/mask in the data layer.
- **Password hashing** — No user accounts in this service; not applicable yet.
- **MFA** — No user authentication layer at all; MFA is a future concern once auth is introduced.

### Framework Mapping Notes

- SOC2 CC8.1 (Change Management) is partially satisfied by the `changeHistory` service which records field-level diffs on every update — this is a genuine control credit.
- OWASP-ASVS V7.1 (Audit Log) is partially satisfied by structured JSON logging via `utils/logger.ts`, but the specific required audit event types are missing.
- The `/metrics` Prometheus endpoint is unauthenticated — exposure of internal counters to any network client is an information-disclosure risk.
