# Compliance Audit Report — dev-crew Source App
**Date:** 2026-12-28  
**Auditor:** compliance_auditor (TheGuardians)  
**Frameworks:** OWASP-ASVS L2 · SOC2-Type2 (CC6.1–CC6.3, CC7.1, CC8.1) · GDPR · ISO27001  
**Scope:** `Source/Backend/`, `Source/Frontend/`, `Source/Shared/`

---

## Executive Summary

The dev-crew Source App is a **workflow-tracking engine** with no authentication, no authorisation, and no audit logging of security events. All 12 evaluated controls either **fail outright** (10) or are only **partially met** (2). The application is not compliant with any of the four requested frameworks in its current state.

**Overall pass rate: 17% (2 partial / 12 controls)**

The most critical finding is that every API endpoint is publicly accessible with no identity verification — any network-reachable client can create, approve, reject, or dispatch work items.

---

## Findings

---

### COMP-001: Complete Absence of Authentication
- **Severity:** High
- **Framework/Control:** OWASP-ASVS V2.1.1 · SOC2 CC6.1 · SOC2 CC6.3 · ISO27001 A.9.4.2
- **File/Component:** `Source/Backend/src/app.ts`, all route handlers
- **Observation:** The Express application mounts no authentication middleware. There is no login endpoint, no JWT/session validation, no API-key check, and no identity propagation. All endpoints under `/api/work-items`, `/api/dashboard`, `/api/intake`, `/api/search`, and `/metrics` are publicly accessible with zero credential requirement. OWASP-ASVS Level 2 requires that all API access be authenticated (V2.1.1). SOC2 CC6.1 requires logical access controls to prevent unauthorised access. This gap is total — it is not a misconfiguration but an architectural omission.
- **Remediation:**
  1. Add an authentication middleware (JWT Bearer or API-key validation) mounted globally before all `/api/*` routes.
  2. Create a `POST /api/auth/login` endpoint that issues short-lived JWT tokens (≤1 hour).
  3. Store token-signing secrets in environment variables (never hardcoded).
  4. Return `401 Unauthorized` for all unauthenticated requests.

---

### COMP-002: No Authorisation / Access Control Layer
- **Severity:** High
- **Framework/Control:** OWASP-ASVS V4.1.1 · SOC2 CC6.1 · SOC2 CC6.2 · SOC2 CC6.3 · ISO27001 A.9.1.2
- **File/Component:** `Source/Backend/src/routes/workflow.ts`, `Source/Backend/src/routes/workItems.ts`
- **Observation:** Beyond authentication being absent (COMP-001), there is also no authorisation layer. State-transition endpoints (`/approve`, `/reject`, `/dispatch`, `/route`) require no role check. Any authenticated (or today, unauthenticated) caller can approve or dispatch any work item. SOC2 CC6.2 requires that access is provisioned based on authorised roles; CC6.3 requires that access is restricted to those roles. The principle of least privilege is not applied.
- **Remediation:**
  1. Define roles: `viewer`, `contributor`, `approver`, `dispatcher`.
  2. Add an `authorise(role)` middleware factory and apply it to sensitive endpoints (e.g., `/approve`, `/reject`, `/dispatch` require `approver`; `/dispatch` requires `dispatcher`).
  3. Encode roles in JWT claims and verify them in the middleware.
  4. Return `403 Forbidden` for callers lacking the required role.

---

### COMP-003: Required Audit Events Absent from Logging
- **Severity:** High
- **Framework/Control:** SOC2 CC7.1 · OWASP-ASVS V7.1.1 · ISO27001 A.12.4.1
- **File/Component:** `Source/Backend/src/utils/logger.ts`, all route handlers
- **Observation:** Four audit events are required by `security.config.yml`:
  - `login_attempt` — **NOT LOGGED**: No authentication system exists; this event cannot be emitted.
  - `permission_denied` — **NOT LOGGED**: No authorisation system exists; `403` responses are never generated.
  - `state_transition` — **PARTIALLY LOGGED**: Status transitions are captured in `changeHistory` and in `logger.info` calls, but are not structured as a typed `state_transition` audit event with actor identity, timestamp, and outcome.
  - `data_export` — **NOT LOGGED**: Dashboard and list endpoints that return bulk data (`GET /api/work-items`, `GET /api/dashboard/activity`) produce no audit record of who requested the export or what was returned.
  
  SOC2 CC7.1 requires that system operations and significant security events are detected and logged. OWASP-ASVS V7.1.1 requires that all authentication events are logged.
