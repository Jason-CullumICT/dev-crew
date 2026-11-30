# Red Teamer — Learnings

<!-- Updated after each Guardian run. Record successful exploit chains, endpoints that responded to probing, objective patterns that worked, dead ends to skip. -->

## Run: 2026-11-30

### Critical Discovery: Target Mismatch
- The pen-tester analyzed `Source/Backend/` but the actual service running in `docker-compose.test.yml` is `portal/Backend/`
- Always verify the actual running service by checking `/health` response format, then cross-reference `docker-compose.test.yml` → `build.context` to identify the actual source directory
- `portal/Backend` uses SQLite (better-sqlite3), not an in-memory store
- Routes in portal: `/api/feature-requests`, `/api/bugs`, `/api/cycles`, `/api/learnings`, `/api/features`, `/api/pipeline-runs`, `/api/search`, `/api/team-dispatches`, `/api/dashboard/summary`

### Confirmed Exploit Chains

#### Chain A: Feature Request State Machine Bypass (CRITICAL)
1. `POST /api/feature-requests` → FR created with `status=potential` (no auth)
2. `PATCH /api/feature-requests/:id` with `{"status":"voting"}` → moves to voting (no auth, skips voting trigger)
3. `POST /api/feature-requests/:id/force-approve` → `status=approved`, `votes=[]` (no auth, no vote majority needed)
- **Result**: Feature approved with zero votes, zero credentials

#### Chain B: Development Cycle Bypass (CRITICAL)
1. `POST /api/cycles` → creates cycle with `status=spec_changes` (no auth)
2. `POST /api/cycles/:id/complete` → immediately completes with no work (no auth)
- **Cascade**: Completing the cycle auto-resolves the linked work item (bug/FR)
- **Secondary cascade**: Creates a `learning` record marking it as "successfully completed"

#### Chain C: Unbounded Data Dump
- `GET /api/feature-requests?limit=999999999` → dumps all records
- `GET /api/feature-requests?page=0` → returns ALL records (page=0 edge case)
- `GET /api/feature-requests?page=-1` → returns ALL records (negative page dumps all)
- `GET /api/feature-requests?limit=0` → returns `{}` (malformed response, no data, no error)

### Dead Ends
- SQL injection in `/api/search?q=` — search is in-memory JavaScript filter, not SQL query. Not injectable.
- Soft-deleted items — properly return 404, cannot be accessed or modified
- Circular dependency creation — properly detected and rejected (409)
- Self-dependency — properly rejected (409)
- Retrigger on approved FR — properly rejected (must be in voting state)
- CORS origin reflection — NOT vulnerable; `Access-Control-Allow-Origin` header is NOT returned for non-whitelisted origins (attacker origin gets no ACAO header)
- Vote stuffing — `/vote` endpoint requires item in `potential` status, once voting is triggered it moves to `voting` and direct vote POSTs fail

### Useful Endpoints
- `/health` — always returns 200, useful for liveness check (`{"status":"ok","timestamp":"..."}`)
- `/metrics` — Prometheus metrics, unauthenticated (mostly Node.js runtime metrics in portal, no domain metrics)
- `/api/dashboard/summary` — returns counts by status grouped (no auth)
- `/api/pipeline-runs` — exposes active pipeline run IDs and status
- `/api/learnings` — exposes retrospective content from completed cycles

### ID Pattern
- Feature requests: `FR-NNNN` (sequential 4-digit, zero-padded)
- Bugs: `BUG-NNNN`
- Cycles: `CYCLE-NNNN`
- Pipeline runs: `RUN-NNNN`
- All enumerable via brute-force from 0001 upward
