# Static Analyzer — Learnings

<!-- Updated after each Guardian run. Record false-positive patterns, CWE patterns specific to this codebase, files to always prioritise. -->

## Run: 2026-12-28

### Tool Availability
- `gitleaks`: **NOT INSTALLED** — always fall back to LLM pattern scan for secrets
- `semgrep`: **NOT INSTALLED** — always fall back to LLM pattern scan for SAST patterns
- Both `gitleaks` and `semgrep` are unavailable in this environment

### No Hardcoded Secrets Found
- No API keys, passwords, tokens, or database URIs in first-party source code
- `platform/.env.example` exists but is out of scope (platform/ is off-limits per CLAUDE.md)
- `process.env.PORT` is the only env var reference in Source/ — safe

### Known False Positive Patterns
- None yet discovered

### Confirmed Real Issues (recurring patterns to watch)
1. **No authentication middleware anywhere in Express app** — entire API is open (CWE-306)
2. **workflow.ts catch blocks**: pattern `res.status(500).json({ error: message })` where `message = err.message` leaks internals (CWE-209). This pattern appears 7+ times across workflow routes.
3. **intake.ts uses `body.type || default` without enum validation** — unlike workItems.ts which validates against `Object.values(WorkItemType)`, the intake webhook skips this check entirely (CWE-20)
4. **Pagination `limit` parameter has no upper bound** — `parseInt(req.query.limit)` with no NaN check and no max cap (CWE-770)
5. **`/metrics` endpoint is unauthenticated** — exposes Prometheus telemetry (CWE-200)
6. **No `helmet` / HTTP security headers** — missing CSP, X-Frame-Options, HSTS, X-Content-Type-Options (CWE-693)

### Files to Always Scan First
- `Source/Backend/src/routes/workflow.ts` — most complex, contains repeated error-leak pattern
- `Source/Backend/src/routes/intake.ts` — webhook entry point, lacks enum validation
- `Source/Backend/src/app.ts` — no auth, no security headers, unprotected /metrics
- `Source/Frontend/src/pages/DebugPortalPage.tsx` — iframe from env var

### Auto-Generated / Safe to Skip
- `Source/Backend/src/models/WorkItem.ts` — pure factory, no user input processing
- `Source/Shared/types/workflow.ts` — type definitions only
- All `*.test.ts` / `*.test.tsx` files — test fixtures, not production code
