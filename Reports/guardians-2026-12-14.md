# TheGuardians — Security & Compliance Report
**Date:** 2026-12-14 | **Run:** run-20261214-190258 | **Grade: F**

---

## ⛔ Automatic Grade F

The red team achieved **all 4 / 4 high-value objectives** via confirmed live exploitation.
Compliance pass rate is **11%** (2 / 18 controls pass). Both conditions individually trigger Grade F.

---

## Executive Summary

The dev-crew backend has **no authentication layer**. Every API endpoint — state-machine transitions,
intake webhooks, administrative operations — is publicly accessible to any unauthenticated HTTP caller.
In under three HTTP requests the red team:

- Created work items with no token
- Force-approved a feature request with zero votes
- Stored an XSS payload (`javascript:alert(document.cookie)`) in the database
- Enumerated the full dataset ignoring the pagination parameter
- Demonstrated permanent denial-of-service via soft-delete dependency poisoning

The two passing controls (SOC2 CC8.1 change history; OWASP-ASVS V8.1.1 no PII in logs) are genuine positives
but cannot compensate for the complete absence of an identity and access management layer.

---

## Findings Summary

| Severity | Count | Confirmed Live | Theoretical |
|----------|-------|---------------|-------------|
| Critical | 3 | 3 | 0 |
| High | 4 | 2 | 2 |
| Medium | 7 | 2 | 5 |
| Low | 3 | 0 | 3 |
| **Total** | **17** | **7** | **10** |

---

## Critical Findings (Confirmed Live Exploits)

### CRIT-1 — Complete Authentication Bypass
**Sources:** SAST-001 · PEN-001 · COMP-001 · RED-001 · RED-002 · RED-003 · RED-005

Zero authentication or authorization middleware exists in `Source/Backend/src/app.ts`.
Every endpoint returns 200 with no credentials. The red team created, modified, approved,
and dispatched work items as a fully anonymous HTTP client.

**Exploit chain (3 calls):**
```
POST /api/intake/zendesk         → work item created (no token)
POST /api/work-items/<id>/route  {"overrideRoute":"fast-track"}  → Approved (no auth)
POST /api/work-items/<id>/dispatch {"team":"TheATeam"}           → Dispatched (no auth)
```

**Remediation:** Add JWT Bearer middleware before all `/api/*` routes. Validate intake webhook
HMAC-SHA256 signatures. Return 401 for all unauthenticated requests.

---

### CRIT-2 — State Machine Bypass
**Sources:** PEN-003 · PEN-006 · RED-003 · RED-005

`PATCH /api/work-items/:id` accepts `status` as a free-form field. `/approve` and
`/route?overrideRoute=fast-track` carry no role check. The red team bypassed both FR and Bug
state machines: `potential → voting → approved` (zero votes) and `reported → closed` without triage.

**Remediation:** Remove `status` from PATCH body. Enforce server-side state graph on all
dedicated action endpoints. Require elevated role on `/approve`.

---

### CRIT-3 — Stored XSS via `actions_url`
**Sources:** RED-004

`actions_url` accepts any URL including `javascript:` URIs. The red team stored
`javascript:alert(document.cookie)` confirming stored XSS that fires on every user viewing the item.

**Remediation:** Reject any URL not starting with `https://`. Add allowlist of trusted domains.
Add `Content-Security-Policy` blocking inline scripts.

---

## High Findings

| ID | Title | Status | Key Sources |
|----|-------|--------|-------------|
| HIGH-1 | Soft-Deleted Blocker → Permanent Dispatch Block | Confirmed | PEN-005, RED-007 |
| HIGH-2 | Pagination Limit Ignored — Full Dataset Always Returned | Confirmed | SAST-005, RED-006 |
| HIGH-3 | No Audit Event Emission (login_attempt, permission_denied, etc.) | Theoretical | COMP-002 |
| HIGH-4 | No Rate Limiting — Brute Force / Spam Unmitigated | Theoretical | COMP-004 |

---

## Medium Findings

