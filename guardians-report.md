# TheGuardians — Security & Compliance Report
**Date:** 2026-11-30 | **Grade: F** | **Branch:** `audit/guardians-2026-11-30-be59c0`

---

## ⛔ Grade F — Automatic Failure
**Reason:** Red-team achieved 3 of 4 critical objectives via confirmed live exploits. Compliance pass rate: 18% (2/11 controls). Operator decision required before any merge.

---

## Executive Summary

The dev-crew Source App has **no authentication layer, no access control, no security headers, and no rate limiting**. The red-team confirmed 6 live exploits including complete authentication bypass, state-machine manipulation, and development-cycle bypass. The compliance failure is systemic and architectural.

**Top 3 Risks:**
1. 🔴 **Complete Authentication Bypass (Confirmed Live)** — Every endpoint is publicly accessible with no credentials required
2. 🔴 **State Machine + Business Logic Bypass (Confirmed Live)** — Feature requests approved with zero votes; dev cycles completed with zero work in 2–3 HTTP calls
3. 📉 **18% Compliance Pass Rate** — 9 of 11 OWASP-ASVS/SOC2 controls fail; application cannot pass any compliance audit

---

## Finding Counts

| Severity | Count | Confirmed | Theoretical |
|----------|-------|-----------|-------------|
| Critical | 3 | 3 | 0 |
| High | 9 | 3 | 6 |
| Medium | 12 | 1 | 11 |
| Low | 7 | 0 | 7 |
| **Total** | **31** | **7** | **25** |

---

## Consolidated Findings

### 🔴 CRITICAL (Confirmed Live Exploits)

#### MERGE-C1 — Complete Authentication Bypass
- **Sources:** RED-001, PEN-001, SAST-001, COMP-001, COMP-002, COMP-003
- **Status:** Confirmed (Live Exploit)
- **Description:** All API endpoints return HTTP 200 on unauthenticated GET/POST/PATCH/DELETE. No authentication library in `package.json`. No middleware challenges any request.
- **Remediation (P1 — Blocking):** Add `express-jwt`/`passport`/identity-provider middleware before all routes. Implement RBAC with roles: viewer, reviewer, approver, dispatcher, admin. Add session timeout + logout endpoint.

#### MERGE-C2 — State Machine Bypass: FR Approved with Zero Votes
- **Sources:** RED-002, PEN-002
- **Status:** Confirmed (Live Exploit) — Red-team Objective 1 Achieved
- **Description:** 3-step unauthenticated chain: `POST /api/feature-requests` → `PATCH status=voting` → `POST /force-approve`. AI voting gate bypassed entirely; FR-0001 live in `approved` state with empty votes array.
- **Remediation (P1):** Remove/gate `force-approve` behind auth + admin role. Enforce state transitions server-side with pre-condition validation.

#### MERGE-C3 — Development Cycle Bypass + Bug Auto-Resolution Cascade
- **Sources:** RED-003
- **Status:** Confirmed (Live Exploit) — Red-team Objective 3 Achieved
- **Description:** 2-step chain: `POST /api/cycles` (empty tickets) → `POST /api/cycles/:id/complete`. Cascade auto-resolves linked bugs and creates fabricated learning records. Zero tickets, specs, or development work required.
- **Remediation (P1):** Gate completion behind authentication. Require verified tickets + spec reviews before accepting completion.

---

### 🟠 HIGH

| ID | Title | Status | Sources |
|----|-------|--------|---------|
| MERGE-H1 | Unbounded Pagination / Full Data Dump | **Confirmed** | RED-004, PEN-005, SAST-003 |
| MERGE-H2 | Unauthenticated Record Destruction via Sequential IDs | **Confirmed** | RED-005, PEN-003 |
| MERGE-H3 | Bug Lifecycle Manipulation Without Credentials | **Confirmed** | RED-006 |
| PEN-004 | Intake Webhook Spoofing — No HMAC Verification | Theoretical | PEN-004 |
| PEN-006 | Assessment Re-Trigger Unlimited | Theoretical | PEN-006 |
| COMP-002 | No Role-Based Access Control | Theoretical | COMP-002 |
| COMP-003 | No Session Management | Theoretical | COMP-003 |
| COMP-007 | Required Audit Events Never Emitted | Theoretical | COMP-007 |
| PEN-011 | Mass Cascade Auto-Dispatch Exploit | Theoretical | PEN-011 |

---

### 🟡 MEDIUM

| ID | Title | Status |
|----|-------|--------|
| MERGE-M1 | Prometheus /metrics — Unauthenticated Telemetry Exposure | **Confirmed** |
| SAST-004/COMP-004 | No HTTP Security Headers (Helmet) | Theoretical |
| SAST-007/COMP-005 | No Rate Limiting | Theoretical |
| SAST-005 | Raw err.message in 500 Responses | Theoretical |
| SAST-002 | Intake Routes Skip Enum Validation | Theoretical |
| COMP-006/PEN-015 | No CORS Policy | Theoretical |
| PEN-007 | NeedsClarification Treated as Hard Reject | Theoretical |
| PEN-010 | Dashboard Queue No Pagination | Theoretical |
| PEN-012 | Negative Pagination Parameters | Theoretical |
| COMP-010 | MFA Not Supported | Theoretical |

---

### 🔵 LOW

