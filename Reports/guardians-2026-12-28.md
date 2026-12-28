# TheGuardians — Security & Compliance Report

**Run ID:** `run-20261228-110816`  
**Date:** 2026-12-28  
**Grade:** 🟠 **D**  
**Project:** dev-crew Source App

---

## Grade: D

| Metric | Value |
|--------|-------|
| Critical findings | **2** (Theoretical) |
| High findings | **6** (Theoretical) |
| Medium findings | **11** (Theoretical) |
| Low findings | **3** (Theoretical) |
| **Total** | **22** |
| Compliance pass rate | **20%** (1/19 applicable controls) |
| Confirmed red-team breaches | **0** (services offline — Phase 2 not executed) |

**Grade Rationale:** 2 Critical (Theoretical) + 6 High + 20% compliance rate.
- Grade C requires ≤1 Critical — not met (2 Critical).
- Grade D = ≤2 Critical — ✅ met.
- Grade F requires confirmed red-team breach — services were offline, no exploitation confirmed.

---

## Executive Risk Statement

The application has zero authentication on every API endpoint and no HMAC verification on intake webhooks — any network-reachable actor can read all work items, trigger state-machine transitions, approve and dispatch arbitrary items, and forge Zendesk webhook events without credentials. Combined with a compliance pass rate of 20%, the application is not production-ready. No red-team breach was confirmed in this run because target services were offline; the theoretical exploit chains mapped by the pen-tester are high-confidence and expected to succeed on the first live run.

---

## Top 3 Risks

1. **F-001 — No Authentication on Any API Endpoint (Critical)** — Complete absence of auth middleware. Root cause enabling all exploit chains.
2. **F-002 — Intake Webhooks Accept Unauthenticated POSTs — No HMAC Verification (Critical)** — Forged webhook injection, mass-creation, combined fast-track auto-approval.
3. **F-003 — Fast-Track Override Bypasses Entire Assessment Pod (High)** — Any caller can instant-approve any item with zero oversight via `overrideRoute: "fast-track"`.

---

## Phase 2: Red Team

**Status: Not executed — services unavailable**

Backend at `http://localhost:3001` returned `connection refused`. The red-teamer is a dynamic-only agent and correctly aborted. All findings remain Theoretical.

To unblock Phase 2:
```bash
docker compose -f docker-compose.test.yml up -d
curl -sf http://localhost:3001/   # Backend
curl -sf http://localhost:5173/   # Frontend
# Then re-dispatch red-teamer
```

---

## Consolidated Findings

### Critical (2)

| ID | Title | Sources | Remediation Effort |
|----|-------|---------|-------------------|
| F-001 | No Authentication on Any API Endpoint | PEN-001 · SAST-001 · COMP-001 | 1–2 days |
| F-002 | Intake Webhooks — No HMAC/Secret Verification | PEN-002 · COMP-006 | 2 hours |

### High (6)

| ID | Title | Sources | Remediation Effort |
|----|-------|---------|-------------------|
| F-003 | Fast-Track Override Bypasses Assessment Pod | PEN-003 | 1 day (after F-001) |
| F-004 | No Authorization / RBAC Layer | COMP-002 | 1 day (after F-001) |
| F-005 | Required Audit Events Absent — No Actor Identity | COMP-003 | 1 day (after F-001) |
| F-006 | Unbounded Pagination `limit` — Full Data Dump / DoS | PEN-004 · SAST-004 · COMP-005 | 1 hour |
| F-007 | Intake Endpoints Accept Unvalidated Enum Values | PEN-005 · SAST-003 | 30 minutes |
| F-008 | Soft-Deleted Blocker Causes Permanent Dispatch Block | PEN-006 | 2 hours |

### Medium (11)

