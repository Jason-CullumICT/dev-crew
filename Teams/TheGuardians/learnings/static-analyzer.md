# Static Analyzer — Learnings

<!-- Updated after each Guardian run. Record false-positive patterns, CWE patterns specific to this codebase, files to always prioritise. -->

## Run: 2026-12-07

### Tool Availability
- `gitleaks`: **NOT INSTALLED** — fall back to LLM pattern scan for secrets
- `semgrep`: **NOT INSTALLED** — fall back to LLM pattern scan for SAST patterns
- `uuid` library used for ID generation (safe, no Math.random for tokens)

### Known False Positives (None so far)

### Codebase-Specific Notes

**Tech Stack**: TypeScript + Express.js (Backend), React + Vite (Frontend), in-memory store (no DB)

**Files to always prioritise:**
- `Source/Backend/src/app.ts` — CORS, middleware, security headers setup
- `Source/Backend/src/routes/workflow.ts` — multiple catch blocks, error message leakage
- `Source/Backend/src/routes/intake.ts` — webhook endpoints (no HMAC validation)
- `Source/Frontend/src/pages/DebugPortalPage.tsx` — iframe without sandbox

**Confirmed Real Issues Found This Run:**
1. Zero authentication on all API routes (CWE-306) — the entire API is unauthenticated
2. `workflow.ts` catch blocks return raw `err.message` to HTTP 500 clients (CWE-209) — lines 62, 89, 140, 207, 294, 350, 370
3. No pagination limit cap — `limit=999999` will dump all in-memory items (CWE-770)
4. `/metrics` Prometheus endpoint exposed with no auth (CWE-200)
5. Intake webhooks have no HMAC/signature validation (CWE-345)
6. No security headers (helmet/CSP/HSTS etc.) (CWE-693)
7. `DebugPortalPage.tsx` iframe lacks `sandbox` attribute

**Patterns that reliably signal real issues in this codebase:**
- `res.status(500).json({ error: message })` where `message` is from `err.message` — real CWE-209
- `parseInt(req.query.X as string, 10)` without upper-bound validation — real CWE-770
- Absence of any `cors(`, `helmet(`, `authenticate(` calls in app.ts — real CWE-306/693

**Safe to skip:**
- `Source/Backend/src/utils/id.ts` — uses uuid v4, no weak PRNG
- `errorHandler.ts` — the global handler correctly returns generic message
- `Source/Backend/tests/` — test fixtures, no production secrets