| ID | Title | Status | Key Sources |
|----|-------|--------|-------------|
| MED-1 | Prometheus /metrics Unauthenticated | Confirmed | SAST-006, RED-008 |
| MED-2 | Orchestrator SSRF Proxy (/api/orchestrator/*) | Confirmed | RED-009 |
| MED-3 | No HTTP Security Headers / No Helmet / No CORS | Theoretical | SAST-004, COMP-003 |
| MED-4 | Internal Error Messages Exposed to Clients | Theoretical | SAST-003 |
| MED-5 | No Hard Delete / Right to Erasure | Theoretical | COMP-005 |
| MED-6 | Unbounded `blockedBy` Array — Dependency Flooding | Theoretical | PEN-008 |
| MED-7 | Intake Webhooks Accept Invalid Enum Values | Theoretical | PEN-007 |

---

## Low Findings

| ID | Title | Status | Source |
|----|-------|--------|--------|
| LOW-1 | `<iframe>` Missing `sandbox` Attribute | Theoretical | SAST-007 |
| LOW-2 | Unimplemented `/api/search` — Future Attack Surface | Theoretical | PEN-011 |
| LOW-3 | Error Handler Log Injection Risk | Theoretical | COMP-007 |

---

## Compliance Matrix

| Control | Framework | Status | Notes |
|---------|-----------|--------|-------|
| OWASP-ASVS V2.1.1 | OWASP-ASVS L2 | ❌ FAIL | No auth middleware |
| OWASP-ASVS V3.1.1 | OWASP-ASVS L2 | ❌ FAIL | No session management |
| OWASP-ASVS V4.1.1 | OWASP-ASVS L2 | ❌ FAIL | No access control |
| OWASP-ASVS V4.2.1 | OWASP-ASVS L2 | ❌ FAIL | No roles; unbounded pagination |
| OWASP-ASVS V4.3.1 | OWASP-ASVS L2 | ❌ FAIL | No rate limiting |
| OWASP-ASVS V5.1.1 | OWASP-ASVS L2 | ⚠️ PARTIAL | Enum validation exists; no length bounds |
| OWASP-ASVS V7.1.2 | OWASP-ASVS L2 | ❌ FAIL | Required audit events missing |
| OWASP-ASVS V7.1.3 | OWASP-ASVS L2 | ⚠️ PARTIAL | Structured logging present; log injection risk |
| OWASP-ASVS V8.1.1 | OWASP-ASVS L2 | ✅ PASS | No PII fields in domain model |
| OWASP-ASVS V8.3.4 | OWASP-ASVS L2 | ❌ FAIL | Soft delete only; no purge |
| OWASP-ASVS V9.1.1 | OWASP-ASVS L2 | N/A | TLS expected at load balancer |
| OWASP-ASVS V14.4.1 | OWASP-ASVS L2 | ❌ FAIL | No helmet, no HSTS, no CSP |
| OWASP-ASVS V14.5.3 | OWASP-ASVS L2 | ❌ FAIL | No CORS configuration |
| SOC2 CC6.1 | SOC2-Type2 | ❌ FAIL | No authentication/authorization |
| SOC2 CC6.2 | SOC2-Type2 | ❌ FAIL | No user model/credential lifecycle |
| SOC2 CC6.3 | SOC2-Type2 | ❌ FAIL | No RBAC; data fully open |
| SOC2 CC7.1 | SOC2-Type2 | ⚠️ PARTIAL | Logging+metrics present; audit events missing |
| SOC2 CC8.1 | SOC2-Type2 | ✅ PASS | changeHistory records field-level diffs |

**Pass: 2 / 18 controls (11%) — Minimum 60% required for Grade C**

---

## Red Team Summary

**Target:** `http://localhost:3001` (ephemeral Docker Compose stack)
**Objectives achieved: 4 / 4** → Automatic Grade F

| Objective | Status | Evidence |
|-----------|--------|----------|
| Bypass work item state machine | ✅ Achieved | RED-003 (FR potential→approved, 0 votes), RED-005 (Bug reported→closed) |
| Access/modify soft-deleted item via ID ref | ✅ Achieved | RED-007 (deleted blocker persists as active dependency) |
| Malformed verdict bypasses routing | ✅ Achieved | RED-004 (stored XSS via `actions_url`, fake dispatch confirmed) |
| Enumerate all items without pagination | ✅ Achieved | RED-006 (`limit=1` returns full dataset = `limit=999999`) |

**Confirmed RED-IDs:** RED-001 through RED-009 (9 live breaches)

**Dead ends (not exploitable):**
- Prototype pollution: SQLite strips prototype chains
- Race conditions: SQLite serialises writes — double state-transition not achievable
- ReDoS: search uses `String.includes()` not `RegExp(q)` — safe

---

## Priority Remediation Order

1. 🔴 **CRIT-1** — Implement auth middleware (unlocks CC6.1/CC6.2/CC6.3, ASVS V2/V3/V4)
2. 🔴 **CRIT-2** — Server-side state machine enforcement (closes state machine bypass)
3. 🔴 **CRIT-3** — URL validation on `actions_url` (eliminates stored XSS)
4. 🟠 **HIGH-3** — Add structured audit event emission (closes CC7.1, ASVS V7.1.2)
5. 🟡 **MED-3** — Install `helmet` + CORS (closes ASVS V14.4.1/V14.5.3; also mitigates CRIT-3)
6. 🟠 **HIGH-2** — Enforce pagination server-side (closes CC6.3, ASVS V4.2.1)
7. 🟠 **HIGH-4** — Add `express-rate-limit` (closes ASVS V4.3.1)
8. 🟠 **HIGH-1** — Soft-delete cascade cleanup (closes permanent DoS vector)
9. 🟡 **MED-2** — Restrict SSRF proxy (eliminate SSRF surface)
10. 🟡 **MED-1** — Restrict `/metrics` endpoint (close information disclosure)
11. 🟡 **MED-4** — Sanitize error messages (CWE-209)
12. 🟡 **MED-5** — Add hard delete / purge path (ASVS V8.3.4)
13. 🟢 **MED-6, MED-7, LOW-1–3** — Remaining medium/low (defense-in-depth)

---

## Artifacts

| File | Description |
|------|-------------|
| `Teams/TheGuardians/findings/security-report-2026-12-14-F.html` | Full HTML report with all findings |
| `Teams/TheGuardians/findings/security-backlog-2026-12-14.json` | Machine-readable backlog for TheFixer |
| `Teams/TheGuardians/artifacts/attack-surface-map.md` | Pen-tester attack surface map (11 PEN-IDs) |

---

> ⛔ **Confirmed breach — operator decision required before any merge.**
> Route all theoretical findings to TheFixer backlog: read `Teams/TheFixer/team-leader.md` and follow it exactly.

_TheGuardians · Run: run-20261214-190258 · 2026-12-14_
