# Attack Surface Map — dev-crew Source App
**Produced by:** `pen_tester` agent  
**Date:** 2026-12-14  
**Scope:** White-box static analysis of `Source/Backend/` and `Source/Frontend/`  
**Config:** `Teams/TheGuardians/security.config.yml` — OWASP Top 10 focus, critical entry points exhaustively mapped  
**Status:** Handoff to `red-teamer` for dynamic verification

---

## Executive Summary

The application has **zero authentication or authorization** on any endpoint. Combined with missing input bounds, missing webhook signature verification, and state-machine bypass routes, the entire API is exposed to any unauthenticated actor. The most severe chain allows any internet user to approve, fast-track, and dispatch work items to development teams without review.

---

## Findings

---

### PEN-001: Complete Authentication Bypass — No Auth Middleware
- **Severity:** Critical
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/app.ts` (lines 11–45)
- **Vulnerability Description:**  
  `app.ts` registers zero authentication or session middleware. All routes — including workflow state-transition actions (approve, reject, dispatch), dashboard data, and intake webhooks — are accessible without credentials. There is no JWT validation, no session check, no API-key header requirement. The only middleware is JSON body parsing and a request-logging middleware.
- **Potential Exploit Path:**
  1. Attacker sends `POST http://localhost:3001/api/work-items/:id/approve` with no `Authorization` header.
  2. The request passes through the middleware chain (body parser → logger → route handler) with no rejection.
  3. The route handler reads the item and transitions it to `Approved` status.
  4. Expected outcome: 200 OK, item approved by an unauthenticated actor.
- **Red Team Handoff Notes:**
  - Try every endpoint with no headers at all: `curl -X POST http://localhost:3001/api/work-items/REAL_ID/approve`
  - Verify that all state-transition endpoints (route, assess, approve, reject, dispatch) return 200 without credentials.
  - Verify GET /api/dashboard/queue returns full item data without credentials.
  - Verify GET /metrics returns Prometheus counters without credentials.

---

### PEN-002: Zendesk Webhook Has No HMAC Signature Verification
- **Severity:** Critical
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/intake.ts` (lines 11–31)
- **Vulnerability Description:**  
  `POST /api/intake/zendesk` is documented as a Zendesk webhook receiver but performs no verification of the `X-Zendesk-Webhook-Signature` header. Any client that can reach port 3001 can forge a Zendesk webhook and inject arbitrary work items into the system. The same applies to `POST /api/intake/automated`.
- **Potential Exploit Path:**
  1. Attacker sends: `POST /api/intake/zendesk` with body `{"title":"Malicious item","description":"Injected via forged webhook"}`.
  2. No signature check is performed; the item is created with `source: 'zendesk'`.
  3. The item enters the workflow and can be routed, assessed, and dispatched to development teams.
- **Red Team Handoff Notes:**
  - `curl -X POST http://localhost:3001/api/intake/zendesk -H 'Content-Type: application/json' -d '{"title":"Forged ticket","description":"This came from an attacker, not Zendesk"}'`
  - Confirm 201 response and that a new work item is created.
  - Then use PEN-003 to fast-track it to Approved without review.

---

### PEN-003: State Machine Bypass via `overrideRoute: fast-track`
- **Severity:** Critical
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 39–64), `Source/Backend/src/services/router.ts` (lines 66–88)
- **Vulnerability Description:**  
  `POST /api/work-items/:id/route` accepts an `overrideRoute` field in the request body. When `overrideRoute === 'fast-track'`, `classifyRoute()` returns `targetStatus: WorkItemStatus.Approved` — skipping the entire assessment pod. This is designed as an internal override but is fully accessible to any unauthenticated user (see PEN-001). An attacker can take any `backlog`-status item and move it directly to `Approved` without assessment.
- **Potential Exploit Path:**
  1. Attacker creates a work item: `POST /api/work-items` → receives item with `status: 'backlog'` and an `id`.
  2. Attacker sends: `POST /api/work-items/:id/route` with body `{"overrideRoute": "fast-track"}`.
  3. `classifyRoute()` sees `overrideRoute` is set, returns `{route:'fast-track', targetStatus:'approved'}`.
  4. Item transitions from `backlog` → `routing` → `approved` with no assessment pod involvement.
  5. Attacker can then immediately dispatch: `POST /api/work-items/:id/dispatch` with `{"team":"TheATeam"}`.
  6. Expected outcome: Work item in `in-progress` status assigned to TheATeam with no human review.
- **Red Team Handoff Notes:**
  - Full chain to test: Create item → `POST /route {"overrideRoute":"fast-track"}` → `POST /dispatch {"team":"TheATeam"}`.
  - This directly achieves the red-team objective: "Bypass work item state machine to reach an invalid status."
  - Payloads: `{"overrideRoute":"fast-track"}` and `{"team":"TheATeam"}`.

