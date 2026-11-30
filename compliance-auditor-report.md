Dashboard updated. Here is the full compliance audit report:

---

# Compliance Audit Report — dev-crew Source App
**Date:** 2026-11-30 | **Frameworks:** OWASP-ASVS L2 · SOC2-Type2 (CC6.1–6.3, CC7.1, CC8.1)
**Auditor:** compliance_auditor (TheGuardians)

---

## Executive Summary

The application is an internal **workflow-engine** with an Express.js backend and React frontend. It has **no authentication layer, no access control, no security headers, and no rate limiting**. The compliance gaps are systemic and architectural: virtually the entire OWASP-ASVS authentication/access-control focus and three of five SOC2 controls fail completely. The structured logging and change-history infrastructure are genuine strengths, but they cannot compensate for the absence of an identity layer.

**Compliance Pass Rate: 18% (2 of 11 controls pass)**
**Projected Grade: D** (more than 1 critical finding; pass rate 18%, well below any passing threshold)

---

## Findings

### COMP-001: No Authentication on Any API Endpoint
- **Severity:** High
- **Framework/Control:** OWASP-ASVS L2 V2.1, V2.2 · SOC2 CC6.1
- **File/Component:** `Source/Backend/src/app.ts`, all routes under `Source/Backend/src/routes/`
- **Observation:** Every API route — `/api/work-items`, `/api/work-items/:id/route`, `/api/work-items/:id/approve`, `/api/work-items/:id/dispatch`, `/api/intake/zendesk`, `/api/intake/automated`, `/api/dashboard/*`, `/metrics` — is unauthenticated. Any caller can create, approve, reject, or dispatch work items; access the full dashboard; and read raw Prometheus metrics without presenting any credential. No token verification middleware, no JWT validation, no API-key check, no session guard appears anywhere in the codebase. The backend `package.json` contains no authentication library.
- **Remediation:** Add an authentication middleware (e.g., `express-jwt` or `passport`) to all routes. At minimum, issue API keys for the internal intake webhooks (`/api/intake/*`) and require a bearer token or session cookie for all human-facing routes. If this tool is strictly internal and network-isolated, document that explicitly and treat network segmentation as the primary control, then add IP-allowlist middleware as a compensating control.

---

### COMP-002: No Access Control / Role-Based Authorization
- **Severity:** High
- **Framework/Control:** OWASP-ASVS L2 V4.1, V4.2 · SOC2 CC6.3
- **File/Component:** `Source/Backend/src/routes/workflow.ts`, `Source/Backend/src/routes/workItems.ts`
- **Observation:** Approve, reject, dispatch, and dependency-management actions are callable by any party with network access. There is no concept of roles (reviewer, approver, dispatcher, admin), no middleware that restricts access to specific actions by user identity, and no audit trail linking an action to an authenticated actor. For example, `POST /api/work-items/:id/approve` requires only a JSON body with an optional `reason` field — no identity required.
- **Remediation:** Define a role model (e.g., `reviewer`, `approver`, `dispatcher`). Gate destructive/privileged actions (approve, reject, dispatch, delete) behind role-checks in route middleware. Log the authenticated actor's identity on every state-changing operation.

---

### COMP-003: No Session Management (Session Timeout, Logout)
- **Severity:** High
- **Framework/Control:** OWASP-ASVS L2 V3.2, V3.3, V3.4 · SOC2 CC6.1
- **File/Component:** `Source/Backend/src/app.ts`
- **Observation:** No session middleware exists. There are no session tokens, no idle timeout, no absolute session expiry, and no logout endpoint. This is a direct consequence of COMP-001 (no auth), but it is a separately enumerated ASVS requirement and must be tracked as its own control gap.
- **Remediation:** When authentication is added (see COMP-001), integrate session management with both idle-timeout (e.g., 15 minutes) and absolute-expiry (e.g., 8 hours). Implement `POST /auth/logout` that invalidates the session server-side.

---

### COMP-004: Missing Security Headers (No Helmet / CSP / HSTS)
- **Severity:** High
- **Framework/Control:** OWASP-ASVS L2 V14.4 · SOC2 CC6.1
- **File/Component:** `Source/Backend/src/app.ts`, `Source/Backend/package.json`
- **Observation:** No `helmet` (or equivalent) middleware is installed or configured. The application returns no `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`, or `Referrer-Policy` headers. The `/metrics` endpoint also lacks any protection. OWASP-ASVS L2 V14.4 requires all HTTP responses include hardened security headers.
- **Remediation:** `npm install helmet` and add `app.use(helmet())` as the first middleware in `app.ts`. Configure CSP to restrict script sources. Add `HSTS` once HTTPS is confirmed at the transport layer. Restrict the `/metrics` endpoint to internal/localhost access only.

---

