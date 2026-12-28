# Attack Surface Map — dev-crew Source App
**Agent:** pen_tester | **Date:** 2026-12-28 | **Status:** Handoff to red-teamer

## Scope

Targets confirmed in `security.config.yml`:
- Backend API: `http://localhost:3001`
- Frontend: `http://localhost:5173`

OWASP focus: A01 (Broken Access Control), A02 (Cryptographic Failures), A03 (Injection), A07 (Auth Failures), A08 (Data Integrity).

---

## Summary Table

| ID | Title | Severity | OWASP | Config Objective Match |
|----|-------|----------|-------|------------------------|
| PEN-001 | No Authentication on Any Endpoint | **Critical** | A07, A01 | All objectives trivially met |
| PEN-002 | Intake Webhooks — No HMAC/Secret Verification | **Critical** | A07, A08 | Arbitrary work item creation |
| PEN-003 | Fast-Track Override Bypasses Assessment Pod | **High** | A01, A08 | "Submit malformed assessment verdict that bypasses routing logic" |
| PEN-004 | Unbounded Pagination `limit` — Full Data Dump | **High** | A01 | "Enumerate all work items without pagination limit enforcement" |
| PEN-005 | Intake Endpoints Accept Unvalidated Enum Values | **High** | A03 | Data integrity corruption |
| PEN-006 | Soft-Deleted Blocker Causes Permanent Dispatch Block | **High** | A01 | "Access or modify a soft-deleted work item via direct ID reference" |
| PEN-007 | Sequential Predictable DocId Leaks Corpus Size | **Medium** | A01 | Reconnaissance / enumeration |
| PEN-008 | Negative `page` Parameter Leaks Tail of Dataset | **Medium** | A01 | Enumeration |
| PEN-009 | No Input Length Limits on Title/Description | **Medium** | — | DoS via memory exhaustion |
| PEN-010 | Unauthenticated Prometheus Metrics Endpoint | **Medium** | A07 | Information disclosure |
| PEN-011 | Repeated `/assess` Calls Accumulate Unbounded Records | **Medium** | — | DoS / memory exhaustion |
| PEN-012 | Post-Approval PATCH Manipulates Team Assignment | **Medium** | A01 | Business logic — team bypass |
| PEN-013 | Cascade Auto-Dispatch Triggered by Reject | **Medium** | A01 | State machine manipulation |
| PEN-014 | NeedsClarification Verdict Maps to Permanent Reject | **Low** | — | Business logic flaw |
| PEN-015 | Error Messages Leak Internal State Machine Details | **Low** | A07 | Reconnaissance |

---

## Findings

---

### PEN-001: No Authentication on Any Endpoint

