# Attack Surface Map — dev-crew Source App

**Agent:** `pen_tester`  
**Date:** 2026-11-30  
**Scope:** White-box static analysis of `Source/Backend/` and `Source/Frontend/`  
**Tech Stack:** Node.js / Express (backend), React / Vite (frontend), in-memory store (no DB)  
**OWASP Focus:** A01 (Broken Access Control), A03 (Injection), A07 (Auth Failures), A08 (Integrity Failures)

---

## Executive Summary

The application has **no authentication or authorization layer** on any API endpoint. Every workflow action — including approving, dispatching, and fast-tracking work items — is reachable by any unauthenticated HTTP client. Combined with an unprotected intake webhook, missing pagination caps, and a business logic flaw in the assessment verdict pipeline, this application presents a broad attack surface that the red-teamer should fully exercise.

---

## Critical Findings

### PEN-001: Complete Absence of Authentication on All API Endpoints
- **Severity:** Critical
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/app.ts` (lines 11–45)
- **Vulnerability Description:** The Express application mounts no authentication middleware at any level. There are no JWT checks, no session validation, no API-key requirements, and no RBAC guards. Every route under `/api/work-items`, `/api/dashboard`, `/api/intake`, and `/metrics` is publicly reachable without credentials. CLAUDE.md lists `admin@example.com / admin123` as login credentials, but no code enforces this — there is no login route, no token issuance, and no request verification logic anywhere in the codebase.
- **Potential Exploit Path:**
  1. Send any HTTP request to any endpoint (e.g., `GET http://localhost:3001/api/work-items`).
  2. The request is processed immediately with no auth challenge — Express `app.use(express.json())` is the only middleware before route handlers.
  3. Full read/write access to all work items, all state transitions, and all dashboard data is returned.
- **Red Team Handoff Notes:** Confirm by running `curl -s http://localhost:3001/api/work-items` without any `Authorization` header. Expected vulnerable outcome: 200 OK with paginated data. Also confirm write access: `curl -s -X POST http://localhost:3001/api/work-items -H "Content-Type: application/json" -d '{"title":"PENTEST","description":"pentest item created","type":"bug","priority":"low","source":"manual"}'` — expected 201 Created with no auth required.

---

### PEN-002: Unauthenticated Fast-Track Override — Assessment Pod Bypass
- **Severity:** Critical
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 39–64), `Source/Backend/src/services/router.ts` (lines 66–88)
- **Vulnerability Description:** `POST /api/work-items/:id/route` accepts an optional `overrideRoute` body parameter. When set to `"fast-track"`, `classifyRoute()` bypasses all routing logic and immediately transitions the item directly to `Approved` status, completely skipping the assessment pod (requirements review, domain expert review, work-definer review, pod-lead verdict). No authentication, no role check, no privilege required to invoke this override. Any caller can fast-track any `backlog`-status item to `Approved`, then immediately dispatch it.
- **Potential Exploit Path:**
  1. Create a work item (or identify an existing `backlog` item ID).
  2. POST `{"overrideRoute": "fast-track"}` to `/api/work-items/:id/route`.
  3. Item transitions directly to `Approved` without assessment.
  4. Immediately dispatch with `POST /api/work-items/:id/dispatch`.
  5. Work item is `in-progress` having bypassed all quality gates.
- **Red Team Handoff Notes:**
  - Create item: `curl -s -X POST http://localhost:3001/api/work-items -H "Content-Type: application/json" -d '{"title":"Injected feature","description":"bypassing assessment pod via override","type":"feature","priority":"critical","source":"manual"}'` — capture `id` from response.
  - Fast-track: `curl -s -X POST http://localhost:3001/api/work-items/{id}/route -H "Content-Type: application/json" -d '{"overrideRoute":"fast-track"}'`
  - Dispatch: `curl -s -X POST http://localhost:3001/api/work-items/{id}/dispatch -H "Content-Type: application/json" -d '{"team":"TheATeam"}'`
  - Objective: Confirm item reaches `in-progress` without any `assessments` array entries — confirming the pod was completely bypassed.

---

## High Findings