- **Remediation:**
  1. Introduce a typed `auditLog(event, actor, context)` function distinct from the operational logger.
  2. Emit `login_attempt` (success/failure) in the auth layer once implemented.
  3. Emit `permission_denied` in the authorisation middleware for every `403`.
  4. Standardise `state_transition` entries to include `actor`, `fromStatus`, `toStatus`, `workItemId`, `reason`, and ISO timestamp.
  5. Emit `data_export` in `GET /api/work-items` and `GET /api/dashboard/activity` with the caller identity and result count.

---

### COMP-004: No HTTP Security Headers or CORS Policy
- **Severity:** Medium
- **Framework/Control:** OWASP-ASVS V14.4.1–V14.4.6 · SOC2 CC6.1
- **File/Component:** `Source/Backend/src/app.ts`, `Source/Backend/package.json`
- **Observation:** The Express application has no `helmet` middleware and no CORS configuration. The following security headers are absent from every response:
  - `Strict-Transport-Security` (HSTS)
  - `Content-Security-Policy`
  - `X-Frame-Options`
  - `X-Content-Type-Options`
  - `Referrer-Policy`
  - `Permissions-Policy`
  
  Additionally, no `cors` package is configured, so Express applies no CORS restrictions — any origin can make cross-site requests. OWASP-ASVS V14.4.1 requires HSTS with ≥1 year max-age; V14.4.6 requires a CSP.
- **Remediation:**
  1. `npm install helmet cors` in `Source/Backend/`.
  2. Add `app.use(helmet())` as the first middleware in `app.ts`.
  3. Add `app.use(cors({ origin: process.env.ALLOWED_ORIGINS?.split(',') ?? [] }))`.
  4. Configure `helmet.hsts({ maxAge: 31536000, includeSubDomains: true })`.

---

### COMP-005: No Rate Limiting on Any Endpoint
- **Severity:** Medium
- **Framework/Control:** OWASP-ASVS V13.1.5 · SOC2 CC6.1
- **File/Component:** `Source/Backend/src/app.ts`, `Source/Backend/src/routes/workItems.ts`
- **Observation:** No rate-limiting middleware is applied. Every endpoint is unthrottled, enabling brute-force attacks, denial of service, and unconstrained enumeration. Additionally, the `limit` query parameter accepted by `GET /api/work-items` and `GET /api/dashboard/activity` has no server-side maximum cap. A caller may set `limit=1000000` to retrieve all records in a single response, bypassing pagination intent and creating a data exposure vector.
- **Remediation:**
  1. `npm install express-rate-limit` in `Source/Backend/`.
  2. Apply a global limiter (`100 req / 15 min / IP`) and a stricter intake limiter (`20 req / min / IP`).
  3. Enforce a server-side `MAX_PAGE_SIZE = 100` in `workItemStore.findAll()` and dashboard routes, capping any supplied `limit` at that value.

---

### COMP-006: Webhook Intake Endpoints Accept Unauthenticated Requests
- **Severity:** High
- **Framework/Control:** OWASP-ASVS V2.1.1 · OWASP-ASVS V4.1.1 · SOC2 CC6.3
- **File/Component:** `Source/Backend/src/routes/intake.ts`
- **Observation:** `POST /api/intake/zendesk` and `POST /api/intake/automated` accept arbitrary work-item creation from any caller without verification. While these are intake webhooks intended for external services (Zendesk, automated systems), no webhook-signature validation (e.g., HMAC-SHA256 `X-Hub-Signature` check) or API-key authentication is performed. An attacker can flood the system with fabricated work items or inject malicious content into the workflow pipeline.
- **Remediation:**
  1. For Zendesk: validate the `X-Zendesk-Webhook-Secret-Header` HMAC signature per Zendesk's webhook signing spec.
  2. For automated: require a pre-shared API key in the `Authorization: Bearer <key>` header; validate against `process.env.INTAKE_API_KEY`.
  3. Return `401 Unauthorized` for requests that fail signature or key verification.

---

