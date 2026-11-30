# Static Analyzer — Learnings

<!-- Updated after each Guardian run. Record false-positive patterns, CWE patterns specific to this codebase, files to always prioritise. -->

## Run: 2026-11-30

### CLI Tool Availability
- **gitleaks**: NOT INSTALLED (exit 127) — fall back to LLM pattern scan every run
- **semgrep**: NOT INSTALLED — fall back to LLM pattern scan every run
- No `.env` or Dockerfile in `Source/` to scan; only platform/portal Dockerfiles exist and are out of scope

### Codebase Characteristics
- **Stack**: Express + TypeScript (backend), React + Vite (frontend), in-memory Map store (no database)
- **Auth**: NONE — zero auth middleware anywhere in the backend. All API endpoints are publicly accessible by design currently.
- **Source dirs**: `Source/Backend/src/`, `Source/Frontend/src/`, `Source/Shared/types/`
- **No hardcoded secrets** found in first-party source (`.env.example` is in `platform/` — out of SAST scope)
- **No dangerous API usage** (no eval, exec, shell injection, dangerouslySetInnerHTML, unsafe deserialization found)
- **Logger**: Custom structured logger to stdout — does NOT write `err.stack` to client (errorHandler is correct); but route-level catch blocks send `err.message` to clients

### Reliable Signal Patterns in This Codebase
- Intake routes (`routes/intake.ts`) skip enum validation — always check new intake endpoints
- Pagination `limit` has no max cap across all list endpoints — check every new paginated route
- Route-level `catch` blocks expose `err.message` to clients — endemic pattern, not a one-off

### Known Non-Issues (False Positive Candidates)
- `changeHistory.ts` logs `oldValue`/`newValue`: not PII — workflow metadata only
- `DebugPortalPage.tsx` iframe HTTP URL is `localhost:4200` default (dev only); VITE_PORTAL_URL set at build time — not runtime injection
- `$RANDOM | md5sum` in CI branch name: low severity, branch names don't require crypto randomness
- Search route (`/api/search`) is intentionally unimplemented — documented in test file header
- `uuid` v4 (from `uuid` npm package) used for IDs — cryptographically strong, not a finding

### Files to Always Prioritise
1. `Source/Backend/src/app.ts` — middleware chain, auth (or lack thereof), route registration
2. `Source/Backend/src/routes/intake.ts` — webhook entry points with least validation
3. `Source/Backend/src/middleware/errorHandler.ts` — error info exposure
4. Any new route files for auth middleware, input validation, rate limiting