### PEN-003: Unauthenticated Manual Approve — State Machine Arbitrary Transition
- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 94–142)
- **Vulnerability Description:** `POST /api/work-items/:id/approve` requires no authentication and uses `isValidTransition(item.status, Approved)` as its sole guard. Per `VALID_STATUS_TRANSITIONS`, the transitions `proposed → approved`, `reviewing → approved`, and `routing → approved` are all valid. This means any item that has been routed (is in `proposed` or `reviewing`) can be manually approved by an unauthenticated caller, skipping the entire assessment verdict. The `reason` field in the body is optional, so a minimal payload suffices.
- **Potential Exploit Path:**
  1. Create a work item and route it normally (item moves to `proposed`).
  2. Without waiting for assessment, POST to `/:id/approve` with any body or empty body `{}`.
  3. Item transitions to `Approved` with a `changeHistory` entry sourced from `manual-override`.
  4. Item can then be dispatched immediately.
- **Red Team Handoff Notes:** `curl -s -X POST http://localhost:3001/api/work-items/{id}/approve -H "Content-Type: application/json" -d '{}'` — confirm 200 OK and status=`approved` in response. Try from `proposed`, `reviewing`, and `routing` states to map all bypass paths.

---

### PEN-004: Intake Webhook — No Authentication or Signature Verification
- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/intake.ts` (lines 11–54)
- **Vulnerability Description:** `POST /api/intake/zendesk` and `POST /api/intake/automated` are open endpoints with no HMAC signature verification, no shared secret check, and no authentication. The only validation is the presence of `title` and `description` fields. No `type` or `priority` validation is performed — invalid enum values in those fields are silently accepted and stored (the route uses defaults if the fields are absent, but does not validate them if present). This allows any external actor to inject fabricated work items into the system masquerading as Zendesk or automated events.
- **Potential Exploit Path:**
  1. POST to `http://localhost:3001/api/intake/zendesk` with `{"title":"FAKE","description":"Injected via unauthenticated webhook","type":"feature","priority":"critical"}`.
  2. Item is created with `source: "zendesk"` and `type: "feature"` (overriding the default `bug`), `priority: "critical"` (overriding default `medium`).
  3. Fabricated critical-priority feature is now in the system as if it arrived from Zendesk.
- **Red Team Handoff Notes:**
  - Try injecting with an invalid `type` value: `{"title":"T","description":"D","type":"__INJECTED__"}` — confirm whether the item is created with the invalid type stored or rejected.
  - Try injecting with an invalid `priority` value: `{"title":"T","description":"D","priority":"SUPER_CRITICAL"}` — same check.
  - Objective: confirm items can be fabricated as Zendesk origin without any secret/signature.

---

### PEN-005: Unbounded Pagination — Full Data Dump via `limit` Parameter
- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workItems.ts` (lines 60–75), `Source/Backend/src/store/workItemStore.ts` (lines 29–64)
- **Vulnerability Description:** `GET /api/work-items` accepts `page` and `limit` as query parameters. The `limit` parameter is passed directly to `parseInt` and then to `result.slice(offset, offset + limit)` with no upper-bound cap. An attacker can request `?limit=999999999` to retrieve the entire in-memory work-item store in a single response. Combined with PEN-001 (no auth), this enables complete, unauthenticated data exfiltration in one request.
- **Potential Exploit Path:**
  1. `GET /api/work-items?limit=999999999` — returns all non-deleted work items.
  2. `GET /api/dashboard/queue` — returns all items grouped by status (no pagination whatsoever).
  3. `GET /api/dashboard/activity?limit=999999999` — returns entire change history for all items.
- **Red Team Handoff Notes:**
  - `curl -s "http://localhost:3001/api/work-items?limit=999999999"` — verify `total` in response matches all items and `data` array contains all of them.
  - Also verify `GET /api/dashboard/queue` returns ALL items with no pagination at all.
  - Negative limit: `?limit=-1` — JavaScript `slice(0, -1)` returns all items except the last. Verify this behavior.
  - Zero limit: `?limit=0` — `totalPages` will be `NaN` due to division by zero in `Math.ceil(total/0)`. Verify server returns `{"totalPages": null}` or similar malformed response.

---

### PEN-006: Assessment Re-Triggering — Unbounded Assessment Record Accumulation
- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 67–91), `Source/Backend/src/services/assessment.ts` (lines 207–213)
- **Vulnerability Description:** `POST /api/work-items/:id/assess` can be called repeatedly on any item in `reviewing` status. Each invocation appends 4 new `AssessmentRecord` objects to `item.assessments` (reviewer, domain-expert, work-definer, pod-lead). There is no limit on how many times assessment can be triggered, no idempotency guard, and no deduplication. An attacker can call this endpoint thousands of times on a single item to inflate its `assessments` array to arbitrary size, potentially causing memory exhaustion or oversized API responses.
- **Potential Exploit Path:**
  1. Create a work item, route it to `proposed`.
  2. Call `POST /:id/assess` once — item moves to `reviewing` or `rejected`.
  3. If the item goes to `reviewing`, it stays eligible for re-assessment.
  4. Loop: `for i in {1..10000}; do curl -s -X POST http://localhost:3001/api/work-items/{id}/assess; done`
  5. Each iteration appends 4 assessments; a `GET /:id` response grows proportionally.
