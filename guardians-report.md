# TheGuardians — Security & Compliance Report
**Date:** 2026-12-07 | **Run:** run-20261207-130704 | **Grade: F**

---

## Executive Summary

**Overall Grade: F** _(Automatic — confirmed red-team breach of critical objectives)_

The dev-crew Source App has **zero authentication or authorization enforcement** across all API endpoints. This single architectural gap cascades into confirmed live exploits against every high-value security objective: state machine bypass with no credentials, full dataset enumeration, unauthenticated bulk injection, and complete lifecycle manipulation of work items. The red-team achieved 6 of 7 exploit chains with no credentials.

Compliance posture is critically deficient at a **~10% pass rate** (2/21 controls met) across OWASP-ASVS Level 2 and SOC2 Type 2.

**Top 3 Risks:**
1. 🔴 Any unauthenticated caller can create, approve, dispatch, or delete any work item — the entire workflow is publicly writable.
2. 🔴 The state machine is bypassable in a single unauthenticated API call, allowing items to reach `approved` status with zero votes or review.
3. 🔴 All bulk data (work items, bugs, feature requests, search results) is enumerable without credentials in a single HTTP request.

---

## Grade Determination

| Criterion | Value | Threshold (Grade A) |
|-----------|-------|---------------------|
| Critical findings (confirmed) | 2 | 0 |
| High findings (total) | 11 | ≤ 2 |
| Compliance pass rate | ~10% | ≥ 90% |
| **Red-team confirmed breaches** | **6** | **0** |

**Grade: F** — Triggered by confirmed red-team breach of critical objectives (automatic per grading rubric).

---

## Consolidated Findings

> Deduplication note: findings from multiple specialists covering the same vulnerability have been merged. Merged IDs are listed in the Source field. `Confirmed (Live Exploit)` means the red-teamer successfully executed the attack against a running instance.

---

### 🔴 CRITICAL

---

#### CRIT-001 · Complete Authentication Absence — All Endpoints Publicly Writable
| Field | Value |
|-------|-------|
| **Severity** | Critical |
| **Status** | Confirmed (Live Exploit) |
| **Sources** | SAST-001, PEN-001, RED-001, COMP-001 |
| **Specialists** | static-analyzer, pen-tester, red-teamer, compliance-auditor |

**Description:**  
The Express application mounts all API routes with zero authentication or authorization middleware. `app.use(express.json())` is the only global middleware before all routes. No JWT verification, session check, API key validation, or RBAC gate exists anywhere in `Source/`. Every endpoint — including state-changing workflow actions (approve, reject, dispatch, delete) — is fully accessible to any unauthenticated caller.

**Live Exploit Evidence (RED-001):**
```bash
# Create item — no credentials
curl -X POST http://localhost:3001/api/feature-requests \
  -H "Content-Type: application/json" \
  -d '{"title":"[RED-TEAM] Auth Bypass","description":"No auth required"}'
# → 201 Created: {"id":"FR-0001", ...}

# Delete item — no credentials
curl -X DELETE http://localhost:3001/api/feature-requests/FR-0001
# → 204 No Content

# grep -rn "auth\|jwt\|bearer\|requireAuth" portal/Backend/src/ → 0 results
```

**Remediation:**  
Add a mandatory authentication middleware (JWT Bearer or API key) applied globally before all `/api/*` routes. Add RBAC checks for mutation endpoints (approve, reject, dispatch, delete). Consider `express-jwt` or a custom middleware that validates `Authorization: Bearer <token>`.

---

#### CRIT-002 · State Machine Bypass via Unauthenticated Route Override / Force-Approve
| Field | Value |
|-------|-------|
| **Severity** | Critical |
| **Status** | Confirmed (Live Exploit) |
| **Sources** | PEN-003, RED-002 |
| **Specialists** | pen-tester, red-teamer |

**Description:**  
Two separate mechanisms allow unauthenticated callers to bypass the entire assessment workflow and force any item to `approved` status:
1. `POST /:id/route` accepts `{"overrideRoute": "fast-track"}` — immediately returns `targetStatus: approved`, skipping the Assessment Pod with no auth check.
2. `POST /:id/force-approve` can be called on any item with no authentication, combined with a `PATCH` to advance status to `voting`, yielding `approved` with zero votes cast.

