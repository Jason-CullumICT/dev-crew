## Attack Surface Map Complete

The white-box static analysis is done. Here's what was found and handed off to the red-teamer:

---

### Summary: 15 Findings Across All Severity Levels

**Critical (2)**
- **PEN-001** — Zero authentication on every endpoint. No middleware, no JWT, no session. Every action is open to any HTTP client.
- **PEN-002** — `POST /:id/route` accepts `overrideRoute: "fast-track"` with no auth, instantly bypassing the entire assessment pod and jumping an item from `backlog` → `approved` in one call.

**High (4)**
- **PEN-003** — Unauthenticated manual approve via `POST /:id/approve`; covers `proposed`, `reviewing`, and `routing` → `approved` transitions.
- **PEN-004** — Intake webhooks (`/api/intake/zendesk`, `/api/intake/automated`) have no HMAC or shared-secret verification — anyone can inject fake work items as Zendesk origin.
- **PEN-005** — `?limit=999999999` on the list endpoint is unbounded; full data dump in one request. Dashboard queue endpoint has no pagination at all.
- **PEN-006** — Assessment can be re-triggered unlimited times on `reviewing`-state items, growing the `assessments` array without bound.

**Medium (6)** including business logic flaws:
- **PEN-007** — `NeedsClarification` verdict is silently treated as a hard `Reject`, permanently discarding items that only need more info.
- **PEN-008** — Invalid `overrideRoute` string corrupts the item's `route` field with an arbitrary non-enum value.
- **PEN-009** — `/metrics` Prometheus endpoint exposed without auth.
- **PEN-010** — `/api/dashboard/queue` returns all items in full with no pagination.
- **PEN-011** — Mass cascade auto-dispatch: reject one "pivot" item to simultaneously dispatch all dependent Approved items.
- **PEN-012** — Negative/zero pagination parameters produce unexpected behaviors rather than validation errors.

**Low (3)**: Missing search route, sequential enumerable docIDs, no CORS policy.

The artifact is at `Teams/TheGuardians/artifacts/attack-surface-map.md` with full exploit paths, payloads, and red-team handoff notes for each finding.