- **Red Team Handoff Notes:** Trigger assess once to reach `reviewing` state, then call assess 100 more times. Verify `assessments.length` in the response equals `4 * (iterations + 1)`. Measure response size growth to confirm unbounded accumulation.

---

## Medium Findings

### PEN-007: Business Logic — NeedsClarification Verdict Treated as Hard Reject
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/services/assessment.ts` (lines 162–172)
- **Vulnerability Description:** In `runAssessmentPod`, the final status determination is binary: only `AssessmentVerdict.Approve` maps to `Approved`; every other verdict (including `NeedsClarification`) maps to `Rejected`. The domain-expert assessor returns `NeedsClarification` when `complexity` is not set. This means any work item without a `complexity` field is permanently rejected rather than sent back for clarification — even if it otherwise has complete requirements. Items rejected this way cannot be re-assessed (rejected items can only transition to `backlog`, not back into `reviewing`). This creates a silent data loss path: valid work items are permanently discarded when they should be iterable.
- **Potential Exploit Path:**
  1. Create a work item without `complexity` set (omit the field — it is optional in `CreateWorkItemRequest`).
  2. Route it (`proposed`), then assess it.
  3. `assessAsDomainExpert` returns `NeedsClarification` → `podLeadAssessment.verdict = NeedsClarification` → `targetStatus = Rejected`.
  4. Item is rejected for a correctable gap, with no path back without manual override.
  5. An attacker who wants to suppress legitimate work items can create many without complexity, triggering an assessment that will always reject them.
- **Red Team Handoff Notes:** Create item without complexity, route, assess. Confirm `status = "rejected"` and `assessments` shows `NeedsClarification` from domain-expert with final verdict `Reject` from pod-lead. Also check that the item cannot be re-assessed after rejection without first manually transitioning to backlog.

---

### PEN-008: Invalid `overrideRoute` Value Corrupts Work Item Route Field
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/services/router.ts` (lines 66–88), `Source/Backend/src/routes/workflow.ts` (line 57)
- **Vulnerability Description:** `classifyRoute()` accepts `overrideRoute?: WorkItemRoute` but no runtime validation is performed. If an arbitrary string (e.g., `"INJECTED_ROUTE"`) is passed as `overrideRoute`, the TypeScript type is bypassed at runtime, and the item's `route` field is stored with the arbitrary string value. The only branching occurs on `overrideRoute === WorkItemRoute.FastTrack` (line 71 in router.ts) — any other value takes the `else` branch and returns `targetStatus: Proposed`. The result is a work item with `route: "INJECTED_ROUTE"` stored in memory, violating the `WorkItemRoute` enum contract.
- **Potential Exploit Path:**
  1. `POST /api/work-items/:id/route` with body `{"overrideRoute": "ARBITRARY_STRING"}`.
  2. Item transitions to `proposed` with `route: "ARBITRARY_STRING"` stored.
  3. `GET /api/work-items/:id` returns the item with the corrupted route value.
  4. Any downstream code that switches on `item.route` using `WorkItemRoute` enum values will have unexpected behavior with the corrupted item.