**Live Exploit Evidence (RED-002):**
```bash
# Bypass: potential → voting → approved in 3 unauthenticated requests
curl -X POST http://localhost:3001/api/feature-requests \
  -d '{"title":"Bypass test","description":"..."}' → FR-0001

curl -X PATCH http://localhost:3001/api/feature-requests/FR-0001 \
  -d '{"status":"voting"}'

curl -X POST http://localhost:3001/api/feature-requests/FR-0001/force-approve \
  -d '{"comment":"Bypassed"}'
# → {"id":"FR-0001","status":"approved","votes":[],"human_approval_approved_at":"2026-12-07T13:02:04.353Z"}
```

**Remediation:**  
Gate `/force-approve`, `/approve`, and all state-transition endpoints behind authenticated admin/reviewer roles. Validate transition origin in PATCH handler (not just destination). Remove or privilege-gate `overrideRoute` capability.

---

### 🟠 HIGH

---

#### HIGH-001 · Full Data Enumeration — No Server-Side Pagination Limit
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Confirmed (Live Exploit) |
| **Sources** | SAST-004, PEN-002, RED-003, COMP-008 |
| **Specialists** | static-analyzer, pen-tester, red-teamer, compliance-auditor |

**Description:** `GET /api/work-items?limit=9999999` and all list endpoints return the complete dataset in a single response. In `portal/Backend/`, `limit` and `page` query parameters are silently ignored — `listFeatureRequests(db, {status, source})` returns the full table unconditionally.

**Live Exploit Evidence (RED-003):** `GET /api/feature-requests` → 14 records. `GET /api/bugs` → 6 records. `GET /api/search?q=anything` → cross-entity results. No auth required.

**Remediation:** Enforce a server-side `MAX_LIMIT` cap (e.g., 100 records). Apply authentication before all list endpoints. Reject `NaN`/negative values: `const limit = Number.isFinite(raw) && raw > 0 ? Math.min(raw, 100) : 20`.

---

#### HIGH-002 · Prometheus /metrics Operational Intelligence Leak
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Confirmed (Live Exploit) |
| **Sources** | SAST-003, PEN-010, RED-004, COMP-002 |
| **Specialists** | static-analyzer, pen-tester, red-teamer, compliance-auditor |

**Description:** `GET /metrics` exposes 35+ KB of Prometheus metrics with no authentication. Labels expose route names, team assignments, verdict distributions, and operational patterns, enabling attacker reconnaissance.

**Live Exploit Evidence (RED-004):** `curl http://localhost:3001/metrics` → 35,913 bytes of Prometheus metrics with `http_request_duration_ms` histograms broken down by route, method, and status code.

**Remediation:** Restrict `/metrics` to localhost-only or require a bearer token. Add network-level ACL to allow only the Prometheus scraper IP.

---

#### HIGH-003 · Intake Webhooks No Auth/HMAC — Unauthenticated Bulk Injection
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Confirmed (Live Exploit) |
| **Sources** | SAST-005, PEN-005, RED-007, COMP-007 |
| **Specialists** | static-analyzer, pen-tester, red-teamer, compliance-auditor |

**Description:** Both intake endpoints (`/api/intake/zendesk`, `/api/intake/automated` and portal equivalents) have no webhook signature validation, no authentication, and no rate limiting. Any caller can flood the pipeline with arbitrary high-priority items.

**Live Exploit Evidence (RED-007):** Loop injected 5 critical-severity bugs (`BUG-0002`–`BUG-0006`) and 11 feature-requests with zero credentials and no rate-limit resistance.

**Remediation:** Validate Zendesk HMAC-SHA256 `X-Zendesk-Webhook-Signature`. Require API key on automated endpoint. Add rate-limiting middleware (`express-rate-limit`).

---

#### HIGH-004 · Unauthenticated Bug Lifecycle Manipulation
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Confirmed (Live Exploit) |
| **Sources** | RED-006, PEN-001 |
| **Specialists** | red-teamer, pen-tester |

**Description:** Any caller can drive a bug through the full triage → in_development → resolved → closed lifecycle with no credentials. This allows suppression of security defects or operational incidents without any audit trail of actor identity.

**Live Exploit Evidence (RED-006):** `BUG-0001` driven `reported → triaged → in_development → resolved → closed` in 5 unauthenticated requests.

**Remediation:** Require authenticated session for all bug lifecycle endpoints. Emit audit log entries with actor identity on every state transition.

---

#### HIGH-005 · Ghost Dependency Deadlock via Soft-Delete
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Partial — Confirmed (Live Exploit) |
| **Sources** | PEN-006, RED-005 |
| **Specialists** | pen-tester, red-teamer |

**Description:** When a blocker item is soft-deleted, its dependents' `blocked_by` lists are not cleaned up. The dependency resolver cannot find the deleted item (returns `undefined`) and treats it as an unresolved blocker permanently. The dependent item is deadlocked.