### COMP-007: No TLS / HTTPS Enforcement
- **Severity:** Medium
- **Framework/Control:** OWASP-ASVS V9.1.1 · SOC2 CC6.1 · ISO27001 A.10.1.1
- **File/Component:** `Source/Backend/src/app.ts`
- **Observation:** The application does not enforce HTTPS. It listens on HTTP without any redirect, and the `helmet` HSTS header (see COMP-004) is absent. In a deployment that exposes port 3001 directly, all API traffic (including future credential tokens) travels in plaintext. OWASP-ASVS V9.1.1 requires TLS for all communications.
- **Remediation:**
  1. At the infrastructure level, terminate TLS at a reverse proxy (nginx/Caddy) and enforce HTTP→HTTPS redirect.
  2. At the application level, add `helmet.hsts()` (see COMP-004) so browsers enforce HTTPS on subsequent visits.
  3. Document the TLS termination strategy in the deployment runbook.

---

### COMP-008: No Right-to-Erasure / Hard Delete Mechanism
- **Severity:** Medium
- **Framework/Control:** GDPR Art. 17 · ISO27001 A.18.1.3
- **File/Component:** `Source/Backend/src/store/workItemStore.ts`
- **Observation:** The store implements only soft-delete (`item.deleted = true`). The `changeHistory` array — which records all past field values, actor identifiers, and reasons — is retained indefinitely on the soft-deleted record. The in-memory store provides no purge capability. There is no endpoint or service function for hard deletion or for purging change history. Under GDPR Art. 17, data subjects have the right to erasure of personal data; Art. 17(1)(e) requires erasure when data is no longer necessary for the purpose for which it was collected.
- **Remediation:**
  1. Add a `purgeWorkItem(id)` function in `workItemStore` that permanently removes the record from the `items` Map.
  2. Expose `DELETE /api/work-items/:id/purge` restricted to an `admin` role.
  3. When migrating to a persistent database, add a migration-time data-retention TTL and a cron job to hard-delete records older than the retention window.

---

### COMP-009: Stack Traces Written to Logs at ERROR Level
- **Severity:** Low
- **Framework/Control:** OWASP-ASVS V7.4.1
- **File/Component:** `Source/Backend/src/middleware/errorHandler.ts` (line 6)
- **Observation:** `logger.error({ msg: 'Unhandled error', err: err.message, stack: err.stack })` writes the full stack trace to the log stream. While the client receives only `"Internal server error"`, log aggregation systems (e.g., Elasticsearch, CloudWatch) may be accessed by personnel without authorisation to see internal file paths and dependency versions. Stack traces should be retained for investigation but classified as `SENSITIVE` and access-controlled in the log store.
- **Remediation:**
  1. Keep stack trace logging at `ERROR` level — it is necessary for debugging.
  2. Add a `sensitive: true` field to stack-trace log entries so log aggregation pipelines can apply restricted access policies.
  3. Document that production log access requires the `security-team` or `ops` role.

---

### COMP-010: Metrics Endpoint Unauthenticated and Externally Reachable
- **Severity:** Low
- **Framework/Control:** SOC2 CC6.3 · OWASP-ASVS V4.1.1
- **File/Component:** `Source/Backend/src/app.ts` (lines 34–37)
- **Observation:** `GET /metrics` exposes Prometheus metrics without any authentication. These metrics include counter labels (e.g., `team`, `source`, `type`, `verdict`) that reveal operational details about the system's internal state. If the port is reachable externally, an attacker gains visibility into throughput, dispatch patterns, and assessment verdicts.
- **Remediation:**
  1. Restrict `/metrics` to internal network access only (firewall rule or separate internal-only port).
  2. Alternatively, add bearer-token authentication to `/metrics` using the Prometheus scrape config's `bearer_token` option.

---

## Compliance Matrix