- **Red Team Handoff Notes:** `curl -s -X POST http://localhost:3001/api/work-items/{id}/route -H "Content-Type: application/json" -d '{"overrideRoute":"HACKED"}'` — confirm the response includes `"route": "HACKED"`. Verify subsequent `GET /:id` returns the corrupted value persisted in memory.

---

### PEN-009: Prometheus Metrics Endpoint Exposed Without Authentication
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/app.ts` (lines 34–37)
- **Vulnerability Description:** `GET /metrics` returns Prometheus-format application metrics including counters for `items_created`, `items_dispatched`, `items_assessed`, `dispatch_gating_events`, `cycle_detection_events`, and `dependency_operations`. No authentication is required. This exposes internal throughput metrics, team dispatch patterns, cycle detection events, and dependency activity — all without credentials. Beyond information disclosure, an attacker can use this endpoint to gauge system activity and infer the state of work without enumerating work items directly.
- **Potential Exploit Path:**
  1. `GET http://localhost:3001/metrics` — full Prometheus text output returned.
  2. Parse `workflow_items_dispatched_total{team="TheATeam"}` and `workflow_items_dispatched_total{team="TheFixer"}` to understand current activity.
  3. Use `workflow_cycle_detection_events_total{detected="true"}` to understand dependency manipulation attempts.
- **Red Team Handoff Notes:** `curl -s http://localhost:3001/metrics` — confirm full metrics output with no auth. Note all label dimensions exposed.

---

### PEN-010: Dashboard Queue Returns Full Item Data Without Pagination
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/dashboard.ts` (lines 26–30), `Source/Backend/src/services/dashboard.ts` (lines 57–76)
- **Vulnerability Description:** `GET /api/dashboard/queue` calls `getQueue()`, which loads ALL non-deleted work items from the store (`getAllItems()`), groups them by status, and returns every item in full detail (including `changeHistory`, `assessments`, `blockedBy`, `blocks`). There is no pagination, no field filtering, and no authentication. As the system grows, a single unauthenticated request to this endpoint dumps the full state of every active work item in the system.
- **Potential Exploit Path:**
  1. `GET http://localhost:3001/api/dashboard/queue` — returns all items grouped by status with full details.
  2. Response grows linearly with item count with no bound.
- **Red Team Handoff Notes:** Seed the system with 100+ work items, then call `GET /api/dashboard/queue` and measure the response size. Confirm all 100+ items are present in full detail.

---

### PEN-011: Mass Cascade Auto-Dispatch Business Logic Abuse
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 193–208), `Source/Backend/src/services/dependency.ts` (lines 251–315)
- **Vulnerability Description:** When an item is rejected, the reject handler calls `onItemResolved(id)`. This function iterates over `resolvedItem.blocks[]` and auto-dispatches any item that is in `Approved` status and now has no unresolved blockers. An attacker can stage many items in `Approved` status (via PEN-002 or PEN-003), set all of them as blocked by a single "pivot" item, then reject that pivot item. This triggers a cascade that auto-dispatches all staged items simultaneously — bypassing the normal one-at-a-time dispatch flow and overwhelming the team assignment system.
- **Potential Exploit Path:**
  1. Create N items (e.g., N=50) and fast-track-approve all of them (PEN-002).
  2. Create a "pivot" item. Add each of the N items as blocked by the pivot item.
  3. Route the pivot item to `proposed`, then reject it.
  4. `onItemResolved` fires for the pivot: all N items are now auto-dispatched simultaneously.
  5. Each dispatched item gets an `assignedTeam` from `assignTeam()` with no rate limiting.
- **Red Team Handoff Notes:** Automate creating 10 items, fast-tracking them to approved, adding dependencies on a pivot, then rejecting the pivot. Verify the rejection response's subsequent `GET /api/dashboard/queue` shows all 10 items as `in-progress` with `assignedTeam` set.