| ID | Title | Sources |
|----|-------|---------|
| F-009 | Error Messages Leak Internal State Machine Details | SAST-002 · PEN-015 |
| F-010 | Unauthenticated Prometheus `/metrics` Endpoint | PEN-010 · SAST-005 · COMP-010 |
| F-011 | Missing HTTP Security Headers — No helmet, No CORS | SAST-006 · COMP-004 |
| F-012 | Sequential Predictable DocId Leaks Corpus Size | PEN-007 |
| F-013 | Negative `page` Parameter Exposes Tail of Dataset | PEN-008 |
| F-014 | No Input Length Limits — Memory Exhaustion DoS | PEN-009 |
| F-015 | Repeated `/assess` Calls Accumulate Unbounded Records | PEN-011 |
| F-016 | Post-Approval PATCH Manipulates Team Assignment | PEN-012 |
| F-017 | Cascade Auto-Dispatch Triggered by Reject Bypasses Gate | PEN-013 |
| F-018 | No TLS/HTTPS Enforcement at App Layer | COMP-007 |
| F-019 | No GDPR Hard Delete / Right to Erasure | COMP-008 |

### Low (3)

| ID | Title | Sources |
|----|-------|---------|
| F-020 | iframe src from Env Var Without URL Validation | SAST-007 |
| F-021 | NeedsClarification Verdict Maps to Permanent Reject | PEN-014 |
| F-022 | Stack Traces Written to Logs Without Classification | COMP-009 |

---

## Compliance Matrix Summary

| Framework | ✅ Pass | ⚠️ Partial | ❌ Fail | N/A |
|-----------|---------|------------|--------|-----|
| OWASP-ASVS L2 | 1 | 0 | 7 | 1 |
| SOC2-Type2 | 0 | 2 | 3 | 0 |
| GDPR | 0 | 0 | 3 | 0 |
| ISO27001 | 0 | 1 | 4 | 0 |
| **Total** | **1** | **3** | **17** | **1** |

**Only pass:** OWASP V7.4.1 — generic "Internal server error" returned to clients (errorHandler.ts). Note: 7 route-level catches in workflow.ts bypass this — see F-009.

---

## Priority Remediation Roadmap

| Priority | Finding | Effort | Blocks |
|----------|---------|--------|--------|
| P1 | F-001 — Add Authentication | 1–2 days | F-003, F-004, F-005 |
| P1 | F-002 — HMAC on webhooks | 2 hrs | Independent |
| P1 | F-006 — Cap pagination `limit` | 1 hr | Independent |
| P1 | F-007 — Enum validation in intake | 30 min | Independent |
| P2 | F-003 — RBAC on fast-track | 1 day | Needs F-001 |
| P2 | F-004 — RBAC layer | 1 day | Needs F-001 |
| P2 | F-005 — Audit event logging | 1 day | Needs F-001 |
| P2 | F-008 — Fix soft-deleted blocker logic | 2 hrs | Independent |
| P2 | F-011 — Add helmet + CORS | 30 min | Independent |
| P3 | F-009 — Sanitize 500 error messages | 1 hr | Independent |
| P3 | F-010 — Auth on /metrics | 1 hr | Independent |
| P3 | F-013 — Validate `page` parameter | 30 min | Independent |
| P3 | F-014 — Input length limits | 1 hr | Independent |
| P3 | F-016 — Gate PATCH by status | 2 hrs | Independent |
| P3 | F-019 — GDPR hard delete endpoint | 2 hrs | Needs F-004 |
| P4 | F-012, F-015, F-017, F-018, F-020, F-021, F-022 | Various | — |

---

## Output Artifacts

| Artifact | Path |
|----------|------|
| HTML Report | `Teams/TheGuardians/findings/security-report-2026-12-28-D.html` |
| Security Backlog (JSON) | `Teams/TheGuardians/findings/security-backlog-2026-12-28.json` |
| Attack Surface Map | `Teams/TheGuardians/artifacts/attack-surface-map.md` |
| Compliance Audit Detail | `Teams/TheGuardians/findings/compliance-audit-2026-12-28.md` |

---

## Next Steps

Theoretical findings → route to **TheFixer** backlog.  
Read `Teams/TheFixer/team-leader.md` and follow it exactly.

Phase 2 (red-team) is blocked pending a live ephemeral environment. Spin up `docker-compose.test.yml` and re-dispatch the red-teamer when available. If Phase 2 confirms any exploit chain, the grade will automatically escalate to **F**.

---

_Generated by TheGuardians · `run-20261228-110816`_