| ID | Title |
|----|-------|
| SAST-008 | Weak PRNG ($RANDOM + MD5) in CI Branch Name |
| SAST-009 | iframe Defaults to HTTP URL, No sandbox Attribute |
| PEN-014 | Sequential Enumerable Document IDs |
| COMP-008 | No Hard-Delete / Right-to-Erasure Mechanism |
| COMP-011 | State Transition Logs Lack Actor Field |

---

## Compliance Matrix

| Framework | Control | Description | Status |
|-----------|---------|-------------|--------|
| OWASP-ASVS L2 | V2.1/V2.2 | Authentication | ❌ FAIL |
| OWASP-ASVS L2 | V3.2/V3.3 | Session management | ❌ FAIL |
| OWASP-ASVS L2 | V4.1/V4.2 | Access control | ❌ FAIL |
| OWASP-ASVS L2 | V7.1 | Audit events | ⚠️ PARTIAL |
| OWASP-ASVS L2 | V7.2 | Structured logging | ✅ PASS |
| OWASP-ASVS L2 | V14.4 | HTTP security headers | ❌ FAIL |
| OWASP-ASVS L2 | V14.5 | CORS policy | ❌ FAIL |
| SOC2-Type2 | CC6.1 | Logical access controls | ❌ FAIL |
| SOC2-Type2 | CC6.2 | User access registration/removal | ❌ FAIL |
| SOC2-Type2 | CC6.3 | Access restriction by role | ❌ FAIL |
| SOC2-Type2 | CC7.1 | System monitoring | ⚠️ PARTIAL |
| SOC2-Type2 | CC8.1 | Change management audit trail | ✅ PASS |

**Pass Rate: 18% (2/11 controls)**

---

## Red Team Summary

| Chain | Description | Result |
|-------|-------------|--------|
| RED-001 | Authentication bypass (master key) | 🔴 Confirmed Critical |
| RED-002 | State machine bypass — FR approved, zero votes | 🔴 Confirmed Critical (Obj 1) |
| RED-003 | Dev cycle bypass + bug auto-resolution cascade | 🔴 Confirmed Critical (Obj 3) |
| RED-004 | Full data dump via unbounded pagination | 🔴 Confirmed High (Obj 4) |
| RED-005 | Unauthenticated record destruction | 🔴 Confirmed High |
| RED-006 | Bug lifecycle manipulation | 🔴 Confirmed High |
| RED-007 | Metrics + system info disclosure | 🟡 Confirmed Medium |
| Soft-delete bypass | Access soft-deleted items via ID | ✅ Not Exploitable |
| CORS origin reflection | Reflect arbitrary origin | ✅ Not Exploitable |

**Objectives Achieved: 3/4** → Automatic Grade F

---

## Positive Observations

- ✅ Structured JSON logger (no console.log in production)
- ✅ Generic error handler (stack traces server-side only)
- ✅ WorkItem changeHistory (solid SOC2 CC8.1 foundation)
- ✅ Prometheus metrics (domain-significant counters)
- ✅ No hardcoded credentials
- ✅ Soft-delete (correctly returns 404 on soft-deleted items)
- ✅ No dangerous API patterns (no eval, exec, dangerouslySetInnerHTML)
- ✅ CORS origin whitelisting (not reflected)

---

## ⚠️ Process Finding

The pen-tester analyzed `Source/Backend/` but the actual running service is `portal/Backend/` — a separate codebase. PEN-IDs describe vulnerabilities in **non-running code**. The principal vulnerability class (absent authentication) is confirmed in both by the red-team. Future pipeline runs must derive the target path from `docker-compose.test.yml → build.context`.

---

## Prioritised Remediation Roadmap

| Priority | Finding | Effort | Impact |
|----------|---------|--------|--------|
| **P1 — Blocking** | MERGE-C1: Auth middleware + RBAC | Medium sprint | Closes COMP-001–003, V2.x, V3.x, V4.x, CC6.1, CC6.3 |
| **P1 — Blocking** | MERGE-C2/C3: State machine server-side enforcement | Medium | Closes red-team Obj 1 & 3 |
| **P2** | MERGE-H1: Pagination bounds | Low (1 day) | Closes Obj 4; prevents data exfiltration |
| **P2** | SAST-004/COMP-004: Helmet | Low (1 line) | Closes ASVS V14.4 |
| **P2** | COMP-006: CORS allowlist | Low (1 line) | Closes ASVS V14.5 |
| **P2** | COMP-007: Audit event emission | Medium | Closes SOC2 CC7.1, ASVS V7.1 |
| **P2** | MERGE-M1: Restrict /metrics | Low | Stops telemetry leakage |
| **P2** | PEN-004: Intake HMAC verification | Low | Prevents webhook spoofing |
| **P3** | SAST-007: Rate limiting | Low | DoS mitigation |
| **P3** | SAST-005/SAST-002/PEN-006/PEN-007/PEN-011 | Low–Med | Business logic hardening |
| **P4** | SAST-008/SAST-009/PEN-014/COMP-008/COMP-010/COMP-011 | Low | Best-practice / GDPR prep |

---

## Artifacts

| File | Description |
|------|-------------|
| `Teams/TheGuardians/findings/security-report-2026-11-30-F.html` | Full HTML security report |
| `Teams/TheGuardians/findings/security-backlog-2026-11-30.json` | Machine-readable finding backlog |
| `Teams/TheGuardians/artifacts/attack-surface-map.md` | Pen-tester attack surface map |
| `Teams/TheGuardians/learnings/team-leader.md` | Updated team-leader learnings |

---

_TheGuardians · 2026-11-30 · Agents: static-analyzer · compliance-auditor · pen-tester · red-teamer · team-leader_
