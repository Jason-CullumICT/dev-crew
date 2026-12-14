Dashboard run ID mismatch (no active pipeline run was pre-registered) — results written directly to artifacts. Here is the full Red Team report:

---

## 🔴 Red Team Report — dev-crew Portal Backend

**Date:** 2026-12-14 | **Target:** `http://localhost:3001` (portal backend, `docker-compose.test.yml`) | **Model:** claude-sonnet-4-6

---

### ⚠️ Critical Context: Target Mismatch

The pen-tester's Attack Surface Map analyzed **`Source/Backend/`**, but the actual ephemeral test target running in Docker is the **portal backend** (`portal/` directory). The vulnerability classes identified by the pen-tester (no auth, no pagination cap, state machine bypass, soft-delete blocker DoS) all apply to the portal and were dynamically confirmed.

---

### Objectives: 4/4 Achieved

| Objective | Status | Chain |
|-----------|--------|-------|
| Bypass work item state machine | ✅ **Achieved** | RED-003, RED-005 |
| Access/modify soft-deleted item via ID ref | ✅ **Achieved** | RED-007 |
| Malformed verdict bypasses routing | ✅ **Achieved** | RED-004 (stored XSS) |
| Enumerate all items without pagination | ✅ **Achieved** | RED-006 |

---

### Confirmed Breaches (7)

| ID | Severity | Finding | Evidence |
|----|----------|---------|----------|
| **RED-001** | Critical | Complete auth bypass — zero auth middleware exists | All endpoints return 200 with no credentials |
| **RED-002** | Critical | Unauthenticated data injection via FR and bug creation | FR-0001, BUG-0001 created with no token |
| **RED-003** | Critical | Feature request state machine bypassed: `potential→voting→approved` | PATCH status + force-approve, 0 votes, 0 auth |
| **RED-004** | Critical | Stored XSS + fake dispatch injection via `actions_url` | `javascript:alert(document.cookie)` stored in DB |
| **RED-005** | Critical | Bug state machine bypassed: `reported→closed` without credentials | Triage+PATCH+resolve+close chain confirmed |
| **RED-006** | High | `limit` parameter completely ignored — full dataset always returned | limit=1 returns 21 items same as limit=999999 |
| **RED-007** | High | Soft-deleted blocker permanently blocks dependent item | FR-0024 stuck blocked by deleted FR-0025, no recovery |
| **RED-008** | Medium | Prometheus metrics unauthenticated — full request intelligence | `/metrics` returns all route/status/transition history |
| **RED-009** | Medium | Orchestrator SSRF proxy surface (latent) | `/api/orchestrator/*` unauthenticated proxy to localhost:8080 |

### Dead Ends (Not Exploitable)
- Prototype pollution: `__proto__` JSON fields accepted but SQLite strips prototype chains — no server-side effect
- Race conditions: SQLite serialises writes — double state-transition not achievable
- ReDoS on search: uses `String.includes()` not `RegExp(q)` — safe

### Top Recommended Fixes (Priority Order)
1. **Global auth middleware** — apply before all `/api/*` routes; require admin role for all state-transition endpoints
2. **State machine enforcement** — PATCH must not accept `status` as a free-form field; transitions only via dedicated action endpoints with server-side state graph validation
3. **URL validation on `actions_url`** — reject any protocol not `https:` and allowlist GitHub domains
4. **Pagination enforcement** — apply SQL `LIMIT`/`OFFSET` server-side; return pagination envelope
5. **Soft-delete cascade** — remove dependency references when a blocker is deleted