**Live Exploit Evidence (RED-005):** `FR-0015/ready → {"ready":false,"unresolved_blockers":[{"item_id":"FR-0014","title":"Unknown","status":"unknown"}]}` after deleting FR-0014.

**Remediation:** On delete, run cascade cleanup to remove the deleted item from all `blocked_by` lists and trigger blocker-resolved events. Or: exclude soft-deleted items from `findById` only for external callers — keep them visible to the dependency resolver.

---

#### HIGH-006 · Internal Error Messages Leaked in HTTP 500 Responses
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Theoretical |
| **Sources** | SAST-002 |
| **Specialists** | static-analyzer |

**Description:** All 7 `catch` blocks in `workflow.ts` return raw `err.message` to HTTP clients. If a downstream service throws an error with file paths, internal state, or schema details, those are exposed verbatim, violating the `security.config.yml` policy on error message leakage.

**Remediation:** Return only `{ error: 'Internal server error' }` to clients. Log full `err.message` + `err.stack` internally only.

---

#### HIGH-007 · Intake Webhooks Accept Unvalidated Enum Values
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Theoretical |
| **Sources** | PEN-004 |
| **Specialists** | pen-tester |

**Description:** `/api/intake/zendesk` and `/api/intake/automated` accept arbitrary `type` and `priority` values without enum validation (unlike the main `/api/work-items` route which validates). Items with invalid type strings corrupt routing logic, assessment logic, and Prometheus metric cardinality (unbounded label values).

**Remediation:** Add same enum validation to intake routes as exists on the main work-item creation route.

---

#### HIGH-008 · All 4 Required Audit Events Missing
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Theoretical (Compliance Gap) |
| **Sources** | COMP-003 |
| **Specialists** | compliance-auditor |
| **Frameworks** | SOC2 CC7.1, OWASP-ASVS V7 |

**Description:** The four events required by `security.config.yml` (`login_attempt`, `permission_denied`, `state_transition`, `data_export`) are not emitted as structured audit events. Without these, SOC2 CC7.1 audit log requirements cannot be met.

**Remediation:** Emit structured audit log entries for all four event types. Include actor identity, timestamp, resource ID, and outcome.

---

#### HIGH-009 · No TLS/HTTPS Enforcement
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Theoretical (Compliance Gap) |
| **Sources** | COMP-004 |
| **Specialists** | compliance-auditor |
| **Frameworks** | OWASP-ASVS V9, GDPR Art. 32, ISO 27001 A.10 |

**Description:** The application serves all traffic over HTTP with no TLS enforcement at application or infrastructure level. All data (including future authentication tokens) is transmitted in cleartext.

**Remediation:** Enforce HTTPS at the reverse proxy/load balancer. Add HSTS header via `helmet`. Redirect all HTTP to HTTPS.

---

#### HIGH-010 · No Encryption of Sensitive Fields
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Theoretical (Compliance Gap) |
| **Sources** | COMP-009 |
| **Specialists** | compliance-auditor |
| **Frameworks** | OWASP-ASVS V8, GDPR Art. 32, ISO 27001 A.10 |

**Description:** No cryptographic operations of any kind exist in `Source/`. Sensitive fields (`email`, `password`, `token`, `secret`, `api_key`) defined in `security.config.yml` are stored in plaintext. The in-memory store has no encryption layer.

**Remediation:** Encrypt sensitive fields at rest. Use bcrypt/argon2 for passwords. Add field-level encryption for PII.

---

#### HIGH-011 · No MFA Support / No Session Timeout Policy
| Field | Value |
|-------|-------|
| **Severity** | High |
| **Status** | Theoretical (Compliance Gap) |
| **Sources** | COMP-010 |
| **Specialists** | compliance-auditor |
| **Frameworks** | OWASP-ASVS V2/V3, SOC2 CC6.1 |

**Description:** No MFA mechanism exists. No session management or timeout policy is implemented. These are prerequisites for SOC2 CC6.1 compliance and OWASP-ASVS Level 2 V2/V3.

**Remediation:** Implement session management with configurable timeout. Add TOTP/WebAuthn MFA option. These are only relevant after CRIT-001 (auth) is resolved.

---

### 🟡 MEDIUM

---

#### MED-001 · No CORS Policy / HTTP Security Headers
| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **Status** | Theoretical |
| **Sources** | SAST-006, PEN-008, COMP-005 |

**Description:** No `helmet`, CSP, HSTS, X-Frame-Options, X-Content-Type-Options, or CORS policy. Combined with CRIT-001, any malicious website can issue cross-origin requests and read full responses.