---

### PEN-012: Negative and Zero Pagination Parameters — Unintended Data Access
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workItems.ts` (lines 68–74), `Source/Backend/src/store/workItemStore.ts` (lines 56–63)
- **Vulnerability Description:** `page` and `limit` query parameters are parsed with `parseInt` but not validated for positive-integer constraints. Specific edge cases:
  - `?page=0`: computes `offset = (0-1) * limit = -limit`. JavaScript's `Array.prototype.slice(-n)` returns the last `n` elements, so this returns the last page of results rather than an error.
  - `?limit=0`: `Math.ceil(total / 0) = Infinity` → `Math.max(1, Infinity) = Infinity`. Response contains `{"totalPages": Infinity}` — a non-JSON-serializable value that becomes `null` in JSON.stringify, returning a malformed response.
  - `?limit=-1`: `result.slice(0, total - 1)` returns all items except the last one, effectively a nearly-full dump when combined with `page=1`.
- **Potential Exploit Path:**
  1. `GET /api/work-items?page=0` — returns last-page results unexpectedly.
  2. `GET /api/work-items?limit=0` — returns `{"totalPages": null}` malformed JSON.
  3. `GET /api/work-items?limit=-1` — returns nearly all items.
- **Red Team Handoff Notes:** Test each edge case and confirm the response anomalies. For `limit=0`, check if `totalPages` is serialized as `null` in the JSON response.

---

## Low Findings

### PEN-013: Search Endpoint Referenced by Frontend but Not Registered in Backend
- **Severity:** Low
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Frontend/src/api/client.ts` (lines 101–104), `Source/Backend/src/app.ts` (entire file)
- **Vulnerability Description:** The frontend API client calls `GET /api/search?q=...` via `searchItems()` (used by the DependencyPicker typeahead). However, no `/api/search` route is registered in `app.ts`. The request will reach Express's end-of-middleware and return a 404 (or be handled by `errorHandler`). The DependencyPicker component is silently broken. While this is not directly a security issue, it represents an undocumented missing route — if this endpoint were ever added without security review, it could introduce a search injection vector.
- **Potential Exploit Path:** `GET http://localhost:3001/api/search?q=test` — expected to return 404 or fall through to error handler.
- **Red Team Handoff Notes:** Confirm the endpoint is not registered. Attempt `GET /api/search?q=*&limit=99999` to see if any wildcard matching or partial route is in place.

---

### PEN-014: Sequential, Enumerable Document IDs (WI-001, WI-002, …)
- **Severity:** Low
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/utils/id.ts` (lines 9–13)
- **Vulnerability Description:** `generateDocId()` produces sequential human-readable IDs (`WI-001`, `WI-002`, …) using a module-level counter. Combined with PEN-001 (no auth), these predictable IDs allow an attacker to enumerate all work items without needing the UUID-based `id` field. The `docId` is included in all API responses and log messages.
- **Potential Exploit Path:** Counter knowledge allows brute-forcing `WI-001` through `WI-NNN` via dashboard/queue or list endpoints to infer total item count.
- **Red Team Handoff Notes:** Note the `docId` range from list responses and confirm gap analysis reveals all items created.

---

### PEN-015: No CORS Policy Configured
- **Severity:** Low
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/app.ts` (lines 11–45)
- **Vulnerability Description:** No CORS middleware is configured. Express's default behavior allows cross-origin simple requests (GET/POST with standard content types). A malicious website could make credentialed fetch calls from a victim's browser to `http://localhost:3001` if the app were accessed via a browser with network access to the backend.
- **Potential Exploit Path:** Craft an HTML page with JavaScript fetching `http://localhost:3001/api/work-items` and exfiltrating results. Effective only in browser-based attack scenarios.
- **Red Team Handoff Notes:** Send a cross-origin preflight: `curl -H "Origin: http://evil.example.com" -H "Access-Control-Request-Method: POST" -X OPTIONS http://localhost:3001/api/work-items` — observe whether `Access-Control-Allow-Origin: *` is returned.

---

## Attack Chain Summary