| Framework | Control | Description | Status | Finding |
|-----------|---------|-------------|--------|---------|
| OWASP-ASVS L2 | V2.1.1 | Authentication required for all API access | ❌ FAIL | COMP-001, COMP-006 |
| OWASP-ASVS L2 | V4.1.1 | Access control enforces least privilege | ❌ FAIL | COMP-002, COMP-010 |
| OWASP-ASVS L2 | V6.1.1 | Sensitive data encrypted at rest | ⬜ N/A | No PII fields in data model |
| OWASP-ASVS L2 | V7.1.1 | Authentication events logged | ❌ FAIL | COMP-003 |
| OWASP-ASVS L2 | V7.4.1 | Error handling does not leak sensitive data to clients | ✅ PASS | Clients get generic errors |
| OWASP-ASVS L2 | V9.1.1 | TLS enforced for all communications | ❌ FAIL | COMP-007 |
| OWASP-ASVS L2 | V13.1.5 | Rate limiting applied to APIs | ❌ FAIL | COMP-005 |
| OWASP-ASVS L2 | V14.4.1–V14.4.6 | Security HTTP headers present | ❌ FAIL | COMP-004 |
| SOC2-Type2 | CC6.1 | Logical and physical access controls | ❌ FAIL | COMP-001, COMP-004, COMP-007 |
| SOC2-Type2 | CC6.2 | Logical access provisioned by authorised role | ❌ FAIL | COMP-002 |
| SOC2-Type2 | CC6.3 | Access restricted to authorised users | ❌ FAIL | COMP-002, COMP-006, COMP-010 |
| SOC2-Type2 | CC7.1 | System events monitored and logged | ⚠️ PARTIAL | COMP-003 (state_transition partial; login/denied missing) |
| SOC2-Type2 | CC8.1 | Change management processes in place | ⚠️ PARTIAL | changeHistory exists; no actor identity |
| GDPR | Art. 17 | Right to Erasure (hard delete) | ❌ FAIL | COMP-008 |
| GDPR | Art. 25 | Data protection by design | ❌ FAIL | COMP-001, COMP-002, COMP-004 |
| GDPR | Art. 32 | Security of processing | ❌ FAIL | COMP-001, COMP-007 |
| ISO27001 | A.9.1.2 | Access to networks and network services | ❌ FAIL | COMP-002 |
| ISO27001 | A.9.4.2 | Secure log-on procedures | ❌ FAIL | COMP-001 |
| ISO27001 | A.10.1.1 | Policy on use of cryptographic controls | ❌ FAIL | COMP-007 |
| ISO27001 | A.12.4.1 | Event logging | ⚠️ PARTIAL | COMP-003 (operational logs present; security audit events missing) |
| ISO27001 | A.18.1.3 | Protection of records | ❌ FAIL | COMP-008 |

**Controls evaluated:** 20  
**Pass:** 1 (V7.4.1 — error responses do not leak internals to clients)  
**Partial:** 3 (CC7.1, CC8.1, A.12.4.1)  
**Fail:** 14  
**N/A:** 1 (V6.1.1 — no PII fields in this application's data model)  
**Compliance pass rate: 20% (1 hard pass + 3 partial / 19 applicable controls)**

---

## Grade Assessment (per security.config.yml grading scale)

| Grade | Criteria | Met? |
|-------|----------|------|
| A | 0 Critical, ≤2 High, ≥90% pass rate | ❌ |
| B | 0 Critical, ≤6 High, ≥75% pass rate | ❌ |
| C | ≤1 Critical, ≤12 High, ≥60% pass rate | ❌ |
| D | ≤2 Critical | ❌ |

**Assigned Grade: D** — The application has 4 High-severity findings (COMP-001, COMP-002, COMP-003, COMP-006) and an overall pass rate of 20%, which does not meet any graded tier above D.

> Grade F is reserved for red-team breach of a critical objective (not evaluated here).

---

## Remediation Priority

| Priority | Finding | Effort | Impact |
|----------|---------|--------|--------|
| P1 | COMP-001 (Authentication) | High | Blocks all other access-control work |
| P1 | COMP-002 (Authorisation) | Medium | Depends on COMP-001 |
| P1 | COMP-006 (Webhook auth) | Low | Independent; immediate risk |
| P2 | COMP-003 (Audit events) | Medium | Depends on COMP-001 for actor identity |
| P2 | COMP-004 (Security headers) | Low | `npm install helmet cors` |
| P2 | COMP-005 (Rate limiting) | Low | `npm install express-rate-limit` |
| P3 | COMP-007 (TLS enforcement) | Medium | Infrastructure + app |
| P3 | COMP-008 (Hard delete) | Medium | New endpoint + store function |
| P4 | COMP-009 (Stack traces) | Low | Log classification only |
| P4 | COMP-010 (Metrics auth) | Low | Firewall or bearer token |
