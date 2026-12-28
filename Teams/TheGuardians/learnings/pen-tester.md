# Pen Tester — Learnings

<!-- Updated after each Guardian run. Record attack surfaces unique to this codebase, auth patterns, IDOR-prone routes, logic flaws found historically. -->

## Run: 2026-12-28

### Architecture Patterns Unique to This Codebase

- **No authentication layer exists anywhere.** The Express app (`app.ts`) has zero auth middleware. Every run should immediately confirm whether this has been patched — it is the root cause of almost all other findings.
- **In-memory Map store** (`workItemStore.ts`). All state is per-process; server restart resets all data. Red-team must work within a single server session.
- **`findById()` returns `undefined` for soft-deleted items.** This is the root cause of PEN-006 (deleted blocker = permanent dispatch block). Any code that calls `findById()` and treats `undefined` as "unresolved" is a business logic DoS vector.
- **`Object.assign(item, updates)` on the in-memory Map reference** means workflow endpoints mutate the item in-place (pushing to `changeHistory` array) before calling `updateWorkItem`. Single-threaded Node.js prevents actual races, but the pattern is fragile.

### IDOR-Prone Routes

- `GET /api/work-items/:id` — no ownership check; UUID-keyed but all IDs returned by unauthenticated list endpoint.
- `POST /api/work-items/:id/approve` — no caller identity; any client can approve any item.
- `POST /api/work-items/:id/dispatch` — same; team can be manipulated via body `team` field OR by PATCH-ing `type/complexity` before dispatch.
- `DELETE /api/work-items/:id` — soft-delete; no auth; anyone can delete any item.

### Business Logic Hotspots

1. **Fast-Track Override** (`workflow.ts` → `router.ts:classifyRoute`) — `overrideRoute: "fast-track"` in route request body immediately approves items. Zero privilege needed.
2. **Cascade Auto-Dispatch on Reject** (`dependency.ts:onItemResolved`) — rejecting a blocker auto-dispatches all Approved dependents. Exploitable by creating a fake blocker, then rejecting it.
3. **Post-Approval PATCH** (`workItems.ts:PATCH`) — no status gate on PATCH. Type/complexity can be changed after approval to manipulate team assignment at dispatch time.
4. **NeedsClarification → Rejected mapping** (`assessment.ts:runAssessmentPod`) — both `Reject` and `NeedsClarification` verdicts map to `targetStatus = Rejected`. Items missing `complexity` are hard-rejected.
5. **No Rejected → Backlog requeue endpoint** — `VALID_STATUS_TRANSITIONS` defines the transition but no endpoint handles it. Rejected items are stuck.

### Entry Points with Highest Attack Surface

| Endpoint | Risk | Why |
|----------|------|-----|
| `POST /api/intake/zendesk` | Critical | No HMAC, no enum validation, creates items as any type |
| `POST /api/intake/automated` | Critical | Same as above |
| `POST /api/work-items/:id/route` | High | `overrideRoute` body param bypasses entire assessment pod |
| `GET /api/work-items` | High | No max `limit`; full data dump with `?limit=999999` |
| `PATCH /api/work-items/:id` | Medium | No status gate; type/complexity manipulable post-approval |
| `POST /api/work-items/:id/dependencies` | Medium | Dependency manipulation enables cascade dispatch abuse |

### Pagination Anti-Patterns

- Both `GET /api/work-items` and `GET /api/dashboard/activity` use raw `parseInt(req.query.page)` with no bounds check.
- Negative `page` values trigger JavaScript's `Array.slice` negative-index behavior, returning items from the tail of the sorted dataset.
- `page=NaN` (non-numeric string) → `NaN` propagates to `slice(NaN, NaN)` → empty array (not an error).

### Soft-Delete Interaction with Dependency System

- Soft-deleted items return `undefined` from `findById()`.
- `computeHasUnresolvedBlockers()` treats `undefined` blocker as unresolved → permanent block.
- `removeDependency()` handles soft-deleted blockers in its cleanup path, but `addDependency()` rejects soft-deleted blockers (throws "not found").
- Key gap: once a blocker is soft-deleted AFTER a dependency link exists, no cleanup removes the stale `blockedBy` entry from the blocked item.

### DocId Enumeration

- `generateDocId()` produces sequential `WI-001`, `WI-002`, etc. Any response field containing docId reveals total item creation count.
- `GET /api/dashboard/activity` returns docIds of soft-deleted items in `workItemDocId` fields (they appear in change history but not in the filtered item list). This is a data-disclosure side channel.