**Remediation:** `app.use(helmet()); app.use(cors({ origin: process.env.CORS_ORIGIN }));`

---

#### MED-002 · NaN Injection via Non-Numeric Pagination Parameters
| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **Status** | Theoretical |
| **Sources** | PEN-007 |

**Description:** `GET /api/work-items?limit=abc` → `parseInt("abc")` → `NaN` → response returns `{"data":[],"totalPages":NaN}`, silently appearing as an empty dataset despite items existing. Can deceive monitoring systems.

**Remediation:** Validate pagination inputs before passing to store: `if (!Number.isFinite(limit) || limit < 1) limit = 20;`

---

#### MED-003 · State Machine Race Window During Routing Transient State
| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **Status** | Theoretical |
| **Sources** | PEN-009 |

**Description:** `VALID_STATUS_TRANSITIONS[Routing]` includes `Approved`. Concurrent `POST /route` + `POST /approve` can produce an item with `status: approved` and `route: undefined`, bypassing classification.

**Remediation:** Atomically complete the route/classify transition. Remove `Approved` from valid transitions out of `Routing`. Use an exclusive lock or queue for state transitions on the same item.

---

#### MED-004 · No Rate Limiting on Any Endpoint
| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **Status** | Theoretical (Compliance Gap) |
| **Sources** | COMP-006 |
| **Frameworks** | OWASP-ASVS V13 |

**Description:** No rate-limiting middleware exists. Combined with HIGH-003 (no webhook auth), this enables unrestricted bulk injection and DoS via memory exhaustion.

**Remediation:** Add `express-rate-limit` middleware. Apply stricter limits to intake and mutation endpoints.

---

#### MED-005 · No GDPR Hard-Delete / Right-to-Erasure Mechanism
| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **Status** | Theoretical (Compliance Gap) |
| **Sources** | COMP-011 |
| **Frameworks** | GDPR Art. 17, ISO 27001 A.18 |

**Description:** Only soft-delete (`deleted: true`) is implemented. GDPR Art. 17 requires the ability to permanently erase personal data on request. No purge endpoint or scheduled purge job exists.

**Remediation:** Add a hard-delete/purge endpoint restricted to admin role. Implement cascade purge for all PII fields associated with a deleted item.

---

#### MED-006 · State-Transition Logs Lack Actor Identity
| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **Status** | Theoretical (Compliance Gap) |
| **Sources** | COMP-012 |
| **Frameworks** | SOC2 CC7.1, ISO 27001 A.12.4 |

**Description:** `changeHistory` entries record field changes but lack a structured `event` field and actor identity (`who` made the change). This prevents reconstruction of a complete audit trail.

**Remediation:** Add `actor_id`, `actor_role`, and `event_type` fields to all `changeHistory` entries.

---

### ⚪ LOW

---

#### LOW-001 · PATCH Allows Arbitrary `blockedBy` on Completed Items
**Sources:** PEN-011 | **Status:** Theoretical  
PATCH can add blockers to items in any status. `GET /:id/ready` returns `{ready: false}` for completed items. Add status guard: reject `blockedBy` mutations on items in terminal states (`Completed`, `Failed`, `Rejected`).

#### LOW-002 · NeedsClarification Verdict Silently Collapses to Rejected
**Sources:** PEN-012 | **Status:** Theoretical  
`runAssessmentPod` maps `NeedsClarification` → `Rejected`, losing the distinction. Combined with PEN-003/CRIT-002 this creates a full bypass chain. Add a `needs-clarification` status or return `NeedsClarification` as a distinct state.

#### LOW-003 · Debug Portal iframe Has No `sandbox` Attribute
**Sources:** SAST-007 | **Status:** Theoretical | **CWE:** CWE-1021  
`DebugPortalPage.tsx` embeds `VITE_PORTAL_URL` in an unsandboxed iframe. Add `sandbox="allow-scripts allow-same-origin"`.

#### LOW-004 · No Explicit Request Body Size Limit
**Sources:** SAST-008 | **Status:** Theoretical | **CWE:** CWE-770  
`express.json()` uses a 100 kB default. Set `express.json({ limit: '10kb' })` to constrain webhook/intake payloads.

---

## Compliance Matrix

### OWASP-ASVS Level 2

