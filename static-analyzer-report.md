## Static Analyzer Results

---

### Tools Run
- **gitleaks:** `[TOOL UNAVAILABLE: gitleaks]` — LLM pattern scan performed instead → **0 secrets found**
- **semgrep:** `[TOOL UNAVAILABLE: semgrep]` — LLM pattern scan performed instead → **6 findings**
- **npm postinstall scripts:** Clean — no suspicious lifecycle scripts in `package.json`

---

### SAST-001: No Authentication on Any API Endpoint

- **Severity:** High
- **CWE:** CWE-306 (Missing Authentication for Critical Function)
- **File:** `Source/Backend/src/app.ts:22-31`
- **Code Snippet:**
  ```typescript
  app.use('/api/work-items', workItemsRouter);   // No auth middleware
  app.use('/api/work-items', workflowRouter);    // No auth middleware
  app.use('/api/dashboard', dashboardRouter);    // No auth middleware
  app.use('/api/intake', intakeRouter);          // No auth middleware
  ```
- **Description:** Every route in the application — including work item creation, state machine transitions (approve/reject/dispatch), and destructive operations (soft delete) — is completely unauthenticated. Any actor with network access can read all work items, manipulate state machine transitions, dispatch items to teams, or inject work items via the intake webhook. There is no authentication middleware anywhere in the Express app.
- **Remediation:** Add an authentication middleware (e.g., Bearer token / JWT / API key) before any route registration. At minimum, protect mutation endpoints (`POST`, `PATCH`, `DELETE`) and the intake webhook. Example: `app.use('/api', requireAuth)`.
- **Handoff:** `[HANDOFF → pen-tester]` — Active bypass and privilege escalation verification needed.

---

### SAST-002: Internal Error Messages Leaked to HTTP Clients (CWE-209)

- **Severity:** Medium
- **CWE:** CWE-209 (Generation of Error Message Containing Sensitive Information)
- **File:** `Source/Backend/src/routes/workflow.ts:60-62` (and lines 87-89, 138-140, 205-207, 292-294, 349-351, 369-371)
- **Code Snippet:**
  ```typescript
  const message = err instanceof Error ? err.message : 'Internal server error';
  logger.error({ msg: 'Route action failed', error: message, workItemId: req.params.id });
  res.status(500).json({ error: message });   // ← raw err.message sent to client
  ```
- **Description:** Across **7 catch blocks** in `workflow.ts`, the raw JavaScript `Error.message` is forwarded directly to the HTTP 500 response body. If an unexpected error occurs (database error, service call failure, internal bug), the error message — which may contain file paths, internal service names, stack details, or infrastructure hints — will be exposed to the caller. The generic `errorHandler` middleware in `errorHandler.ts` correctly returns `"Internal server error"`, but these route-level catches bypass it.
- **Remediation:** Replace `res.status(500).json({ error: message })` with a generic `res.status(500).json({ error: 'Internal server error' })`. Keep the full `message` in the logger call only. Create a helper: `function handleInternalError(res, message, logger, context) { logger.error(...); res.status(500).json({ error: 'Internal server error' }); }`.

---

### SAST-003: Intake Webhook Accepts Unvalidated Enum Values (CWE-20)

- **Severity:** Medium
- **CWE:** CWE-20 (Improper Input Validation)
- **File:** `Source/Backend/src/routes/intake.ts:22-23` and `:45-46`
- **Code Snippet:**
  ```typescript
  // POST /api/intake/zendesk
  const item = store.createWorkItem({
    title: body.title,
    description: body.description,
    type: body.type || WorkItemType.Bug,       // ← body.type not validated against enum
    priority: body.priority || WorkItemPriority.Medium,  // ← same
    source: WorkItemSource.Zendesk,
  });
  ```
- **Description:** The `/api/intake/zendesk` and `/api/intake/automated` endpoints apply a truthy-fallback for `type` and `priority` (`body.type || default`) without validating against `Object.values(WorkItemType)`. If `body.type` is any non-empty string (e.g., `"malicious-type"`), it is stored verbatim. By contrast, `POST /api/work-items` correctly calls `Object.values(WorkItemType).includes(body.type)` before accepting it. This inconsistency allows the intake webhook to inject invalid/arbitrary enum strings into the in-memory store, breaking display logic, Prometheus metrics label cardinality, and status-machine type checks downstream.
- **Remediation:** Add the same enum guard used in `workItems.ts`:
  ```typescript
  if (body.type && !Object.values(WorkItemType).includes(body.type)) {
    res.status(400).json({ error: 'Invalid type value' });
    return;
  }
  ```
  Apply the same pattern for `priority`.

---

### SAST-004: Unbounded Pagination `limit` Parameter — DoS / NaN (CWE-770 / CWE-20)

- **Severity:** Medium
- **CWE:** CWE-770 (Allocation of Resources Without Limits) + CWE-20 (Improper Input Validation)
- **File:** `Source/Backend/src/routes/workItems.ts:69-70` and `Source/Backend/src/routes/dashboard.ts:17-18`
- **Code Snippet:**
  ```typescript
  page: req.query.page ? parseInt(req.query.page as string, 10) : 1,
  limit: req.query.limit ? parseInt(req.query.limit as string, 10) : 20,
  // No NaN check, no upper bound
  ```
