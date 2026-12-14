# Static Analyzer — Learnings

<!-- Updated after each Guardian run. Record false-positive patterns, CWE patterns specific to this codebase, files to always prioritise. -->

## Run: 2026-12-14

### CLI Tool Availability
- **gitleaks**: NOT installed in this environment — fall back to LLM pattern scan for secrets.
- **semgrep**: NOT installed in this environment — fall back to LLM pattern scan for all SAST patterns.

### False Positives Confirmed
- `errorHandler.ts:6` — `err.stack` appears in a grep for stack-trace-in-response but it is only written to the **server-side logger** (stdout JSON), NOT returned to clients. The response sends a generic `'Internal server error'` string. **Not a client-side exposure issue.** Do not flag this in future runs.

### Real Patterns in this Codebase
- **No auth middleware at all** — The Express app (`src/app.ts`) registers zero authentication or authorization middleware. All API routes are publicly accessible. This is a systematic gap, not an isolated file issue.
- **Intake webhooks (`/api/intake/zendesk`, `/api/intake/automated`) have no HMAC/signature validation** — any caller can inject work items.
- **Internal `err.message` returned to clients in workflow.ts** — the catch blocks in route handlers use `const message = err instanceof Error ? err.message : ...; res.json({ error: message })`. This is distinct from the global errorHandler (which is safe). Affects lines 62, 89, 139, 206, 293, 350 of `src/routes/workflow.ts`.
- **No Helmet / security headers** — no CSP, HSTS, X-Frame-Options anywhere in the backend.
- **No pagination cap** — `limit` query param is taken raw with no upper bound.
- **Prometheus `/metrics` unauthenticated** — exposes counters and default Go/Node process metrics without any auth.
- **iframe in DebugPortalPage lacks `sandbox` attribute** — `src/pages/DebugPortalPage.tsx`.

### Files to Prioritize in Future Runs
1. `Source/Backend/src/app.ts` — central middleware config
2. `Source/Backend/src/routes/workflow.ts` — error leakage pattern
3. `Source/Backend/src/routes/intake.ts` — webhook entry points
4. `Source/Frontend/src/pages/DebugPortalPage.tsx` — iframe security

### Architecture Note
The codebase is an **in-memory only** backend (no DB, no persistence). This reduces SQL-injection and ORM-deserialization risk, but the lack of persistence means all state is lost on restart — which is not a security concern per se, but means there is no audit log durability.
