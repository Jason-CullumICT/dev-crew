# Red Teamer — Learnings

<!-- Updated after each Guardian run. Record successful exploit chains, endpoints that responded to probing, objective patterns that worked, dead ends to skip. -->

## Run: 2026-12-14

### Critical Discovery: Target Mismatch
- **The pen-tester analyzes `Source/Backend/`** but the actual running test target is the **portal backend** (`portal/` directory, served in `docker-compose.test.yml` as the `dev-crew-portal` container).
- Always probe the actual running service first. The source code at `Source/Backend/` is NOT what runs on port 3001.
- To inspect the live code: `docker exec dev-crew-portal-1 cat /app/Backend/src/index.ts`
- The portal backend has routes: `/api/feature-requests`, `/api/bugs`, `/api/cycles`, `/api/team-dispatches`, `/api/search`, `/api/pipeline-runs`, `/api/learnings`, `/api/dashboard`, `/api/orchestrator` (proxy)

### Health Check Path
- The backend health endpoint is `GET /health` (returns `{"status":"ok","timestamp":"..."}`)
- The initial `curl -sf http://localhost:3001/` returns 404 (no root route) — use `/health` to confirm liveness

### Confirmed Vulnerabilities (All Dynamically Verified)

#### Authentication
- Zero authentication middleware exists. All endpoints respond to unauthenticated requests.
- No auth.ts in `middleware/` directory. Routes use no `authenticateJWT` or similar guards.
- **Every** endpoint (read and write) is fully public.

#### State Machine Bypass
- Feature requests: PATCH `{"status":"voting"}` directly bypasses the AI-vote trigger. Then `POST /:id/force-approve` succeeds with no auth.
- Bugs: PATCH accepts `in_development` directly (bypasses assignment flow). Triage → PATCH to in_development → resolve → close all work without credentials.
- Status values accepted by PATCH: `reported, triaged, in_development, resolved, closed, pending_dependencies, duplicate, deprecated` (bugs), `potential, voting, approved, rejected, in_development, completed` (FR)

#### Pagination
- `limit` query parameter has no effect in feature-requests route — all items always returned
- Do not test with large datasets expecting memory exhaustion — the SQLite backend is resilient

#### Soft-Delete Blocker DoS
- Confirmed: deleting a blocker leaves dependency reference as `{title:"Unknown", status:"unknown"}`
- No recovery API exists — dependency can be added back manually but deleted item cannot be referenced
- The `/ready` endpoint leaks the existence (and ID) of soft-deleted items via the `unresolved_blockers` array

#### Stored XSS
- `POST /api/team-dispatches` accepts `actions_url` with any protocol including `javascript:` and `file://`
- No URL validation server-side — stored verbatim in SQLite and returned in API responses
- Portal UI renders this as a clickable link — stored XSS confirmed at the data layer

#### Metrics Recon
- `GET /metrics` unauthenticated → reveals full HTTP request history via `http_requests_total` Prometheus counter
- Leaks: all probed routes, their status codes, all state transitions, server memory/CPU

### Dead Ends
- **Prototype pollution**: JSON with `__proto__` and `constructor.prototype` fields accepted (201), but `({}).isAdmin` remains undefined server-side — SQLite's JSON serialization drops prototype chains
- **Race conditions on force-approve**: SQLite serializes writes — concurrent requests don't double-transition state; only first request succeeds
- **ReDoS on search**: search uses `String.includes()`, not `RegExp(q)` — no ReDoS surface
- **Orchestrator SSRF**: `GET /api/orchestrator/*` → 502 in test environment (orchestrator not running); surface exists but cannot be exercised

### Key Endpoints for Future Runs
| Endpoint | Method | Finding |
|----------|--------|---------|
| `/api/feature-requests` | POST | Unauthenticated injection |
| `/api/feature-requests/:id` | PATCH | Direct status override |
| `/api/feature-requests/:id/force-approve` | POST | Admin action, no auth |
| `/api/feature-requests/:id/deny` | POST | Admin action, no auth |
| `/api/bugs/:id/triage` | POST | Privileged, no auth |
| `/api/bugs/:id/resolve` | POST | Privileged, no auth |
| `/api/team-dispatches` | POST | Stored XSS via actions_url |
| `/metrics` | GET | Full recon, no auth |
| `/api/orchestrator/*` | ANY | SSRF proxy surface |