- **Description:** Two issues: **(a)** `parseInt()` without an `isNaN()` guard — if `limit=abc` is passed, `limit` becomes `NaN`, causing `Math.ceil(total / NaN)` → `NaN` and unpredictable slice behavior. **(b)** No upper bound on `limit` — `GET /api/work-items?limit=1000000` will attempt to return every item in memory in a single response, enabling a resource exhaustion denial-of-service. The same applies to `GET /api/dashboard/activity?limit=1000000`.
- **Remediation:**
  ```typescript
  const rawLimit = parseInt(req.query.limit as string, 10);
  const limit = !isNaN(rawLimit) && rawLimit > 0 ? Math.min(rawLimit, 100) : 20;
  const rawPage = parseInt(req.query.page as string, 10);
  const page = !isNaN(rawPage) && rawPage > 0 ? rawPage : 1;
  ```

---

### SAST-005: Prometheus `/metrics` Endpoint Unauthenticated (CWE-200)

- **Severity:** Medium
- **CWE:** CWE-200 (Exposure of Sensitive Information to Unauthorized Actor)
- **File:** `Source/Backend/src/app.ts:34-37`
- **Code Snippet:**
  ```typescript
  app.get('/metrics', async (_req, res) => {
    res.set('Content-Type', registry.contentType);
    res.end(await registry.metrics());
  });
  ```
- **Description:** The Prometheus scrape endpoint is exposed publicly with no authentication. Its output includes operational telemetry: team names (`TheATeam`, `TheFixer`), assessment verdicts, dispatch counts, cycle-detection event counts, and default Node.js metrics (heap size, process uptime, file descriptor counts). This information enables an attacker to map operational capacity, observe workflow throughput, and infer system behavior — constituting an information disclosure risk. Per OWASP ASVS Level 2 CC7.1, monitoring endpoints require access control.
- **Remediation:** Restrict to `localhost`-only binding (if scraped by a sidecar), or add IP allowlist / HTTP Basic Auth middleware. Example: `app.get('/metrics', requireInternalAuth, ...)`.

---

### SAST-006: Missing HTTP Security Headers — No `helmet` (CWE-693)

- **Severity:** Low
- **CWE:** CWE-693 (Protection Mechanism Failure)
- **File:** `Source/Backend/src/app.ts` (entire file — headers not set anywhere)
- **Description:** The Express app does not use `helmet` or manually set any defensive HTTP response headers. Absent headers:
  - `Content-Security-Policy` — no XSS mitigation policy
  - `X-Frame-Options` — API responses could be framed
  - `X-Content-Type-Options: nosniff` — MIME-sniffing not blocked
  - `Strict-Transport-Security` — no HSTS
  - `Referrer-Policy` — no referrer control

  For an API-only backend the risk is lower, but the frontend is served via the same Docker container (`portal/Dockerfile`) and shares the same origin, making these headers relevant to the served application.
- **Remediation:** Add `helmet` as a dependency and register it early:
  ```typescript
  import helmet from 'helmet';
  app.use(helmet());
  ```
  [SEE dependency-auditor] for the helmet package version.

---

### SAST-007: `iframe` `src` Loaded from Env Var Without Validation (CWE-601)

- **Severity:** Low
- **CWE:** CWE-601 (URL Redirection to Untrusted Site — Open Redirect analog for iframe)
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx:5-9`
- **Code Snippet:**
  ```tsx
  const portalUrl = import.meta.env.VITE_PORTAL_URL || 'http://localhost:4200';
  return <iframe src={portalUrl} ... />;
  ```
- **Description:** The iframe `src` is sourced from a Vite build-time environment variable with no protocol or domain validation. If `VITE_PORTAL_URL` is set to `//attacker.com` or `https://phishing.example.com`, the iframe will load attacker-controlled content in the application shell. While build-time env vars are developer-controlled (not runtime user input), misuse during deployment pipeline or `.env` file compromise could embed malicious frames.
- **Remediation:** Validate the URL before use:
  ```tsx
  const rawUrl = import.meta.env.VITE_PORTAL_URL || 'http://localhost:4200';
  const allowedHosts = ['localhost'];
  let portalUrl = 'http://localhost:4200';
  try {
    const u = new URL(rawUrl);
    if (allowedHosts.includes(u.hostname)) portalUrl = rawUrl;
  } catch {}
  ```

---

### Summary

| ID | Severity | CWE | Description |
|----|----------|-----|-------------|
| SAST-001 | **High** | CWE-306 | No authentication on any API endpoint |
| SAST-002 | **Medium** | CWE-209 | Internal error messages leaked in HTTP 500 responses |
| SAST-003 | **Medium** | CWE-20 | Intake webhook: unvalidated `type`/`priority` enum fields |
| SAST-004 | **Medium** | CWE-770/20 | Unbounded pagination `limit` — DoS + NaN |
| SAST-005 | **Medium** | CWE-200 | Prometheus `/metrics` exposed without auth |
| SAST-006 | **Low** | CWE-693 | No HTTP security headers (`helmet` absent) |
| SAST-007 | **Low** | CWE-601 | `iframe` src from env var without URL validation |

**Totals:** High: 1 · Medium: 4 · Low: 2 · Total: 7  
**Grade threshold:** Per `security.config.yml` — 1 High + 4 Medium = **B** (≤2 High, ≤6 Medium)