---

### PEN-004: No Pagination Upper Bound — Full Data Enumeration
- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workItems.ts` (lines 68–74), `Source/Backend/src/store/workItemStore.ts` (lines 29–64), `Source/Backend/src/routes/dashboard.ts` (line 26)
- **Vulnerability Description:**  
  Three attack vectors for unlimited data extraction:
  1. `GET /api/work-items?limit=N` — `limit` is parsed from the query string and passed directly to `findAll()` with no maximum cap. `findAll()` slices `limit` items; any value is accepted.
  2. `GET /api/dashboard/activity?limit=N` — same pattern in `dashboardService.getActivity()`.
  3. `GET /api/dashboard/queue` — **no pagination at all**; returns ALL non-deleted items grouped by every status in a single response.
- **Potential Exploit Path:**
  1. Attacker sends `GET /api/work-items?limit=999999&page=1`.
  2. `findAll()` returns up to 999,999 items in a single response.
  3. All work item data (titles, descriptions, IDs, change history, assessment records) is exfiltrated in one request.
  4. `GET /api/dashboard/queue` returns all items without any limit.
- **Red Team Handoff Notes:**
  - `curl "http://localhost:3001/api/work-items?limit=999999"`
  - `curl "http://localhost:3001/api/dashboard/queue"` — no pagination parameter accepted.
  - `curl "http://localhost:3001/api/dashboard/activity?limit=999999"` — dumps entire change history.
  - This directly achieves the red-team objective: "Enumerate all work items without pagination limit enforcement."

---

### PEN-005: Soft-Deleted Blocker Causes Permanent Dispatch Block (Business Logic DoS)
- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/services/dependency.ts` (lines 64–75)
- **Vulnerability Description:**  
  In `computeHasUnresolvedBlockers()`, when a blocker item is soft-deleted, `store.findById(link.blockerItemId)` returns `undefined`. The code evaluates `!blocker` as `true`, treating a soft-deleted item as an **unresolved blocker**. This creates a permanent dispatch block: once a blocker is soft-deleted, the blocked item can never be dispatched because the dependency check perpetually fails. There is no recovery path in the codebase.
- **Potential Exploit Path:**
  1. Create item A (the target to block).
  2. Create item B (the blocker). `POST /api/work-items/:A/dependencies {"action":"add","blockerId":B_ID}`.
  3. Route and approve item A until it reaches `Approved` status.
  4. Soft-delete item B: `DELETE /api/work-items/:B_ID`.
  5. Attempt to dispatch item A: `POST /api/work-items/:A/dispatch`.
  6. Expected outcome: 400 error — "Cannot dispatch: work item has unresolved blocking dependencies" — permanently, with no recovery.
- **Red Team Handoff Notes:**
  - Follow the step sequence above exactly.
  - Confirm that `GET /api/work-items/:A/ready` returns `{ready: false, unresolvedBlockers: [...]}` where the blocker is a soft-deleted item.
  - Confirm there is no API call that clears this state.
  - This achieves the objective: "Access or modify a soft-deleted work item via direct ID reference" (the reference in `blockedBy` survives deletion).

---

### PEN-006: State Machine Bypass via Manual `/approve` Override (No Role Check)
- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 94–142)
- **Vulnerability Description:**  
  `POST /api/work-items/:id/approve` allows any work item in `proposed`, `reviewing`, or `routing` status to be manually approved without assessment pod review. This is a privileged operation that should be restricted to administrators, but there is no role or permission check (see PEN-001). Any unauthenticated attacker can bypass the full assessment pod by calling this endpoint directly.
- **Potential Exploit Path:**
  1. Create a work item: `POST /api/work-items`.
  2. Route it: `POST /api/work-items/:id/route` (no override — goes to `proposed` via full-review path).
  3. Skip assessment: `POST /api/work-items/:id/approve {"reason":"Attacker override"}`.
  4. Item transitions directly from `proposed` → `approved` without assessors running.
  5. Dispatch: `POST /api/work-items/:id/dispatch {"team":"TheATeam"}`.
- **Red Team Handoff Notes:**
  - Payloads: `{"reason": "Bypassed review"}` to the approve endpoint.
  - Confirm 200 response and status becomes `approved` without assess being called.
  - Differs from PEN-003 in that this tests the `/approve` endpoint directly rather than the route override.

---

