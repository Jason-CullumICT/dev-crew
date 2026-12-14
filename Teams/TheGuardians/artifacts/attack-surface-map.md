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

---

## Red Team Results

> **Red Teamer note:** The pen-tester's Attack Surface Map analyzed `Source/Backend/` — however, the actual target running in `docker-compose.test.yml` is the **portal backend** (`portal/`), a different application with routes for `/api/feature-requests`, `/api/bugs`, `/api/cycles`, `/api/team-dispatches`, `/api/search`, `/api/pipeline-runs`, and `/api/learnings`. All exploit chains were executed against the live portal backend. All four security objectives were fully achieved. The pen-tester's vulnerability classes (no auth, no pagination cap, state machine bypass, soft-delete blocker DoS) all apply to the portal backend as well and were dynamically confirmed.

---

### RED-001: Complete Authentication Bypass — All Endpoints Accessible Without Credentials
- **Severity:** Critical
- **Objective Achieved:** Yes (underlies all other chains)
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `http://localhost:3001/api/*`
- **Based On:** PEN-001
- **Exploit Scenario:**
  1. `GET http://localhost:3001/api/feature-requests` with no headers → HTTP 200, full dataset returned
  2. `GET http://localhost:3001/api/bugs` → HTTP 200
  3. `GET http://localhost:3001/api/team-dispatches` → HTTP 200
  4. No auth middleware exists (`middleware/` contains only `errorHandler.ts`, `logging.ts`, `metrics.ts`, `upload.ts` — no `auth.ts`)
  5. Every destructive endpoint (force-approve, resolve, close, delete, PATCH status) accessible without any credential
- **Recommendation:** Implement authentication middleware (e.g., JWT Bearer token or session cookie) applied globally before all `/api/*` routes. All state-transition endpoints (force-approve, resolve, close, triage, deny) must additionally check for a privileged role (e.g., `admin` or `team-lead`).

---

### RED-002: Unauthenticated Data Injection via Feature Request and Bug Endpoints
- **Severity:** Critical
- **Objective Achieved:** Yes
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `POST http://localhost:3001/api/feature-requests`, `POST http://localhost:3001/api/bugs`
- **Based On:** PEN-001, PEN-002
- **Exploit Scenario:**
  1. `POST /api/feature-requests` with `{"title":"[RED-TEAM] Injected Feature Request","description":"Attacker-controlled"}` → HTTP 201, item `FR-0001` created
  2. `POST /api/bugs` with `{"title":"[RED-TEAM] Injected Bug Report","severity":"critical"}` → HTTP 201, item `BUG-0001` created
  3. No authentication, no HMAC signature, no source verification required
  4. Injected items enter the full workflow, appear in the portal UI, and can be voted on, approved, and dispatched
- **Recommendation:** Require authenticated session for all write operations. For webhook-style intake, validate a shared secret or HMAC-SHA256 signature in a request header.

---

### RED-003: State Machine Bypass — Feature Request Forced from `potential` to `approved` Without Review
- **Severity:** Critical
- **Objective Achieved:** Yes — Objective 1 fully achieved
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `PATCH http://localhost:3001/api/feature-requests/FR-0001`, `POST http://localhost:3001/api/feature-requests/FR-0001/force-approve`
- **Based On:** PEN-003, PEN-006
- **Exploit Scenario:**
  1. Create item FR-0001 (status: `potential`) via unauthenticated POST → HTTP 201
  2. `PATCH /api/feature-requests/FR-0001` with `{"status":"voting"}` → HTTP 200 — status directly patched, bypassing the AI-vote trigger flow
  3. `POST /api/feature-requests/FR-0001/force-approve` → HTTP 200 — `status: approved`, `human_approval_approved_at` timestamp set, zero agent votes cast, zero human review performed
  4. Item is now `approved` with a fraudulent approval timestamp
- **Recommendation:** The PATCH endpoint must not accept `status` as a free-form field — status transitions must only occur through the dedicated action endpoints (vote, force-approve, deny). The force-approve endpoint must enforce admin-role authorization. Add server-side state machine validation that rejects any status value not reachable from the current state via the authorized transition map.

---

### RED-004: Fake Team Dispatch Record Injection — Attacker-Controlled `actions_url`
- **Severity:** Critical
- **Objective Achieved:** Yes (bonus finding — stored XSS + supply chain manipulation)
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `POST http://localhost:3001/api/team-dispatches`
- **Based On:** PEN-001
- **Exploit Scenario:**
  1. `POST /api/team-dispatches` with `{"team":"TheATeam","inputs":{},"actions_url":"javascript:alert(document.cookie)","workflow":"evil.yml","repo":"attacker/evil-repo"}` → HTTP 201
  2. Record stored with `actions_url: "javascript:alert(document.cookie)"` and `actions_url: "file:///etc/passwd"` (both tested, both accepted)
  3. Portal UI renders `actions_url` as a clickable link; operator clicking it triggers XSS or file access
  4. The forged record appears in the portal Teams page as a legitimate dispatch from TheATeam
  5. `inputs` can contain arbitrary JSON pointing to any FR or bug ID, spoofing dispatch history
- **Recommendation:** Validate `actions_url` server-side: reject any URL not matching `https://github.com/` or a configured allowlist. Use `URL` parsing and check the `protocol` field. Sanitize stored URLs before rendering them in the frontend as `href` attributes.

---