| Chain ID | Steps | Objective from security.config.yml |
|----------|-------|--------------------------------------|
| **AC-01** | PEN-001 → PEN-002 | Bypass work item state machine, skip assessment, reach invalid/fast-tracked status |
| **AC-02** | PEN-001 → PEN-003 | Manually approve without assessment from `proposed` state |
| **AC-03** | PEN-001 → PEN-002 → PEN-011 | Fast-track many items, cascade mass auto-dispatch via blocker rejection |
| **AC-04** | PEN-001 → PEN-005 | Enumerate all work items without pagination limit enforcement |
| **AC-05** | PEN-001 → PEN-004 | Inject fake work items via unauthenticated intake webhook |
| **AC-06** | PEN-001 → PEN-002 → PEN-008 | Store invalid `route` enum value via fast-track override with invalid string |

---

## Red Team Objectives Cross-Reference

| Objective (from security.config.yml) | Mapped Finding(s) |
|---------------------------------------|-------------------|
| Bypass work item state machine to reach invalid status | PEN-002 (fast-track override), PEN-003 (manual approve), PEN-008 (corrupt route value) |
| Access or modify a soft-deleted work item via direct ID reference | Not exploitable via public routes — `findById` and `updateWorkItem` both filter deleted items. Recommend dynamic verification to confirm. |
| Submit a malformed assessment verdict that bypasses routing logic | PEN-007 (NeedsClarification treated as Reject), PEN-006 (re-trigger assess loop) |
| Enumerate all work items without pagination limit enforcement | PEN-005 (unbounded limit), PEN-010 (dashboard queue no pagination) |

---

*All findings are theoretical. Status: Requires Dynamic Verification by red-teamer.*

---

## Red Team Results

**Red Teamer:** `red_teamer`  
**Date:** 2026-11-30  
**Target:** `portal/Backend` running at `http://localhost:3001` (via `docker-compose.test.yml`)  
**Chains Attempted:** 7  
**Objectives Achieved:** 3 / 4  
**Confirmed Breaches:** 6

> ⚠️ **Critical Process Finding:** The pen-tester analyzed `Source/Backend/` but the actual running service is `portal/Backend/` — an entirely different Express application with different routes, a SQLite database, and different domain models. The pen-tester's attack surface map (PEN-001 through PEN-015) described theoretical vulnerabilities in code that is **not running** in the test environment. All red-team exploit chains below target the actual live service. The principal vulnerability class (complete absence of authentication) is confirmed in both codebases.

---

### RED-001: Complete Authentication Bypass — Full Unauthenticated API Access
- **Severity:** Critical
- **Objective Achieved:** Yes (prerequisite for all other chains)
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `http://localhost:3001/api/*`
- **Based On:** PEN-001 (confirmed in actual target `portal/Backend`)
- **Exploit Scenario:**
  1. `GET http://localhost:3001/api/feature-requests` — returns 200 OK with full dataset, no `Authorization` header required.
  2. `POST http://localhost:3001/api/feature-requests` with arbitrary JSON body — creates a record and returns 201. No credentials checked.
  3. `DELETE http://localhost:3001/api/feature-requests/FR-0013` — permanently deletes record, returns 204. No credentials checked.
  4. All 9 route families (`/api/feature-requests`, `/api/bugs`, `/api/cycles`, `/api/learnings`, `/api/features`, `/api/pipeline-runs`, `/api/search`, `/api/team-dispatches`, `/api/dashboard/summary`) return 200 on unauthenticated GET. Write operations (POST, PATCH, DELETE) also succeed without credentials.
  5. **Evidence:** Created FR-0001 (`RED-TEAM: Auth Bypass Proof`) and BUG-0001 (`RED-TEAM: Bug Injection`) with no authentication headers. Both returned 201.
- **Recommendation:** Implement JWT or session-based authentication middleware applied globally before all route handlers. All write operations and sensitive reads must require a valid, server-verified token.

---