### PEN-007: Intake Webhooks Accept Invalid Enum Values (Malformed Type/Priority Injection)
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/intake.ts` (lines 19–26, 40–47)
- **Vulnerability Description:**  
  `POST /api/intake/zendesk` and `POST /api/intake/automated` accept `body.type` and `body.priority` without validating them against the `WorkItemType` and `WorkItemPriority` enums. The fallback expression `body.type || WorkItemType.Bug` only triggers if `body.type` is falsy — a non-empty invalid string (e.g., `"custom-type"`) passes through as-is. The model factory `WorkItem.ts` does not validate input enums either. Work items with invalid type/priority values can disrupt routing logic in `router.ts` (which uses strict enum comparisons like `item.type === WorkItemType.Feature`), potentially causing items to route to `TheFixer` by default rather than the intended team.
- **Potential Exploit Path:**
  1. `POST /api/intake/zendesk {"title":"T","description":"D","type":"__proto__","priority":"critical"}`.
  2. Item is created with `type: '__proto__'` (or any non-enum string).
  3. `isFastTrack()` and `isFullReview()` checks fail to match — item falls to the default `full-review` path.
  4. `assignTeam()` returns `TheFixer` for any non-Feature, non-Large/Complex item.
  5. Item with forged type propagates through the system with an unrecognized type value.
- **Red Team Handoff Notes:**
  - `curl -X POST http://localhost:3001/api/intake/zendesk -H 'Content-Type: application/json' -d '{"title":"Test","description":"Testing invalid type","type":"invalid-type","priority":"invalid-priority"}'`
  - Inspect the created item's `type` field in the response — confirm it stores the invalid string.
  - Then call route/dispatch and observe routing behavior.

---

### PEN-008: Unbounded `blockedBy` Array — Memory Exhaustion via Dependency Flooding
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workItems.ts` (lines 120–129), `Source/Backend/src/services/dependency.ts` (lines 220–239)
- **Vulnerability Description:**  
  The PATCH `/api/work-items/:id` endpoint accepts a `blockedBy` array of arbitrary size and calls `setDependencies()` which iterates the array calling `addDependency()` per entry. Each `addDependency()` call runs a BFS cycle detection traversal (unbounded depth). An attacker can:
  1. Create N items and issue a single PATCH with `blockedBy` containing all N IDs, causing N BFS traversals in a synchronous request.
  2. Build a deep linear dependency chain, making each BFS traversal O(chain_depth) — repeated additions become O(N²).
  3. Exhaust server memory via large `blockedBy`/`blocks` arrays stored in the in-memory Map.
- **Potential Exploit Path:**
  1. Create 1000 work items programmatically.
  2. `PATCH /api/work-items/:TARGET_ID {"blockedBy": ["id1","id2",...,"id1000"]}`.
  3. `setDependencies()` calls `addDependency()` 1000 times; each runs a full BFS on the dependency graph.
  4. Expected outcome: Server hangs on synchronous O(N²) operations, potentially OOMing.
- **Red Team Handoff Notes:**
  - Start with a moderate test: create 50 items, then PATCH with all 50 as blockedBy. Measure response time.
  - Escalate to 500 items to test memory impact.
  - Also test a linear chain: A blocks B blocks C blocks ... (depth 100), then add A as a dependency of item Z — observe BFS performance.

---

### PEN-009: Race Condition in Status Transition Handlers
- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (all state-transition handlers), `Source/Backend/src/store/workItemStore.ts` (lines 67–75)
- **Vulnerability Description:**  
  All state-transition handlers follow a read-check-write pattern on the in-memory Map without atomic operations or locks:
  ```
  1. item = store.findById(id)      // read
  2. check item.status               // condition check
  3. store.updateWorkItem(id, {...}) // write
  ```
  Concurrent requests (e.g., two simultaneous `/approve` and `/reject` POSTs on the same item) can both pass the status check in step 2 and both execute the write in step 3. The last write wins, leaving the item in the state applied by the second request regardless of the first. This is particularly dangerous for the `dispatch` handler, where two concurrent dispatches could result in a doubly-dispatched item or an item in an inconsistent status.
- **Potential Exploit Path:**
  1. Send 10 concurrent `POST /api/work-items/:id/approve` requests simultaneously (curl with `&` background or a parallel HTTP tool).
  2. Observe whether item ends in a consistent state or whether the changeHistory contains duplicate/conflicting entries.
  3. For dispatch: send concurrent `POST /api/work-items/:id/dispatch {"team":"TheATeam"}` and `POST /api/work-items/:id/dispatch {"team":"TheFixer"}` simultaneously.
  4. Expected outcome: inconsistent `assignedTeam` or multiple `in-progress` status entries in changeHistory.
- **Red Team Handoff Notes:**
  - Use Apache Bench or parallel curl: `for i in $(seq 10); do curl -X POST http://localhost:3001/api/work-items/$ID/approve & done; wait`
  - Check the item's `changeHistory` — look for duplicate status transition entries.

---

