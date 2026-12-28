---

## Compliance Audit — Results

**Scope:** `Source/Backend/`, `Source/Frontend/`, `Source/Shared/`  
**Frameworks:** OWASP-ASVS L2 · SOC2-Type2 (CC6.1–CC6.3, CC7.1, CC8.1) · GDPR · ISO27001  
**Overall Grade: D** | **Pass rate: 20% (1 hard pass, 3 partial / 19 applicable controls)**

---

### Summary of Findings (10 total)

| ID | Severity | Title | Frameworks |
|----|----------|-------|------------|
| COMP-001 | **High** | Complete absence of authentication | OWASP V2.1.1, SOC2 CC6.1/CC6.3, ISO A.9.4.2 |
| COMP-002 | **High** | No authorisation / RBAC layer | OWASP V4.1.1, SOC2 CC6.1/CC6.2/CC6.3 |
| COMP-003 | **High** | Required audit events absent (login_attempt, permission_denied, data_export) | SOC2 CC7.1, OWASP V7.1.1 |
| COMP-006 | **High** | Intake webhooks accept unauthenticated POSTs | OWASP V2.1.1/V4.1.1, SOC2 CC6.3 |
| COMP-004 | Medium | No HTTP security headers or CORS policy | OWASP V14.4.1–V14.4.6, SOC2 CC6.1 |
| COMP-005 | Medium | No rate limiting; pagination `limit` uncapped | OWASP V13.1.5 |
| COMP-007 | Medium | No TLS/HTTPS enforcement at app layer | OWASP V9.1.1, ISO A.10.1.1 |
| COMP-008 | Medium | No hard delete / Right to Erasure mechanism | GDPR Art. 17, ISO A.18.1.3 |
| COMP-009 | Low | Stack traces written to logs (no classification) | OWASP V7.4.1 |
| COMP-010 | Low | `/metrics` endpoint publicly accessible | SOC2 CC6.3, OWASP V4.1.1 |

---

### Key Findings Detail

**COMP-001 — No Authentication (High)**  
Every API endpoint (`/api/work-items`, `/api/dashboard`, `/api/intake`, `/metrics`) is publicly accessible. No middleware performs any identity check. This is not a misconfiguration — authentication was never implemented.  
*Fix:* Add JWT Bearer middleware globally before all `/api/*` routes; create `POST /api/auth/login`; return `401` for unauthenticated requests.

**COMP-002 — No Authorisation (High)**  
State-transition endpoints `/approve`, `/reject`, `/dispatch`, `/route` have no role guard. Any caller (once auth exists) can perform admin-level actions.  
*Fix:* Add `authorise(role)` middleware; define `viewer / contributor / approver / dispatcher` roles in JWT claims; return `403` on violation.

**COMP-003 — Audit Events Missing (High)**  
Four required events per `security.config.yml`:
- `login_attempt` → ❌ No auth system exists
- `permission_denied` → ❌ No auth system exists  
- `state_transition` → ⚠️ Partially logged (`changeHistory`), but no actor identity
- `data_export` → ❌ Bulk-read endpoints produce no audit record

**COMP-004 — No Security Headers (Medium)**  
`helmet` and `cors` packages are not installed. HSTS, CSP, `X-Frame-Options`, `X-Content-Type-Options`, Referrer-Policy all absent.  
*Fix:* `npm install helmet cors` + `app.use(helmet())` + CORS origin allowlist — 2 lines of code.

**COMP-005 — No Rate Limiting (Medium)**  
No throttle on any endpoint. The `limit` query param has no server-side cap (a caller can send `?limit=999999`).  
*Fix:* `npm install express-rate-limit` + `MAX_PAGE_SIZE = 100` enforced in `workItemStore.findAll()`.

**COMP-008 — No GDPR Hard Delete (Medium)**  
Only soft-delete (`deleted: true`) is implemented. `changeHistory` with all past field values is retained indefinitely on deleted records. No `purgeWorkItem()` function exists.  
*Fix:* Add `purgeWorkItem(id)` store function + `DELETE /api/work-items/:id/purge` endpoint (admin-only).

---

### Compliance Matrix Summary

| Framework | Total Controls | ✅ Pass | ⚠️ Partial | ❌ Fail | ⬜ N/A |
|-----------|---------------|---------|------------|--------|--------|
| OWASP-ASVS L2 | 8 | 1 (V7.4.1) | 0 | 7 | 1 (V6.1.1) |
| SOC2-Type2 | 5 | 0 | 2 (CC7.1, CC8.1) | 3 | 0 |
| GDPR | 3 | 0 | 0 | 3 | 0 |
| ISO27001 | 5 | 0 | 1 (A.12.4.1) | 4 | 0 |
| **Total** | **21** | **1** | **3** | **17** | **1** |

> **One true pass:** COMP-009 is Low — error responses to clients are correctly generic (`"Internal server error"` only). Stack traces stay server-side.  
> **N/A note:** OWASP V6.1.1 (sensitive field encryption at rest) is not applicable — the `WorkItem` data model contains no PII fields (title/description/type/priority/source). The sensitive fields in `security.config.yml` (email, password, token, etc.) do not appear in this application's schema.

---

### Recommended Remediation Order

| Priority | Finding | Effort | Blocks |
|----------|---------|--------|--------|
| P1 | COMP-001 (Auth) | 1–2 days | Everything else |
| P1 | COMP-006 (Webhook HMAC) | 2 hrs | Independent |
| P2 | COMP-002 (RBAC) | 1 day | Depends on COMP-001 |
| P2 | COMP-004 (Headers) | 30 min | — |
| P2 | COMP-005 (Rate limit) | 1 hr | — |
| P2 | COMP-003 (Audit events) | 1 day | Needs actor identity from COMP-001 |
| P3 | COMP-007 (TLS) | Infra task | — |
| P3 | COMP-008 (Hard delete) | 2 hrs | — |
| P4 | COMP-009 (Log classification) | 30 min | — |
| P4 | COMP-010 (Metrics auth) | 1 hr | — |

Full findings written to: `Teams/TheGuardians/findings/compliance-audit-2026-12-28.md`  
Learnings updated at: `Teams/TheGuardians/learnings/compliance-auditor.md`