### RED-002: State Machine Bypass — Feature Request Approved with Zero Votes and Zero Credentials
- **Severity:** Critical
- **Objective Achieved:** Yes — "Bypass work item state machine to reach an invalid status"
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `http://localhost:3001/api/feature-requests/:id` → `/force-approve`
- **Based On:** PEN-002 (force-approve override pattern, confirmed in portal target)
- **Exploit Scenario:**
  1. `POST /api/feature-requests` → creates FR-0001 with `status: "potential"`, `votes: []`. No auth.
  2. `PATCH /api/feature-requests/FR-0001` with `{"status":"voting"}` → transitions to voting. No auth, no agent vote triggered.
  3. `POST /api/feature-requests/FR-0001/force-approve` → transitions to `status: "approved"`, `human_approval_approved_at: "2026-11-30T13:20:45.645Z"`. **Zero votes cast.** No auth.
  4. Final state: `FR-0001.status = "approved"`, `FR-0001.votes = []`. The AI voting pipeline (which is the system's primary quality gate) was completely bypassed.
  5. **Evidence:** `GET /api/feature-requests/FR-0001` confirms `status=approved`, `votes=[]`, `approved_at` set.
- **Recommendation:** Authentication required on all state-transition endpoints. Force-approve must require an elevated privilege role (e.g., admin token). The `voting` status transition via PATCH should be restricted to system-internal calls only, not arbitrary clients.

---

### RED-003: Development Cycle State Machine Bypass — Cycle Completed Without Any Work
- **Severity:** Critical
- **Objective Achieved:** Yes — "Submit a malformed assessment verdict that bypasses routing logic"
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `http://localhost:3001/api/cycles/:id/complete`
- **Based On:** Novel finding (not in pen-tester's map)
- **Exploit Scenario:**
  1. `POST /api/cycles` with `{"work_item_id":"BUG-0001","work_item_type":"bug","..."}` → creates CYCLE-0001 with `status: "spec_changes"`, `tickets: []`, `pipeline_run_id: "RUN-0001"`. No auth.
  2. Immediately `POST /api/cycles/CYCLE-0001/complete` → cycle transitions to `status: "complete"`, `completed_at` set. No tickets created, no specs written, no development performed.
  3. **Cascade effect:** Completing the cycle auto-resolved the linked work item — BUG-0001 `status` changed from `"triaged"` to `"resolved"` without any in-development phase.
  4. A `LRN-0001` learning record was auto-created: `"Successfully completed development cycle for RED-TEAM: Bug Injection."` — the system recorded a successful resolution of a fraudulently injected bug.
  5. **Evidence:** `GET /api/cycles/CYCLE-0001` → `status=complete`. `GET /api/bugs/BUG-0001` → `status=resolved`.
- **Recommendation:** The `/complete` endpoint must enforce that all required tickets are closed and a pipeline run has succeeded. Bug/FR resolution must only be triggered by verified pipeline completion, not arbitrary API calls. Authentication required.

---

### RED-004: Unbounded Data Exfiltration — Full Dataset Dump Without Pagination Enforcement
- **Severity:** High
- **Objective Achieved:** Yes — "Enumerate all work items without pagination limit enforcement"
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `http://localhost:3001/api/feature-requests?limit=999999999`
- **Based On:** PEN-005, PEN-010 (confirmed in portal target)
- **Exploit Scenario:**
  1. `GET /api/feature-requests?limit=999999999` → returns all 12 feature requests in a single response. No server-side cap on `limit` parameter.
  2. `GET /api/feature-requests?page=0&limit=5` → `page=0` (which should be invalid) returns all 13 items, ignoring the `limit=5`. Full dataset exposed via edge-case pagination.
  3. `GET /api/feature-requests?page=-1&limit=3` → negative page also returns all 13 items — full dump.
  4. `GET /api/feature-requests?limit=0` → returns `{}` (empty object, no data, no error) — malformed response with no metadata.
  5. **Evidence:** Seeded 10 items; `limit=999999999` returned all 13 items. `page=0` and `page=-1` both returned all 13 items.
- **Recommendation:** Enforce a maximum `limit` cap (e.g., 100). Validate `page` as a positive integer ≥ 1 and return 400 for invalid values. Apply the same guards to `/api/bugs`, `/api/cycles`, and all other paginated endpoints.

---

### RED-005: Unauthenticated Record Destruction — Permanent Delete Without Credentials
- **Severity:** High
- **Objective Achieved:** Partial (destructive capability confirmed)
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `http://localhost:3001/api/feature-requests/:id`
- **Based On:** PEN-001 (write-access extension)
- **Exploit Scenario:**
  1. `DELETE /api/feature-requests/FR-0013` with no auth headers → returns 204 No Content.
  2. `GET /api/feature-requests/FR-0013` → 404. Record is permanently gone.
  3. Any authenticated user's work items can be permanently destroyed by any unauthenticated attacker with knowledge of the ID. IDs are sequential and enumerable (FR-0001, FR-0002, …) — trivially brute-forceable.
  4. **Evidence:** Created FR-0014 × 3 and deleted each — all returned 204. Subsequent GETs returned 404.
- **Recommendation:** Authentication and ownership/role checks on all DELETE endpoints. Rate-limit the endpoint. Use UUIDs or non-enumerable IDs to prevent brute-force enumeration.

---

### RED-006: Bug Lifecycle Manipulation — Triage Without Credentials
- **Severity:** High
- **Objective Achieved:** Yes (partial — demonstrates full RBAC absence)
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `http://localhost:3001/api/bugs/:id/triage`
- **Based On:** PEN-001 (write-access extension on bugs domain)
- **Exploit Scenario:**
  1. `POST /api/bugs` → creates BUG-0001 with `status: "reported"`. No auth.
  2. `POST /api/bugs/BUG-0001/triage` with `{"severity":"critical","priority":"high","root_cause":"Injected"}` → transitions BUG-0001 to `status: "triaged"`. No auth.
  3. Any external actor can arbitrarily triage bugs, changing severity and root cause classifications without credentials or authorization.
  4. **Evidence:** BUG-0001 moved from `"reported"` to `"triaged"` via unauthenticated call.
- **Recommendation:** All bug lifecycle transition endpoints require authentication. Triage actions should require an `engineer` or `admin` role.

---

### RED-007: Information Disclosure — Metrics and Learnings Exposed Without Authentication
- **Severity:** Medium
- **Objective Achieved:** Partial (intelligence-gathering confirmed)
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `http://localhost:3001/metrics`, `http://localhost:3001/api/learnings`
- **Based On:** PEN-009 (confirmed in portal target)
- **Exploit Scenario:**
  1. `GET /metrics` → Prometheus metrics returned without authentication. Exposes Node.js heap, event loop, and HTTP request counters.
  2. `GET /api/learnings` → Returns all retrospective learnings from completed development cycles. Example: `"Successfully completed development cycle for RED-TEAM: Bug Injection."` — exposes team names, cycle outcomes, and process history without auth.
  3. `GET /api/pipeline-runs` → Exposes `RUN-0001` with `status: "running"` — reveals active pipeline state.
  4. **Evidence:** All three endpoints returned 200 with full content and no credentials.
- **Recommendation:** Restrict `/metrics` to internal networks or require a service token. Apply authentication to `/api/learnings` and `/api/pipeline-runs`. These endpoints expose system internals that aid attacker reconnaissance.

---

## Objectives Summary

| Objective | Achieved | Evidence |
|-----------|----------|----------|
| Bypass work item state machine to reach an invalid status | ✅ **Yes** | FR-0001: `potential → voting → approved` with 0 votes, 0 auth (RED-002) |
| Access or modify a soft-deleted work item via direct ID reference | ❌ **No** | Soft-delete properly returns 404 on all subsequent operations |
| Submit a malformed assessment verdict that bypasses routing logic | ✅ **Yes** | CYCLE-0001 completed with 0 tickets/specs; BUG-0001 auto-resolved (RED-003) |
| Enumerate all work items without pagination limit enforcement | ✅ **Yes** | `limit=999999999`, `page=0`, `page=-1` all return full dataset (RED-004) |

**Overall Result: 3/4 objectives achieved. 6 confirmed live exploits.**