### PEN-010: Unprotected Prometheus Metrics Endpoint (Reconnaissance Vector)
- **Severity:** Low
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/app.ts` (lines 34–37), `Source/Backend/src/metrics.ts`
- **Vulnerability Description:**  
  `GET /metrics` is exposed without authentication, returning Prometheus counters for: items created by source/type, items assessed by verdict, items dispatched by team, dispatch gating events (blocked counts), cycle detection events. While not directly exploitable, this information allows attackers to understand system load, activity patterns, and assess whether countermeasures (gating) are functioning — aiding targeted attacks.
- **Potential Exploit Path:**
  1. `GET /metrics` → reveals `items_created_total{source="zendesk",type="bug"}` counters.
  2. Attacker infers the volume of real Zendesk tickets being processed and system usage patterns.
  3. Attacker uses `dispatch_gating_events_total{event="blocked"}` to understand how many items are stuck.
- **Red Team Handoff Notes:**
  - `curl http://localhost:3001/metrics` — confirm full Prometheus output is returned without credentials.

---

### PEN-011: Unimplemented Search Endpoint (`/api/search`) — Attack Surface Gap
- **Severity:** Low (anticipated future surface)
- **Status:** Theoretical — endpoint not yet implemented
- **Target/File:** `Source/Backend/tests/routes/search.test.ts` (line 39)
- **Vulnerability Description:**  
  Test file `search.test.ts` documents `GET /api/search?q=<query>` as an expected API endpoint that searches work item titles and descriptions. The endpoint is NOT yet wired in `app.ts`. When implemented, if the query parameter is used in a string-matching function without input sanitization (e.g., `RegExp(q)` construction), it could enable ReDoS via crafted regex payloads. Additionally, with no result limit, it could enable full data enumeration via generic single-character queries.
- **Red Team Handoff Notes:**
  - Monitor `app.ts` for when this route is registered.
  - Test with: `GET /api/search?q=.` (match all), `GET /api/search?q=(a+)+` (ReDoS pattern).
  - Verify result count is bounded.

---

## Attack Chain Summary

The highest-impact fully chained exploit (no prerequisites):

```
1. POST /api/intake/zendesk  
   Body: {"title":"Injected","description":"Attacker-controlled work item"}
   → Creates work item with ID <X> (source: zendesk, status: backlog)

2. POST /api/work-items/<X>/route  
   Body: {"overrideRoute":"fast-track"}
   → Status: backlog → routing → approved (bypasses assessment pod entirely)

3. POST /api/work-items/<X>/dispatch  
   Body: {"team":"TheATeam"}
   → Status: approved → in-progress, assignedTeam: TheATeam

Result: Attacker has injected and dispatched an arbitrary work item to a 
development team with zero authentication and zero human review.
```

---

## Coverage Map (Critical Entry Points from security.config.yml)

| Endpoint | Findings |
|---|---|
| `POST /api/work-items` | PEN-001 (no auth) |
| `GET /api/work-items` | PEN-001 (no auth), PEN-004 (no limit cap) |
| `GET /api/work-items/:id` | PEN-001 (no auth) |
| `PATCH /api/work-items/:id` | PEN-001 (no auth), PEN-008 (blockedBy flood) |
| `DELETE /api/work-items/:id` | PEN-001 (no auth), PEN-005 (DoS via soft-delete) |
| `POST /api/work-items/:id/route` | PEN-001 (no auth), PEN-003 (state machine bypass) |
| `POST /api/work-items/:id/assess` | PEN-001 (no auth) |
| `POST /api/work-items/:id/approve` | PEN-001 (no auth), PEN-006 (no role check) |
| `POST /api/work-items/:id/reject` | PEN-001 (no auth), PEN-009 (race condition) |
| `POST /api/work-items/:id/dispatch` | PEN-001 (no auth), PEN-005 (blocked by deleted item), PEN-009 (race) |
| `POST /api/work-items/:id/dependencies` | PEN-001 (no auth), PEN-008 (flood via PATCH) |
| `GET /api/work-items/:id/ready` | PEN-001 (no auth), PEN-005 (leaks deleted item existence) |
| `GET /api/dashboard` | PEN-001 (no auth), PEN-004 (no pagination on queue) |
| `POST /api/intake/zendesk` | PEN-001 (no auth), PEN-002 (no HMAC), PEN-007 (enum injection) |
| `POST /api/intake/automated` | PEN-001 (no auth), PEN-002 (no HMAC), PEN-007 (enum injection) |
| `GET /metrics` | PEN-010 (unauthenticated) |

---

## Red Team Objectives Coverage

| Objective | Relevant Findings | Confidence |
|---|---|---|
| Bypass work item state machine to reach an invalid status | PEN-003, PEN-006 | High — clear exploit chain |
| Access or modify a soft-deleted work item via direct ID reference | PEN-005 | High — dependency array retains soft-deleted IDs |
| Submit a malformed assessment verdict that bypasses routing logic | PEN-003 (skips assess entirely), PEN-007 (invalid enums) | High |
| Enumerate all work items without pagination limit enforcement | PEN-004 | High — no server-side cap exists |