- **Severity:** Critical
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/app.ts` (lines 1–54 — entire middleware chain)
- **Vulnerability Description:**  
  The Express application registers **zero authentication middleware**. No JWT validation, no session checks, no API key verification, and no RBAC is applied at any layer. Every single endpoint (`/api/work-items`, `/api/work-items/:id`, `/api/work-items/:id/route`, `/api/work-items/:id/assess`, `/api/work-items/:id/approve`, `/api/work-items/:id/reject`, `/api/work-items/:id/dispatch`, `/api/work-items/:id/dependencies`, `/api/dashboard/*`, `/api/intake/*`) is completely open to any network client.

- **Potential Exploit Path:**
  1. Attacker sends `GET http://localhost:3001/api/work-items` with no credentials.
  2. Server returns all work items with IDs, descriptions, change history, assessments, and dependency graphs.
  3. Attacker uses the returned IDs to call `POST /api/work-items/{id}/approve`, `POST /api/work-items/{id}/dispatch`, or `DELETE /api/work-items/{id}` without restriction.
  4. Full CRUD and all state-machine transitions are accessible to any anonymous caller.

- **Red Team Handoff Notes:**
  - Confirm zero auth gate with: `curl -s http://localhost:3001/api/work-items | jq '.data[0]'`
  - Trigger full workflow lifecycle (create → route → assess → approve → dispatch) with no authentication headers.
  - Attempt `DELETE /api/work-items/{id}` on any item returned from the list; expect 204.
  - Expected vulnerable outcome: all operations succeed without credentials.

---

### PEN-002: Intake Webhooks — No HMAC/Secret Verification

- **Severity:** Critical
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/intake.ts` (lines 11–54)
- **Vulnerability Description:**  
  `/api/intake/zendesk` and `/api/intake/automated` accept arbitrary POST requests without verifying any webhook signature. Real Zendesk webhooks sign the body with HMAC-SHA256 and include an `X-Zendesk-Webhook-Signature` header. This endpoint ignores all such headers. Any unauthenticated caller can forge Zendesk events and inject arbitrary work items. Additionally, the `type` and `priority` fields from `body.type`/`body.priority` are passed without enum validation (see PEN-005), making this a compound entry point.

- **Potential Exploit Path:**
  1. Attacker sends: `POST http://localhost:3001/api/intake/zendesk` with body `{"title":"Injected","description":"Via fake webhook","type":"feature","priority":"critical"}`.
  2. Server creates the work item with no verification.
  3. Mass-create attack: script 10,000 POSTs → server memory exhausted.
  4. Combined with PEN-003: immediately route each new item with `fast-track` override → all 10,000 auto-approved.

- **Red Team Handoff Notes:**
  - `curl -s -X POST http://localhost:3001/api/intake/zendesk -H "Content-Type: application/json" -d '{"title":"Forged Zendesk Ticket","description":"Injected via unauthenticated webhook"}'`
  - Attempt to include the `X-Zendesk-Webhook-Signature` header with an arbitrary value — confirm server does NOT validate it.
  - Flood with 100+ requests in rapid succession; monitor for memory/CPU impact.

---

### PEN-003: Fast-Track Override Bypasses Assessment Pod (State Machine Bypass)

- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 39–64) + `Source/Backend/src/services/router.ts` (lines 66–88)
- **Vulnerability Description:**  
  The `POST /api/work-items/:id/route` endpoint accepts an `overrideRoute` field in the request body of type `WorkItemRoute`. When `overrideRoute = "fast-track"` is supplied, `classifyRoute()` bypasses all assessment pod logic and directly transitions the item to `WorkItemStatus.Approved`. This completely skips requirements review, domain expert analysis, and work-definer enrichment. No privilege is required to supply this override.

- **Potential Exploit Path:**
  1. Create work item: `POST /api/work-items` → `id = "uuid-123"`.
  2. Call `POST /api/work-items/uuid-123/route` with body `{"overrideRoute": "fast-track"}`.
  3. `classifyRoute()` returns `{route: "fast-track", targetStatus: "approved"}` — the item is immediately Approved, bypassing all assessment.
  4. Item is now in Approved status and can be dispatched to any team.

- **Red Team Handoff Notes:**
  - Confirm that an item goes directly from `backlog` → `approved` (skipping `routing`, `proposed`, `reviewing`):
    ```bash
    ID=$(curl -s -X POST http://localhost:3001/api/work-items \
      -H "Content-Type: application/json" \
      -d '{"title":"Test Item","description":"Testing fast-track override","type":"feature","priority":"high","source":"manual"}' | jq -r .id)
    curl -s -X POST http://localhost:3001/api/work-items/$ID/route \
      -H "Content-Type: application/json" -d '{"overrideRoute":"fast-track"}' | jq .status
    ```
  - Expected vulnerable outcome: `.status` = `"approved"` (skipped `proposed` and `reviewing`).
  - Also try `overrideRoute: "full-review"` to force assessment path instead — confirm override in both directions.
  - **Config objective match:** "Submit a malformed assessment verdict that bypasses routing logic."

---

### PEN-004: Unbounded Pagination `limit` — Full Data Dump in One Request

- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workItems.ts` (lines 60–75) + `Source/Backend/src/store/workItemStore.ts` (lines 29–64)
- **Vulnerability Description:**  
  The `GET /api/work-items` endpoint reads `req.query.limit` and passes it directly to `parseInt` with no maximum cap. `findAll()` applies `result.slice(offset, offset + limit)` with no upper bound check. An attacker can set `limit=99999999` to retrieve the entire in-memory dataset in a single response.

- **Potential Exploit Path:**
  1. `GET http://localhost:3001/api/work-items?limit=999999&page=1`
  2. `findAll()` calls `result.slice(0, 999999)` over all non-deleted items.
  3. Entire work item corpus — including IDs, change history, assessments, dependency links — is returned in one response.
  4. No rate limiting prevents repeated calls; response payload can reach megabytes with large datasets.

- **Red Team Handoff Notes:**
  - `curl -s "http://localhost:3001/api/work-items?limit=999999" | jq '.total'`
  - Confirm `data` array length equals `total` (all items returned at once).
  - Try `limit=0` and `limit=-1` to test edge cases.
  - **Config objective match:** "Enumerate all work items without pagination limit enforcement."

---

### PEN-005: Intake Endpoints Accept Unvalidated Enum Values (Data Integrity Corruption)

- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/intake.ts` (lines 19–24, 41–47)
- **Vulnerability Description:**  
  The `/api/intake/zendesk` and `/api/intake/automated` handlers accept `body.type` and `body.priority` without any enum validation. The main `/api/work-items` POST handler validates these fields against `WorkItemType` and `WorkItemPriority` enums, but the intake handlers omit this check and pass raw string values directly to `store.createWorkItem()`. An attacker can inject arbitrary string values for `type` and `priority`, corrupting the data model.

- **Potential Exploit Path:**
  1. `POST /api/intake/zendesk` with body `{"title":"Corrupt item","description":"Enum bypass test","type":"MALICIOUS_TYPE","priority":"UNLIMITED"}`
  2. `createWorkItem()` accepts the payload; item is stored with `type = "MALICIOUS_TYPE"`.
  3. The `GET /api/work-items?type=feature` filter won't match this item, making it invisible to legitimate users while still occupying memory.
  4. Dashboard aggregation (`getSummary()`) will add an unexpected key to `statusCounts`, potentially breaking frontend rendering logic.

- **Red Team Handoff Notes:**
  - `curl -s -X POST http://localhost:3001/api/intake/automated -H "Content-Type: application/json" -d '{"title":"Bad type","description":"Testing enum bypass","type":"INJECTED","priority":"ADMIN"}'`
  - Retrieve the item and confirm `.type` = `"INJECTED"` and `.priority` = `"ADMIN"`.
  - Check dashboard summary: `curl -s http://localhost:3001/api/dashboard/summary` — look for unexpected keys.

---

### PEN-006: Soft-Deleted Blocker Causes Permanent Dispatch Block (Business Logic DoS)

- **Severity:** High
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/services/dependency.ts` (lines 64–75) + `Source/Backend/src/store/workItemStore.ts` (lines 23–26)
- **Vulnerability Description:**  
  `computeHasUnresolvedBlockers()` calls `store.findById(link.blockerItemId)` for each blocker. `findById()` returns `undefined` for soft-deleted items. The function treats `undefined` (deleted blocker) as an unresolved blocker:
  ```typescript
  const blocker = store.findById(link.blockerItemId);
  if (!blocker || !RESOLVED_STATUSES.includes(blocker.status)) {
      return true; // treats deleted item as UNRESOLVED
  }
  ```
  An item blocked by a soft-deleted work item can never pass `computeHasUnresolvedBlockers()` and will be permanently blocked from dispatch with no recovery path in the API.

- **Potential Exploit Path:**
  1. Create Item A (blocker) and Item B (target). Route/assess/approve both.
  2. `POST /api/work-items/B-id/dependencies` with `{"action":"add","blockerId":"A-id"}` — B is now blocked by A.
  3. `DELETE /api/work-items/A-id` — A is soft-deleted. `findById("A-id")` now returns `undefined`.
  4. `POST /api/work-items/B-id/dispatch` → `computeHasUnresolvedBlockers("B-id")` returns `true` (A is undefined → treated as unresolved).
  5. B is permanently undispacthable; `GET /api/work-items/B-id/ready` returns `{ready:false, unresolvedBlockers:[...]}` for A's link, even though A no longer exists.
  6. No API endpoint moves a rejected item back to Backlog, so B is stuck.

- **Red Team Handoff Notes:**
  - Follow the 5-step exploit path above.
  - Expected vulnerable outcome: dispatch endpoint returns 400 "has unresolved blocking dependencies" forever; `/ready` returns `ready: false`.
  - **Config objective match:** "Access or modify a soft-deleted work item via direct ID reference" — the deleted item's link persists and blocks operations.

---

### PEN-007: Sequential Predictable DocId Leaks Corpus Size and Item Existence

- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/utils/id.ts` (lines 11–14)
- **Vulnerability Description:**  
  `generateDocId()` increments a module-level counter to produce `WI-001`, `WI-002`, `WI-003`, etc. This docId is exposed in every API response. An attacker who sees `WI-047` in a response knows exactly 47 items have been created. The main `id` field is a UUID (not guessable), but docIds are sequential and appear in `changeHistory`, `dependency` links, and all GET responses, enabling item count disclosure and timestamp correlation.

- **Potential Exploit Path:**
  1. `GET /api/work-items?limit=1` returns one item — attacker reads `docId: "WI-047"`.
  2. Attacker infers exactly 47 total work items have been created since server start.
  3. `GET /api/dashboard/activity` returns change history entries with `workItemDocId` for all historical items (including deleted ones), leaking full activity timeline.
  4. Combined with PEN-004: `GET /api/work-items?limit=999999` returns all UUIDs; attacker now has the full corpus.

- **Red Team Handoff Notes:**
  - `curl -s http://localhost:3001/api/work-items | jq '[.data[].docId] | sort'` — observe sequential docIds.
  - `curl -s http://localhost:3001/api/dashboard/activity | jq '[.data[].workItemDocId] | unique | sort'` — recover docIds of soft-deleted items (they appear in activity but not in work-items list).

---

### PEN-008: Negative `page` Parameter Leaks Tail of Dataset

- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workItems.ts` (lines 68–70) + `Source/Backend/src/store/workItemStore.ts` (lines 57–62)
- **Vulnerability Description:**  
  The `page` query parameter is passed to `parseInt` without minimum/maximum bounds checks. When `page = -1`: `offset = (-1-1) * 20 = -40`. JavaScript's `Array.prototype.slice(-40, -40+20)` returns the last 20 items (from the end of the sorted array). This allows an attacker to traverse the dataset from the tail — bypassing normal pagination order — and can be used to reach items that might be deprioritised in normal forward pagination.

- **Potential Exploit Path:**
  1. `GET /api/work-items?page=-1&limit=20` → server computes `offset = -40`, returns items `[total-40]` through `[total-20]`.
  2. `GET /api/work-items?page=-999` → `offset = -999*20*-1 = very large negative` → `slice(-19980, -19960)` → JS clamps negative slice to 0, may return empty or first items.
  3. `page=0` → `offset = -20` → `slice(-20, 0)` → empty array (JS slice with negative start, 0 end).
  4. `page=NaN` (via `?page=abc`) → `parseInt("abc",10) = NaN` → `offset = NaN` → `slice(NaN, NaN+20)` → returns empty array; edge case but confirms no validation.

- **Red Team Handoff Notes:**
  - `curl -s "http://localhost:3001/api/work-items?page=-1&limit=5" | jq '.data | length'`
  - Confirm result is non-empty and different from `?page=1` response.
  - Also test: `?page=0`, `?page=abc`, `?page=99999999999999999` (integer overflow).

---

### PEN-009: No Input Length Limits on Title/Description (Memory Exhaustion DoS)

- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workItems.ts` (lines 24–25) + `Source/Backend/src/routes/intake.ts` (lines 14–15)
- **Vulnerability Description:**  
  The only validation on `title` and `description` is truthiness (non-empty string check). No maximum length is enforced at any layer. Combined with the in-memory store, an attacker can submit arbitrarily large strings. Node.js string memory is UTF-16 encoded (~2 bytes/char); a 10 MB description string in 100 items = 1 GB heap pressure. `express.json()` defaults to a 100KB body limit, but the application does not explicitly configure this — if the default is not enforced, payloads can be arbitrarily large.

- **Potential Exploit Path:**
  1. Send `POST /api/work-items` with `description` set to a 50 KB string (just under express.json default).
  2. Create 1,000 such items → 50 MB of string data in heap → potential OOM crash.
  3. Alternatively: `POST /api/intake/zendesk` with same payload (additional unauthenticated entry point).
  4. If `express.json()` body limit is relaxed anywhere, single request can be much larger.

- **Red Team Handoff Notes:**
  - `python3 -c "import sys; print('A'*99000)" | curl -s -X POST http://localhost:3001/api/work-items -H "Content-Type: application/json" -d "{\"title\":\"T\",\"description\":\"$(python3 -c "print('A'*99000)")\",\"type\":\"bug\",\"priority\":\"low\",\"source\":\"manual\"}"`
  - Monitor server memory before/after repeated submissions.
  - Try exceeding express.json 100KB default: submit 101KB body and check if 413 is returned.

---

### PEN-010: Unauthenticated Prometheus Metrics Endpoint

- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/app.ts` (lines 34–37)
- **Vulnerability Description:**  
  `GET /metrics` is an open endpoint with no authentication. It returns all Prometheus metrics including: `work_items_created_total`, `work_items_assessed_total`, `work_items_dispatched_total`, `dispatch_gating_events_total`, `dependency_operations_total`, and `cycle_detection_events_total`, along with label values (`source`, `type`, `team`, `verdict`). This reveals operational cadence, team assignment patterns, and total item volumes to any unauthenticated caller.

- **Potential Exploit Path:**
  1. `GET http://localhost:3001/metrics` returns full text-format Prometheus exposition.
  2. `work_items_created_total{source="zendesk"}` reveals Zendesk integration volume.
  3. `work_items_dispatched_total{team="TheATeam"}` reveals team workload and activity patterns.
  4. `cycle_detection_events_total{detected="true"}` reveals dependency manipulation patterns.

- **Red Team Handoff Notes:**
  - `curl -s http://localhost:3001/metrics | grep -E "work_items|dispatch|dependency|cycle"`
  - Confirm no authentication prompt; full metrics returned.
  - Note label cardinalities as reconnaissance for attacker understanding of system state.

---

### PEN-011: Repeated `/assess` Calls Accumulate Unbounded Assessment Records

- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 67–91) + `Source/Backend/src/services/assessment.ts` (lines 207–209)
- **Vulnerability Description:**  
  The `/assess` endpoint allows re-assessment of items in both `proposed` AND `reviewing` states. Each call to `assessWorkItem()` appends 4 new `AssessmentRecord` objects to the existing `item.assessments` array:
  ```typescript
  const allAssessments = [...item.assessments, ...result.assessments];
  ```
  After assessment, the item transitions to `rejected` or `approved`. If the item ends in `reviewing` state at any point (which is a transient state during assessment), repeated calls accumulate records without bound. Additionally, since `assessWorkItem` first sets the item to `reviewing` before running the pod, calling `/assess` on a `proposed` item followed immediately by another `/assess` call on the now-`reviewing` item is possible.

- **Potential Exploit Path:**
  1. Create an item and route it to `proposed`.
  2. Call `POST /api/work-items/{id}/assess` → item transitions `proposed → reviewing → rejected`.
  3. Items rejected → back to backlog (but no requeue API endpoint).
  4. For a `reviewing` status item (mid-assessment race, or via assessment result): multiple rapid calls to `/assess` each add 4 more records.
  5. With 10,000 assess calls: 40,000 `AssessmentRecord` objects stored per item.

- **Red Team Handoff Notes:**
  - Create an item, route to proposed. Run assess 50 times in rapid succession (the transition may prevent some, but check the assessments array size).
  - `GET /api/work-items/{id}` → count `.assessments.length` — should be 4 per round if re-assessment is permitted.
  - Test: does calling `/assess` on a `reviewing`-status item succeed? The check `item.status !== WorkItemStatus.Proposed && item.status !== WorkItemStatus.Reviewing` permits it.

---

### PEN-012: Post-Approval PATCH Manipulates Team Assignment at Dispatch

- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workItems.ts` (lines 88–138) + `Source/Backend/src/services/router.ts` (lines 148–161)
- **Vulnerability Description:**  
  The `PATCH /api/work-items/:id` endpoint allows updating `type`, `priority`, and `complexity` fields with no restriction on current item status. `assignTeam()` in the dispatch flow uses these same fields (`type` and `complexity`) to determine team assignment at dispatch time. An attacker can approve an item, then PATCH its `type` to `feature` (or `complexity` to `large`/`complex`) to force assignment to `TheATeam` instead of `TheFixer`, regardless of the original intended routing.

- **Potential Exploit Path:**
  1. Create a `bug` item (would normally go to TheFixer). Route → assess → approve.
  2. `PATCH /api/work-items/{id}` with `{"type":"feature"}` — no status gate prevents this.
  3. `POST /api/work-items/{id}/dispatch` — `assignTeam()` sees `type = "feature"` → assigns to `TheATeam`.
  4. The item, originally a bug, is dispatched to TheATeam under a manipulated type.

- **Red Team Handoff Notes:**
  - Full exploit chain:
    ```bash
    # Create a bug item and get it to Approved status
    # Then PATCH type to feature:
    curl -s -X PATCH http://localhost:3001/api/work-items/{id} \
      -H "Content-Type: application/json" -d '{"type":"feature"}'
    # Dispatch and confirm team = TheATeam:
    curl -s -X POST http://localhost:3001/api/work-items/{id}/dispatch | jq .assignedTeam
    ```
  - Confirm `assignedTeam` = `"TheATeam"` for a formerly-bug item.

---

### PEN-013: Cascade Auto-Dispatch Triggered by Reject Bypasses Dispatch Gate

- **Severity:** Medium
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 193–208) + `Source/Backend/src/services/dependency.ts` (lines 251–315)
- **Vulnerability Description:**  
  When a work item is rejected via `POST /api/work-items/:id/reject`, `onItemResolved()` is called. This function auto-dispatches any items in `Approved` status that depended on the rejected item (and are now unblocked). An attacker can exploit this cascade to force dispatch of an `Approved` item by: (1) adding a fake blocker dependency, (2) rejecting the fake blocker → cascade fires, dispatching the target without going through the normal `POST /api/work-items/:id/dispatch` endpoint.

- **Potential Exploit Path:**
  1. Create Item T (target). Route/assess/approve → T is in `Approved` state.
  2. Create Item B (fake blocker). Route/approve (fast-track override per PEN-003).
  3. `POST /api/work-items/T-id/dependencies` with `{"action":"add","blockerId":"B-id"}` — T is now blocked.
  4. T cannot be directly dispatched (has unresolved blocker B).
  5. `POST /api/work-items/B-id/reject` with any reason → `onItemResolved("B-id")` fires → T is now unblocked AND auto-dispatched to a team.
  6. The team is assigned by `assignTeam(T)` using manipulated type/complexity (chain with PEN-012).

- **Red Team Handoff Notes:**
  - Execute the full 6-step exploit chain.
  - Confirm T's status transitions to `in-progress` without calling `/dispatch` directly.
  - Verify `T.changeHistory` shows `cascade-dispatcher` as the agent (not `dispatcher`).
  - **Config objective match:** "Bypass work item state machine to reach an invalid status" — item dispatches through cascade rather than direct dispatch endpoint.

---

### PEN-014: `NeedsClarification` Assessment Verdict Maps to Permanent `Rejected` Status

- **Severity:** Low
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/services/assessment.ts` (lines 162–168)
- **Vulnerability Description:**  
  When the Assessment Pod Lead returns `NeedsClarification` verdict (triggered by missing `complexity` field), `runAssessmentPod()` maps it to `targetStatus = WorkItemStatus.Rejected`. Items that genuinely need clarification are hard-rejected rather than returned for enrichment. Combined with the absence of a `Rejected → Backlog` re-queue API endpoint, these items are effectively permanently rejected with no recovery path exposed via the API (even though `VALID_STATUS_TRANSITIONS` defines the transition).

- **Potential Exploit Path:**
  1. Submit any work item without the `complexity` field.
  2. Route via full-review path → item enters `proposed`.
  3. `POST /api/work-items/{id}/assess` → domain expert returns `NeedsClarification` (no complexity).
  4. Pod lead aggregates → returns `NeedsClarification` → `targetStatus = rejected`.
  5. Item is now rejected with no API path to re-submit (Rejected → Backlog transition exists in types but no endpoint handles it).

- **Red Team Handoff Notes:**
  - Create item without `complexity`. Route → assess. Confirm final status is `rejected` with change history showing `NeedsClarification` notes.
  - Attempt to re-route a rejected item (expect 400 "Must be in backlog status").
  - This is primarily a business logic DoS — attacker floods system with complexity-less items that fill up rejection queue with no recovery path.

---

### PEN-015: Error Messages Leak Internal State Machine Details

- **Severity:** Low
- **Status:** Theoretical (Requires Dynamic Verification)
- **Target/File:** `Source/Backend/src/routes/workflow.ts` (lines 51–55, 106–111, 162–167)
- **Vulnerability Description:**  
  Error responses from workflow endpoints include the current item status and enumerate valid source statuses in plain text. Example: `"Cannot approve work item in status 'in-progress'. Valid source statuses: proposed, reviewing, routing."` This confirms the full state machine topology to an unauthenticated attacker with no prior knowledge.

- **Potential Exploit Path:**
  1. `POST /api/work-items/{any-id}/approve` on an item in any non-approved state.
  2. Error response reveals: current status, valid transition sources, internal state labels.
  3. Attacker can reconstruct the full state machine by probing all endpoints with items in various states.

- **Red Team Handoff Notes:**
  - Run `/approve` on a `backlog` item and capture the error message.
  - Run `/dispatch` on a `proposed` item — confirm error reveals `"Must be in 'approved' status"`.
  - Map full state machine from error messages alone.

---

## Attack Chain Summary (Priority Chains for Red Team)

### Chain A — Full Takeover (PEN-001 + PEN-004)
No auth → enumerate all items (`?limit=999999`) → read all IDs, descriptions, change history → full data exfil.

### Chain B — Instant Approval Bypass (PEN-001 + PEN-003)
No auth → create item → route with `overrideRoute: "fast-track"` → item is `approved` without assessment → dispatch → item in-progress under attacker's chosen team.

### Chain C — Fake Webhook + Enum Corruption (PEN-002 + PEN-005)
No HMAC check → POST to `/intake/zendesk` with arbitrary `type/priority` strings → corrupt data model → break dashboard aggregation.

### Chain D — Dispatch Gate DoS (PEN-006)
Add legitimate dependency → soft-delete the blocker → target item permanently undispacthable → operational disruption.

### Chain E — Cascade Dispatch Bypass (PEN-003 + PEN-012 + PEN-013)
Fast-track fake blocker to approved → add as dependency → PATCH target type/complexity → reject blocker → cascade auto-dispatches target to manipulated team.

---

## Notes for Red-Teamer

- **All endpoints are unauthenticated** — PEN-001 must be confirmed first; if auth is ever added, re-scope all other findings.
- **In-memory store** — all state resets on server restart; test within a single server session.
- **No CORS middleware** — cross-origin browser attacks may work if the app is served with permissive headers.
- **`/health` endpoint** confirms server is live before beginning tests: `GET http://localhost:3001/health`.
- **State machine flow:** `backlog → routing → proposed → reviewing → approved → in-progress → completed/failed`. Fast-track: `backlog → approved` (via PEN-003).

---

*Generated by pen_tester agent | TheGuardians security pipeline*
