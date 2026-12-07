## Red Team Report — `portal/Backend` on `http://localhost:3001`

**Date:** 2026-12-07 | **Environment:** Ephemeral Docker (`docker-compose.test.yml`) | **Grade Impact:** F

---

### ⚠️ Architecture Mismatch Discovered First

The Attack Surface Map was generated against `Source/Backend/` (a workflow app with `/api/work-items`, `/api/intake`, `/api/work-items/:id/route`). The ephemeral test container runs **`portal/Backend/`** — a different application (`/api/feature-requests`, `/api/bugs`, `/api/cycles`, etc.). The root vulnerability class (zero authentication) is confirmed in both. All exploits below were executed live against the running container.

---

### Confirmed Breaches (6 of 7 chains)

| ID | Title | Severity | Objective | Status |
|----|-------|----------|-----------|--------|
| RED-001 | Complete Auth Absence — All Endpoints Publicly Writable | **Critical** | Auth bypass | ✅ Confirmed |
| RED-002 | State Machine Bypass: potential→voting→approved, 0 votes, no auth | **Critical** | Bypass FSM | ✅ Confirmed |
| RED-003 | Full Data Enumeration — No Pagination on Any List Endpoint | **High** | Enumerate all | ✅ Confirmed |
| RED-004 | /metrics Intel Leak Without Auth (35KB Prometheus dump) | **High** | Recon | ✅ Confirmed |
| RED-005 | Ghost Dependency Deadlock via Soft-Delete | **High** | FSM corruption | ⚠️ Partial |
| RED-006 | Unauthenticated Full Bug Lifecycle Manipulation | **High** | FSM bypass | ✅ Confirmed |
| RED-007 | Unauthenticated Bulk Injection Flood (no HMAC, no rate-limit) | **High** | Data poisoning | ✅ Confirmed |

---

### Critical Proof-of-Concepts

**1. Force-approve with zero votes, zero credentials:**
```bash
curl -X POST http://localhost:3001/api/feature-requests -d '{"title":"...","description":"..."}' → FR-0001
curl -X PATCH http://localhost:3001/api/feature-requests/FR-0001 -d '{"status":"voting"}'
curl -X POST http://localhost:3001/api/feature-requests/FR-0001/force-approve -d '{"comment":"..."}'
# Result: {"status":"approved","votes":[],"human_approval_approved_at":"2026-12-07T13:02:04.353Z"}
```

**2. Ghost blocker deadlock:**
```bash
# After linking FR-0015 → FR-0014 and deleting FR-0014:
GET /api/feature-requests/FR-0015/ready
# → {"ready":false,"unresolved_blockers":[{"item_id":"FR-0014","title":"Unknown","status":"unknown"}]}
```

**3. Full data dump (no pagination enforced):**
```bash
GET /api/feature-requests  # Returns ALL 14 records; limit/page params ignored
GET /api/bugs              # Returns ALL 6 records
GET /api/search?q=anything # Cross-entity results, no auth
```

---

### Mitigations Already Present (not broken)
- Enum validation works (invalid severity/priority/status values rejected)
- CORS correctly restricts non-whitelisted origins
- FSM transition graph is enforced on PATCH (but bypassed via force-approve)
- Hard-delete is permanent (no post-delete modification possible)

---

### Top Recommendations
1. **Add global auth middleware** — JWT Bearer token before all `/api/*` routes
2. **Gate state-machine mutation endpoints** — `/force-approve`, `/triage`, `/resolve`, `/close` require authenticated admin/reviewer role
3. **Implement server-side pagination** — enforce `MAX_LIMIT` (e.g., 100) on all list queries
4. **Restrict `/metrics`** — bind to localhost-only or require bearer token
5. **Cascade cleanup on delete** — remove deleted items from all `blocked_by` lists on hard-delete

Full evidence appended to `Teams/TheGuardians/artifacts/attack-surface-map.md` under `## Red Team Results`.
