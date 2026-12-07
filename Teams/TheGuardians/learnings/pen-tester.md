# Pen Tester — Learnings

<!-- Updated after each Guardian run. Record attack surfaces unique to this codebase, auth patterns, IDOR-prone routes, logic flaw hotspots. -->

## Run: 2026-12-07

### Architecture Profile
- Express.js backend, in-memory Map store (no persistent DB) — state fully resets on server restart.
- No authentication or authorization middleware anywhere in the codebase.
- Shared enum types in `Source/Shared/types/workflow.ts` — route handlers validate enums, but **intake endpoints do not**.
- IDs: `generateId()` / `generateDocId()` from `Source/Backend/src/utils/id.ts` — check format before IDOR attempts.

### Attack Surface Hotspots
- **`/api/intake/zendesk` and `/api/intake/automated`** — no HMAC/auth, no enum validation on `type`/`priority`. Primary injection entry points.
- **`/api/work-items/:id/route`** — `overrideRoute` body param bypasses entire assessment pod with no privilege check. Highest-value single call for state machine bypass.
- **`/api/work-items?limit=`** — no max limit; full enumeration in one call.
- **`/metrics`** — publicly exposes all Prometheus counters with operational labels.

### Logic Flaw Patterns
- **Soft-delete + dependency deadlock:** Soft-deleting a blocker item makes `computeHasUnresolvedBlockers` treat it as unresolved (findById returns undefined => `!blocker` = true). Dependents become permanently blocked with no recovery path.
- **NeedsClarification => Rejected collapse:** Assessment pod maps `NeedsClarification` to `Rejected` status. Combined with unauthenticated route override, items can skip clarification entirely.
- **NaN pagination:** `parseInt("abc", 10) = NaN` causes `totalPages: NaN` and `data: []` — silently hides all items.

### State Machine Notes
- `VALID_STATUS_TRANSITIONS[Routing]` includes `Approved` — the transient routing state is reachable by the `/approve` endpoint. Race window is tight but theoretically exploitable.
- `Completed` and `Failed` items have no terminal state enforcement at the PATCH layer — `blockedBy` can be set on completed items.