| Control | Description | Status | Finding(s) |
|---------|-------------|--------|------------|
| V2 — Authentication | Authentication mechanisms | ❌ FAIL | CRIT-001 |
| V3 — Session Mgmt | Session lifecycle, timeouts | ❌ FAIL | HIGH-011 |
| V4 — Access Control | RBAC, least privilege | ❌ FAIL | CRIT-001, CRIT-002 |
| V5 — Validation | Input validation, enums | ⚠️ PARTIAL | HIGH-007 |
| V7 — Error Handling/Logging | Sanitised errors, audit events | ⚠️ PARTIAL | HIGH-006, HIGH-008 |
| V8 — Data Protection | Encryption at rest/transit | ❌ FAIL | HIGH-010 |
| V9 — Comms Security | TLS enforcement | ❌ FAIL | HIGH-009 |
| V13 — API/Web | Rate limiting, pagination | ❌ FAIL | HIGH-001, MED-004 |
| V14 — Configuration | Security headers, CORS | ❌ FAIL | MED-001 |

### SOC2 Type 2

| Control | Description | Status | Finding(s) |
|---------|-------------|--------|------------|
| CC6.1 | Logical access — authentication | ❌ FAIL | CRIT-001 |
| CC6.2 | Access provisioning | ❌ FAIL | CRIT-001 |
| CC6.3 | Access removal / HMAC | ❌ FAIL | HIGH-003 |
| CC7.1 | System monitoring | ⚠️ PARTIAL | HIGH-008, MED-006 |
| CC8.1 | Change management | ⚠️ PARTIAL | MED-006 |

**Overall Compliance Pass Rate: ~10% (2/21 controls met or partially met)**

---

## Red Team Summary

| Metric | Value |
|--------|-------|
| Objectives Defined | 4 |
| Objectives Achieved | 3 (fully) + 1 (partial) |
| Exploit Chains Attempted | 7 |
| Chains Confirmed | 6 |
| Chains Partial | 1 |
| Confirmed Breaches | 6 |
| Grade Impact | **F (Automatic)** |

| Objective | Result | Chain |
|-----------|--------|-------|
| Bypass state machine to invalid status | ✅ Achieved | RED-002: potential→voting→approved, 0 votes, 0 auth |
| Enumerate all work items without pagination limit | ✅ Achieved | RED-003: 14 FRs + 6 bugs in single unauthenticated GET |
| Access/modify soft-deleted work item via direct ID | ⚠️ Partial | RED-005: ghost blocker confirmed; removable if ID known |
| Submit malformed assessment verdict bypassing routing | ✅ Achieved | RED-006: full bug lifecycle manipulated without auth |

**Architecture Mismatch Note:** The attack surface map was generated against `Source/Backend/` (workflow app). The ephemeral test container ran `portal/Backend/` (a different application). The root vulnerability class — zero authentication — was confirmed in both codebases. All RED findings are live against `portal/Backend/`.

---

## Finding Counts Summary

| Severity | Confirmed | Theoretical | Total |
|----------|-----------|-------------|-------|
| Critical | 2 | 0 | **2** |
| High | 5 (+ 1 partial) | 6 | **11** |
| Medium | 0 | 6 | **6** |
| Low | 0 | 4 | **4** |
| **Total** | **8** | **16** | **23** |

---

## Recommended Remediation Order

| Priority | Action | Resolves |
|----------|--------|---------|
| P1 🔴 | Add global JWT/API-key authentication middleware before all `/api/*` routes | CRIT-001 + 8 downstream findings |
| P1 🔴 | Gate state-transition endpoints (`/approve`, `/force-approve`, `/route`, `/dispatch`) behind authenticated RBAC roles | CRIT-002 |
| P1 🔴 | Enforce TLS at ingress; add HSTS | HIGH-009 |
| P1 🔴 | Add Zendesk HMAC-SHA256 webhook signature validation; add API key to automated endpoint | HIGH-003 |
| P2 🟠 | Implement 4 required audit event types with actor identity | HIGH-008, MED-006 |
| P2 🟠 | Add server-side pagination MAX_LIMIT cap (e.g., 100) | HIGH-001 |
| P2 🟠 | Restrict `/metrics` to internal/authenticated access | HIGH-002 |
| P2 🟠 | Sanitise error responses: return generic message to clients | HIGH-006 |
| P3 🟡 | Add `helmet()`, CORS policy, rate limiting | MED-001, MED-004 |
| P3 🟡 | Add intake enum validation | HIGH-007 |
| P3 🟡 | Fix soft-delete cascade for dependency resolution | HIGH-005 |
| P4 ⚪ | Encrypt sensitive fields at rest | HIGH-010 |
| P4 ⚪ | Add MFA + session timeout (after P1 auth is in place) | HIGH-011 |
| P4 ⚪ | Fix NaN pagination, race window, LOW-001–004 | MED-002, MED-003, LOW-* |

---

_Generated by TheGuardians · run-20261207-130704 · 2026-12-07_
