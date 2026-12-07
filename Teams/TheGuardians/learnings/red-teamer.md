# Red Teamer — Learnings

<!-- Updated after each Guardian run. Record successful exploit chains, endpoints that responded to probing, objective patterns that worked, dead ends to skip. -->

## Run: 2026-12-07

### Critical Discovery: Codebase Mismatch
- **Attack Surface Map targets `Source/Backend/`** (work-items, intake, workflow routes — `POST /api/work-items/:id/route`, `/api/intake/zendesk`, etc.)
- **Ephemeral test container (`docker-compose.test.yml`) runs `portal/Backend/`** — a completely different app with `/api/feature-requests`, `/api/bugs`, `/api/cycles`, `/api/pipeline-runs`, `/api/team-dispatches`, `/api/learnings`, `/api/search`
- Always confirm actual routes by reading the entry point (`portal/Backend/src/index.ts`) before attempting any PEN-ID chains verbatim.

### Successful Exploit Chains
1. **Full auth bypass**: `POST /api/feature-requests` with no headers → 201 Created. No auth middleware exists (`grep -rn "auth\|jwt\|requireAuth" portal/Backend/src/` returns zero hits).
2. **State machine bypass**: `POST /api/feature-requests` → `PATCH /:id {"status":"voting"}` → `POST /:id/force-approve {"comment":"..."}` → item approved with 0 votes and no credentials.
3. **Full data dump**: `GET /api/feature-requests` returns ALL records; `limit` and `page` params ignored — `listFeatureRequests(db,{status,source})` has no pagination.
4. **Bug lifecycle manipulation**: `POST /api/bugs/:id/triage` → `PATCH {"status":"in_development"}` → `POST /api/bugs/:id/resolve` → `POST /api/bugs/:id/close` — entire lifecycle unauthenticated.
5. **Soft-delete ghost dependency**: Create FR_A, link FR_B blocked-by FR_A, delete FR_A → FR_B shows `{title:"Unknown",status:"unknown"}` blocker. Ghost dep is removable via `POST /:id/dependencies {"action":"remove","blocker_id":"<deleted-id>"}` if the deleted ID is known.
6. **Metrics leak**: `GET /metrics` returns 35KB Prometheus output with route/method/status_code histograms, no auth.

### Dead Ends / Mitigations Present in portal/Backend
- **Enum validation works**: `POST /api/bugs` with `severity: "APOCALYPTIC"` → 400 `Invalid severity`. `POST /api/feature-requests` with `priority: "URGENT"` → 400 `Invalid priority`.
- **FSM transitions enforced via PATCH handler**: invalid status transitions return `Invalid status transition: X → Y. Allowed: [...]`.
- **CORS is configured**: `Origin: http://evil.example.com` gets no `Access-Control-Allow-Origin` back (only whitelisted `http://localhost:5173` gets the header).
- **Hard-delete is true delete** (not soft): deleted items return 404 on GET and PATCH — no post-delete modification possible.

### Endpoints That Responded to Probing
- `GET /api/feature-requests` — no auth, returns all, no pagination
- `POST /api/feature-requests` — no auth, creates item
- `PATCH /api/feature-requests/:id` — no auth, updates status/fields with FSM validation
- `POST /api/feature-requests/:id/force-approve` — no auth, approves with no votes
- `POST /api/feature-requests/:id/dependencies` — no auth, add/remove blockers
- `GET /api/feature-requests/:id/ready` — no auth, shows unresolved blockers
- `GET /api/bugs` / `POST /api/bugs` — no auth
- `POST /api/bugs/:id/triage`, `resolve`, `close` — no auth
- `GET /api/search?q=...` — cross-entity search, no auth
- `GET /metrics` — Prometheus dump, no auth
- `DELETE /api/feature-requests/:id` — no auth, permanent delete