### RED-005: Bug State Machine Fully Bypassed — `reported` to `closed` Without Authentication
- **Severity:** Critical
- **Objective Achieved:** Yes — Objective 1 achieved on bugs
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `POST http://localhost:3001/api/bugs/BUG-0001/triage`, `PATCH`, `/resolve`, `/close`
- **Based On:** PEN-001, PEN-003
- **Exploit Scenario:**
  1. Create BUG-0001 (`status: reported`) via unauthenticated POST
  2. `POST /api/bugs/BUG-0001/triage` → HTTP 200 (`status: triaged`) — no credentials
  3. `PATCH /api/bugs/BUG-0001` with `{"status":"in_development"}` → HTTP 200 — skips assignment flow
  4. `POST /api/bugs/BUG-0001/resolve` with `{"resolution":"Silently resolved"}` → HTTP 200
  5. `POST /api/bugs/BUG-0001/close` → HTTP 200 (`status: closed`)
  6. A critical bug report is silently closed by an unauthenticated attacker — erased from the active queue
- **Recommendation:** All bug state-transition endpoints require authentication. PATCH must not allow arbitrary status values. The resolve endpoint must require a verifiable resolution author (authenticated user identity stored with the resolution).

---

### RED-006: Pagination Entirely Unenforced — `limit` Parameter Ignored
- **Severity:** High
- **Objective Achieved:** Yes — Objective 4 fully achieved
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `GET http://localhost:3001/api/feature-requests?limit=1`
- **Based On:** PEN-004
- **Exploit Scenario:**
  1. `GET /api/feature-requests?limit=1` → HTTP 200 — returns **all 21 items** (limit ignored entirely)
  2. `GET /api/feature-requests?limit=999999` → HTTP 200 — returns all 21 items (same result)
  3. `GET /api/feature-requests` with no limit → returns all items
  4. The `limit` query parameter is accepted but has no effect; the service returns the entire dataset unconditionally
  5. `GET /api/search` loads entire bugs + FR table into server memory before filtering (O(N) memory, hardcoded 20-result slice only applied after full load)
- **Recommendation:** Enforce a server-side maximum (e.g., 100 items per page). Apply SQL `LIMIT` and `OFFSET` clauses in the database query, not in-memory slicing. Return `{data, total, page, limit, totalPages}` pagination envelope so clients can page correctly.

---

### RED-007: Soft-Delete Blocker Creates Permanent Dispatch Block (Business Logic DoS)
- **Severity:** High
- **Objective Achieved:** Yes — Objective 2 achieved (deleted item reference retained)
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `GET http://localhost:3001/api/feature-requests/FR-0024/ready`
- **Based On:** PEN-005
- **Exploit Scenario:**
  1. Create FR-0024 and FR-0025 (unauthenticated)
  2. `POST /api/feature-requests/FR-0024/dependencies` with `{"action":"add","blocker_id":"FR-0025"}` → dependency stored
  3. `DELETE /api/feature-requests/FR-0025` → HTTP 204 (soft-deleted)
  4. `GET /api/feature-requests/FR-0025` → HTTP 404 (item inaccessible)
  5. `GET /api/feature-requests/FR-0024/ready` → `{"ready":false,"unresolved_blockers":[{"item_id":"FR-0025","title":"Unknown","status":"unknown"}]}`
  6. FR-0024 is permanently blocked; there is no API to remove a dependency referencing a deleted item
- **Recommendation:** When a blocker is deleted, its dependency references should be automatically removed (cascade) or treated as resolved. Add a cleanup handler in the delete service that calls `removeDependency` for all items that reference the deleted ID.

---

### RED-008: Prometheus Metrics Endpoint Unauthenticated — Full Request Intelligence Exposed
- **Severity:** Medium
- **Objective Achieved:** Partial (reconnaissance enables other chains)
- **Status:** Confirmed (Live Exploit)
- **Target URL:** `GET http://localhost:3001/metrics`
- **Based On:** PEN-010
- **Exploit Scenario:**
  1. `GET /metrics` → HTTP 200 — full Prometheus output returned with no credentials
  2. `http_requests_total` counter reveals every route probed, all status codes, all state transitions performed
  3. Attacker can enumerate which routes exist (200 responses), which are protected (never; none are), and what operations other clients have performed
  4. Memory and CPU metrics reveal server load, enabling timing of attacks during low-traffic periods
- **Recommendation:** Protect `/metrics` with IP allowlist or bearer token authentication. This endpoint should only be accessible from the internal monitoring network.

---

### RED-009: Orchestrator Proxy SSRF Surface (Latent)
- **Severity:** Medium
- **Objective Achieved:** No (orchestrator offline in test environment)
- **Status:** Attempted (Orchestrator offline — 502 returned)
- **Target URL:** `http://localhost:3001/api/orchestrator/*`
- **Based On:** PEN-001
- **Exploit Scenario:**
  1. `GET /api/orchestrator/health` → HTTP 502 (orchestrator at localhost:8080 not running)
  2. If orchestrator were reachable, the proxy forwards any path and body verbatim to `${orchestratorUrl}${req.url}` without validation
  3. No authentication, no path allowlist, no body size limit beyond the express 16KB cap
  4. Any unauthenticated user can probe, manipulate, or trigger orchestrator actions
- **Recommendation:** Require authentication before proxying. Allowlist proxy paths. Consider whether the orchestrator proxy should be accessible from the public API surface at all.