### COMP-005: No Rate Limiting on Any Endpoint
- **Severity:** Medium
- **Framework/Control:** OWASP-ASVS L2 V4.1 · SOC2 CC6.1
- **File/Component:** `Source/Backend/src/app.ts`
- **Observation:** No rate-limiting middleware is present. All endpoints, including intake webhooks (`/api/intake/zendesk`, `/api/intake/automated`) and the state-machine transition endpoints, accept unlimited requests. This allows denial-of-service via memory exhaustion (the in-memory store grows unboundedly) and brute-force state manipulation.
- **Remediation:** Add `express-rate-limit` with appropriate limits (e.g., 100 req/15 min per IP for general API, 20 req/min for intake). Apply stricter limits to state-transition endpoints.

---

### COMP-006: No CORS Policy Configured
- **Severity:** Medium
- **Framework/Control:** OWASP-ASVS L2 V14.5 · SOC2 CC6.1
- **File/Component:** `Source/Backend/src/app.ts`
- **Observation:** No `cors` middleware is installed or configured. The backend accepts cross-origin requests from any origin. For an internal tool, this opens the backend to CSRF-style attacks where a malicious site could call workflow state-change endpoints in a victim's browser session (once auth is added, this becomes exploitable).
- **Remediation:** `npm install cors` and configure an explicit allowlist: `app.use(cors({ origin: ['http://localhost:5173', 'https://your-prod-domain'] }))`.

---

### COMP-007: Required Audit Events Not Emitted
- **Severity:** High
- **Framework/Control:** SOC2 CC7.1 · OWASP-ASVS L2 V7.1
- **File/Component:** `Source/Backend/src/routes/workflow.ts`, `Source/Backend/src/routes/intake.ts`, entire auth layer
- **Observation:** The `security.config.yml` mandates four audit events. Status of each:

  | Required Event | Status | Evidence |
  |---|---|---|
  | `login_attempt` | ❌ **Never emitted** | No authentication layer exists |
  | `permission_denied` | ❌ **Never emitted** | No access control layer exists |
  | `state_transition` | ⚠️ **Partial** | Transitions are logged (e.g., `'Work item manually approved'`) but not under a canonical structured `event_type` key; not queryable as a discrete audit event class |
  | `data_export` | ❌ **Never emitted** | Dashboard endpoints return all data without any export-specific log event |

- **Remediation:** Introduce a dedicated `audit.log` function that writes structured log entries with an `event_type` field. Emit `state_transition` events on every status change with `{event_type: "state_transition", workItemId, fromStatus, toStatus, actor}`. Once auth exists, emit `login_attempt` and `permission_denied`. Add a designated export endpoint or log the dashboard read with `event_type: "data_export"`.

---

### COMP-008: No Data Deletion / Right-to-Erasure Mechanism (GDPR Art. 17)
- **Severity:** Low
- **Framework/Control:** GDPR Art. 17 · SOC2 CC6.2
- **File/Component:** `Source/Backend/src/store/workItemStore.ts`
- **Observation:** A `softDelete` function exists but no hard-delete or purge mechanism is present. The in-memory store has no retention policy or scheduled purge. While the current data model contains no personal data (no user emails, names, or PII), if the application evolves to store user identity (required by COMP-001 remediation), a right-to-erasure mechanism will be legally required.
- **Remediation:** Add a `hardDelete(id: string)` function to `workItemStore.ts`. Implement a data-retention policy (e.g., auto-purge completed/rejected items after 90 days). Document data classification — if users are added, establish a process for responding to erasure requests within 30 days.

---

### COMP-009: Prometheus /metrics Endpoint Publicly Exposed
- **Severity:** Medium
- **Framework/Control:** SOC2 CC6.1 · OWASP-ASVS L2 V4.1
- **File/Component:** `Source/Backend/src/app.ts` (line 34)
- **Observation:** `GET /metrics` exposes full Prometheus metrics — including internal counters, Node.js heap/GC stats, and event loop lag — without any authentication. This leaks operational intelligence about the system (throughput, error rates, work-item volume by team). SOC2 CC6.1 requires restriction of information access to authorized users.
- **Remediation:** Move the metrics endpoint behind authentication middleware or restrict it to localhost/internal network only (e.g., via a separate port or nginx access control). Until auth exists, add an IP-allowlist middleware: allow only `127.0.0.1` and the Prometheus scraper's IP.

---

### COMP-010: MFA Not Supported
- **Severity:** Medium
- **Framework/Control:** OWASP-ASVS L2 V2.8 · SOC2 CC6.1
- **File/Component:** Entire authentication layer (absent)
- **Observation:** OWASP-ASVS Level 2 requires that authentication support multi-factor mechanisms for privileged operations. No authentication exists (see COMP-001), so MFA is entirely absent. When auth is built, MFA must be part of the design for approver and dispatcher roles.
- **Remediation:** When implementing COMP-001 remediation, include TOTP/FIDO2 MFA support for privileged roles. Consider using an identity provider (Auth0, Keycloak, Cognito) that provides MFA out-of-the-box.

