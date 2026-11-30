# Pen Tester — Learnings

<!-- Updated after each Guardian run. Record attack surfaces unique to this codebase, auth patterns, IDOR-prone routes, logic flaws found historically. -->

## Run: 2026-11-30

### Architecture Notes
- **In-memory store only** — no database. All state lives in a `Map<string, WorkItem>` in `workItemStore.ts`. Server restart wipes all data. No persistence layer to attack via SQL/NoSQLi.
- **Single Express process** — no worker threads. Node.js event loop is single-threaded; classic race conditions (TOCTOU) are not exploitable in practice, though the architecture has no explicit concurrency protections.
- **No auth layer exists** — not just weak auth; there is literally zero authentication middleware. No login route, no token verification, no session management. Every endpoint is fully open.

### IDOR-Prone Routes
- All routes use UUID `id` from `store.findById()` as the primary key. UUIDs are hard to brute-force, but they are returned in every list/item response, making enumeration trivial after any initial read.
- `docId` (WI-001, WI-002, …) is a sequential counter exposed in all responses — useful for inferring total item count.
- Soft-deleted items are properly gated in both `findById` and `updateWorkItem` — direct IDOR on deleted items is **not viable** through the public API.

### Logic Flaw Hotspots
- **`classifyRoute()` in router.ts** — accepts `overrideRoute` parameter with no runtime validation and no auth guard. Any caller can fast-track any backlog item. This is the highest-value business logic bypass.
- **`runAssessmentPod()` in assessment.ts** — `NeedsClarification` verdict from domain-expert is treated as `Reject` in `targetStatus` computation (binary: only `Approve` → `Approved`, everything else → `Rejected`). Items without `complexity` will always be rejected via this path.
- **`onItemResolved()` in dependency.ts** — called on every reject action. Can trigger mass auto-dispatch if many Approved items are staged as blocked by a single pivot item that then gets rejected.

### Vulnerable Patterns
- Pagination parameters (`page`, `limit`) are not bounded or validated. `limit=-1`, `limit=0`, `page=0` all produce unexpected behaviors rather than validation errors.
- `GET /api/dashboard/queue` has zero pagination — returns all items in full detail in one request.
- Intake webhook (`/api/intake/zendesk`, `/api/intake/automated`) has no HMAC signature or shared-secret verification.

### Missing Backend Route
- Frontend `api/client.ts` calls `GET /api/search?q=...` via `searchItems()`, but NO `/api/search` route is registered in `app.ts`. DependencyPicker typeahead is broken. Watch for future addition of this route — ensure it has auth and input validation when added.

### Key Files for Future Runs
| File | Why |
|------|-----|
| `Source/Backend/src/services/router.ts` | `classifyRoute()` — fast-track bypass logic |
| `Source/Backend/src/services/assessment.ts` | Assessment verdict mapping (NeedsClarification → Reject flaw) |
| `Source/Backend/src/services/dependency.ts` | `onItemResolved()` — cascade dispatch trigger |
| `Source/Backend/src/routes/intake.ts` | Unauthenticated webhook receivers |
| `Source/Backend/src/app.ts` | No auth middleware; also check for new route registrations |
| `Source/Backend/src/store/workItemStore.ts` | Confirm soft-delete gating remains in place |