---

### COMP-011: `state_transition` Logs Lack Canonical Actor Field
- **Severity:** Low
- **Framework/Control:** SOC2 CC7.1 · OWASP-ASVS L2 V7.1
- **File/Component:** `Source/Backend/src/routes/workflow.ts` (approve/reject/dispatch handlers)
- **Observation:** State transitions are logged with structured messages (e.g., `msg: 'Work item manually approved', workItemId, reason`) but without an authenticated `actor` identity field. The `changeHistory` entries hard-code `'manual-override'` and `'dispatcher'` as the agent string rather than capturing the actual authenticated identity. Without a real identity, these logs cannot satisfy the "who did what" requirement of a compliance audit trail.
- **Remediation:** Once authentication is in place, inject `req.user.id` (or equivalent) into all state-changing log entries and `changeHistory` entries. Add an `actor` field to the structured log object alongside `workItemId`.

---

## Compliance Matrix

| Framework | Control | Description | Status | Severity |
|-----------|---------|-------------|--------|----------|
| OWASP-ASVS L2 | V2.1 / V2.2 | Authentication – password security & authenticator requirements | ❌ FAIL | High |
| OWASP-ASVS L2 | V3.2 / V3.3 | Session management – binding & timeout/logout | ❌ FAIL | High |
| OWASP-ASVS L2 | V4.1 / V4.2 | Access control – general design & operation-level | ❌ FAIL | High |
| OWASP-ASVS L2 | V7.1 | Log content – required audit events present | ⚠️ PARTIAL | High |
| OWASP-ASVS L2 | V7.2 | Log processing – structured, machine-parseable | ✅ PASS | — |
| OWASP-ASVS L2 | V9.1 | Communications security – TLS enforced | ⚠️ N/A (nginx layer) | — |
| OWASP-ASVS L2 | V14.4 | HTTP security headers (CSP, HSTS, X-Frame) | ❌ FAIL | High |
| OWASP-ASVS L2 | V14.5 | CORS policy configured | ❌ FAIL | Medium |
| SOC2-Type2 | CC6.1 | Logical access controls (auth + rate-limit + headers) | ❌ FAIL | High |
| SOC2-Type2 | CC6.2 | User access registration / removal / erasure | ❌ FAIL | Medium |
| SOC2-Type2 | CC6.3 | Access restriction by role | ❌ FAIL | High |
| SOC2-Type2 | CC7.1 | System monitoring (logging + alerting) | ⚠️ PARTIAL | Medium |
| SOC2-Type2 | CC8.1 | Change management (audit trail on data) | ✅ PASS | — |

**Controls Passed: 2 / 11 (18%)**
**Controls Failed: 9 / 11**
**Projected Compliance Grade: D**

---

## Prioritised Remediation Roadmap

| Priority | Finding | Effort | Impact |
|----------|---------|--------|--------|
| P1 | COMP-001: Add authentication middleware | Medium | Unblocks CC6.1, V2.x, V3.x |
| P1 | COMP-002: Add role-based access control | Medium | Closes CC6.3, V4.x |
| P2 | COMP-004: Add Helmet security headers | Low (1 line) | Closes V14.4 |
| P2 | COMP-006: Configure CORS allowlist | Low (1 line) | Closes V14.5 |
| P2 | COMP-007: Emit required audit events | Medium | Closes CC7.1, V7.1 |
| P2 | COMP-009: Restrict /metrics endpoint | Low | Partial CC6.1 |
| P3 | COMP-005: Add rate limiting | Low | Strengthens CC6.1 |
| P3 | COMP-003: Implement session timeout | Low (after COMP-001) | Closes V3.3 |
| P3 | COMP-010: Plan MFA support | Medium (design) | Closes V2.8 |
| P4 | COMP-008: Add hard-delete / retention | Medium | GDPR Art. 17 |
| P4 | COMP-011: Add actor field to logs | Low (after COMP-001) | Strengthens CC7.1 |

---

## Positive Observations

- **Custom structured JSON logger** (`Source/Backend/src/utils/logger.ts`) correctly uses `process.stdout.write` with ISO timestamps and log-level fields. `console.log` is never used in production code. ✅
- **Error handler** returns generic `"Internal server error"` to clients — stack traces are logged server-side only, not leaked to callers. ✅
- **WorkItem `changeHistory`** captures field-level mutations with old/new values, timestamps, agent, and reason strings — a solid foundation for SOC2 CC8.1 audit trail. ✅
- **Prometheus metrics** expose domain-significant counters (items created/routed/assessed/dispatched) — good operational observability baseline. ✅
- **No hardcoded credentials** found anywhere in the codebase. Only `process.env.PORT` is consumed at runtime. ✅
- **Soft-delete** prevents accidental data loss and preserves audit history. ✅
