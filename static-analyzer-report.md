Now let me compile the full SAST report:

---

## Static Analyzer Results

### Tools Run
- **gitleaks**: `[TOOL UNAVAILABLE: gitleaks]` (not installed — exit 127) — fell back to LLM pattern scan for secrets
- **semgrep**: `[TOOL UNAVAILABLE: semgrep]` — fell back to LLM pattern scan for all SAST patterns
- **No hardcoded secrets found** in first-party source via LLM scan; no `.env` files in `Source/` scope

---

### SAST-001: No Authentication or Authorization on Any API Endpoint

- **Severity:** High
- **CWE:** CWE-306 (Missing Authentication for Critical Function)
- **File:** `Source/Backend/src/app.ts:11-44`
- **Code Snippet:**
  ```typescript
  const app = express();
  app.use(express.json());
  // No auth middleware anywhere
  app.use('/api/work-items', workItemsRouter);
  app.use('/api/work-items', workflowRouter);
  app.use('/api/dashboard', dashboardRouter);
  app.use('/api/intake', intakeRouter);
  ```
- **Description:** Every API endpoint — including state-transition actions (approve, reject, dispatch), deletion, and dashboard data — is publicly accessible with zero authentication. Any unauthenticated HTTP client can create, modify, delete work items or trigger workflow transitions. The intake webhook endpoints (`/api/intake/zendesk`, `/api/intake/automated`) are especially exposed as they are designed for external system calls but have no shared-secret or token verification.
- **Remediation:** Add an authentication middleware (JWT, API key, or session) to `app.ts` before the route registrations. For webhook endpoints, implement HMAC signature verification (e.g., verify a `X-Zendesk-Signature` header against a shared secret from env vars). Apply authorization checks within routes for sensitive state transitions.
- **Handoff:** `[HANDOFF → pen-tester]` — Confirm unauthenticated access to all critical endpoints and test for privilege escalation between transitions.

---

### SAST-002: Intake Webhook Routes Accept Arbitrary Enum Values Without Validation

- **Severity:** Medium
- **CWE:** CWE-20 (Improper Input Validation)
- **File:** `Source/Backend/src/routes/intake.ts:22-23`, `45-46`
- **Code Snippet:**
  ```typescript
  // POST /api/intake/zendesk
  const item = store.createWorkItem({
    title: body.title,
    description: body.description,
    type: body.type || WorkItemType.Bug,       // ← no enum validation
    priority: body.priority || WorkItemPriority.Medium,  // ← no enum validation
    source: WorkItemSource.Zendesk,
  });
  ```
- **Description:** The intake routes use `body.type || default` and `body.priority || default` without validating that the supplied value is a member of the respective enum. If a caller sends `type: "malicious-string"`, it is passed directly to `createWorkItem()` and stored. The main `/api/work-items` POST endpoint correctly validates these fields against `Object.values(WorkItemType)` etc. — the intake routes bypass this guard entirely. At runtime there are no TypeScript type guards; the type assertion is compile-time only.
- **Remediation:** Add the same enum validation guards used in `routes/workItems.ts` to both intake handlers:
  ```typescript
  if (body.type && !Object.values(WorkItemType).includes(body.type)) {
    return res.status(400).json({ error: 'Invalid type value' });
  }
  ```
- **Handoff:** None — pure input validation defect.

---

### SAST-003: Unbounded Pagination `limit` Parameter — No Maximum Cap

- **Severity:** Medium
- **CWE:** CWE-400 (Uncontrolled Resource Consumption), CWE-20 (Improper Input Validation)
- **File:** `Source/Backend/src/routes/workItems.ts:69-70`, `Source/Backend/src/routes/dashboard.ts:17-18`
- **Code Snippet:**
  ```typescript
  const pagination = {
    page: req.query.page ? parseInt(req.query.page as string, 10) : 1,
    limit: req.query.limit ? parseInt(req.query.limit as string, 10) : 20,
  };
  const result = store.findAll(filters, pagination);  // slices result.slice(offset, offset+limit)
  ```
- **Description:** No maximum is enforced on `limit`. A caller sending `GET /api/work-items?limit=1000000` forces the server to slice the entire in-memory item set and serialize it in one response. At scale this causes memory and CPU exhaustion. Negative values (`limit=-1`) are also accepted: `slice(0, -1)` silently returns all items except the last. `NaN` inputs (`limit=abc`) are handled correctly by the `|| 20` fallback in `findAll`, but the integer overflow/large-value path is not.
- **Remediation:**
  ```typescript
  const rawLimit = parseInt(req.query.limit as string, 10);
  const limit = Number.isFinite(rawLimit) && rawLimit > 0 ? Math.min(rawLimit, 100) : 20;
  ```
  Apply the same guard in `routes/dashboard.ts`. Also validate that `page` is a positive integer.
- **Handoff:** None.

---

### SAST-004: No HTTP Security Headers (Helmet Not Used)

- **Severity:** Medium
- **CWE:** CWE-693 (Protection Mechanism Failure)
- **File:** `Source/Backend/src/app.ts`
- **Description:** The Express application does not use `helmet` or any equivalent middleware. The following security headers are absent from all responses:
  - `Content-Security-Policy` — XSS mitigation
  - `X-Frame-Options` / `frame-ancestors` CSP directive — clickjacking protection
  - `X-Content-Type-Options: nosniff` — MIME sniffing prevention
  - `Strict-Transport-Security` — HSTS (HTTPS enforcement)
  - `Referrer-Policy` — information leakage on navigation
  - `Permissions-Policy` — browser feature restriction
- **Remediation:**
  ```bash
  npm install helmet
  ```
  ```typescript
  import helmet from 'helmet';
  app.use(helmet());
  ```
  Add to `app.ts` before all route registrations.
- **Handoff:** None.

---

### SAST-005: Route-Level `catch` Blocks Expose Internal Error Messages to Clients

- **Severity:** Medium
- **CWE:** CWE-209 (Generation of Error Message Containing Sensitive Information)
- **File:** `Source/Backend/src/routes/workflow.ts:59-63`, repeated at lines 88-90, 137-140, 203-206, 291-295, 348-351, 368-372
- **Code Snippet:**
  ```typescript
  } catch (err: unknown) {
    const message = err instanceof Error ? err.message : 'Internal server error';
    logger.error({ msg: 'Route action failed', error: message, workItemId: req.params.id });
    res.status(500).json({ error: message });  // ← raw err.message to client
  }
  ```
- **Description:** Every route-level `try/catch` in `workflow.ts` sends `err.message` directly to the client as a 500 response body. This is correct for intentional validation errors thrown by service layer (e.g., `"Work item X not found"`) but means any unexpected exception — including those from future code paths, third-party libraries, or OS-level errors — will expose its raw message string to external callers. The global `errorHandler` middleware correctly returns `'Internal server error'` only; the route-level catches bypass this safeguard. Note: `err.stack` is logged server-side only, which is correct.
- **Remediation:** Distinguish between domain errors (safe to surface) and unexpected errors (must be opaqued). Create a typed `DomainError` class, throw it from services for expected failures, and catch it specially; for all other errors return `'Internal server error'`:
  ```typescript
  if (err instanceof DomainError) {
    res.status(err.statusCode).json({ error: err.message });
  } else {
    logger.error({ msg: 'Unexpected error', err: err instanceof Error ? err.message : err });
    res.status(500).json({ error: 'Internal server error' });
  }
  ```
- **Handoff:** None.

---

### SAST-006: Prometheus `/metrics` Endpoint Publicly Accessible Without Authentication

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
- **Description:** The Prometheus scrape endpoint exposes detailed operational telemetry — counter values by label (source, type, route, team, verdict, event), plus Node.js default metrics: heap memory usage, GC pause times, event loop lag, active handles, and file descriptor counts. This internal observability data should not be reachable by unauthenticated external callers. An attacker gains insight into application volume, team names, and infrastructure characteristics.
- **Remediation:** Restrict `/metrics` to internal/loopback access only, or add token-based authentication:
  ```typescript
  app.get('/metrics', (req, res, next) => {
    if (req.headers['x-metrics-token'] !== process.env.METRICS_TOKEN) {
      return res.status(403).json({ error: 'Forbidden' });
    }
    next();
  }, async (_req, res) => { ... });
  ```
  Alternatively, bind the metrics server to `127.0.0.1` only via a separate port.
- **Handoff:** None.

---

### SAST-007: No Rate Limiting on Any Endpoint

- **Severity:** Medium
- **CWE:** CWE-770 (Allocation of Resources Without Limits or Throttling)
- **File:** `Source/Backend/src/app.ts` (global middleware section)
- **Description:** No rate-limiting middleware is present. Endpoints most at risk:
  - `POST /api/intake/zendesk` and `POST /api/intake/automated` — unauthenticated webhook entry points; a single caller can flood the in-memory store until OOM
  - `POST /api/work-items` — creates items and increments Prometheus counters without bound
  - Any `GET` list endpoint combined with an unbounded `limit` (see SAST-003) compounds the resource consumption
- **Remediation:**
  ```bash
  npm install express-rate-limit
  ```
  ```typescript
  import rateLimit from 'express-rate-limit';
  const limiter = rateLimit({ windowMs: 60_000, max: 100 });
  app.use(limiter);
  // Stricter limit for intake endpoints:
  app.use('/api/intake', rateLimit({ windowMs: 60_000, max: 20 }));
  ```
- **Handoff:** `[HANDOFF → pen-tester]` — Verify DoS via intake endpoint flooding under load.

---

### SAST-008: Weak PRNG Used for CI Audit Branch Name Generation

- **Severity:** Low
- **CWE:** CWE-338 (Use of Cryptographically Weak Pseudo-Random Number Generator)
- **File:** `.github/workflows/run-guardians.yml:73`
- **Code Snippet:**
  ```bash
  BRANCH="audit/guardians-${DATE}-$(echo $RANDOM | md5sum | head -c 6)"
  ```
- **Description:** `$RANDOM` is bash's built-in PRNG, seeded from PID and time — not cryptographically random. MD5 is a deprecated hash. While branch names do not require cryptographic entropy, this is a code-quality concern: `$RANDOM` has a 15-bit range (0–32767) giving only ~32K unique suffixes per day, which could cause collisions if multiple pipeline runs happen close together. Additionally MD5 is noted in `security.config.yml always_check` patterns.
- **Remediation:** Use `openssl rand -hex 3` for a cryptographically random 6-hex suffix:
  ```bash
  BRANCH="audit/guardians-${DATE}-$(openssl rand -hex 3)"
  ```
- **Handoff:** None.

---

### SAST-009: `DebugPortalPage` iframe Defaults to Plaintext HTTP URL

- **Severity:** Low
- **CWE:** CWE-319 (Cleartext Transmission of Sensitive Information)
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx:5`
- **Code Snippet:**
  ```typescript
  const portalUrl = import.meta.env.VITE_PORTAL_URL || 'http://localhost:4200';
  ```
- **Description:** The fallback URL is plaintext HTTP. While `localhost` is unencrypted by convention, this pattern could be copied into production configuration or deployed behind a reverse proxy where cleartext traffic within the cluster is undesirable. Additionally there are no `sandbox` or `allow` attributes on the iframe, granting the embedded portal full access (forms, scripts, same-origin navigation).
- **Remediation:** Add a `sandbox` attribute with minimum required permissions, and document that `VITE_PORTAL_URL` must be set to an HTTPS URL in non-localhost environments:
  ```tsx
  <iframe
    src={portalUrl}
    sandbox="allow-scripts allow-same-origin allow-forms"
    style={{ width: '100%', height: '100%', border: 'none' }}
    title="Debug Portal"
  />
  ```
- **Handoff:** None.

---

### Summary Table

| ID | Title | Severity | CWE | File |
|----|-------|----------|-----|------|
| SAST-001 | No authentication on any API endpoint | **High** | CWE-306 | `app.ts` |
| SAST-002 | Intake routes skip enum validation | Medium | CWE-20 | `routes/intake.ts` |
| SAST-003 | Unbounded pagination `limit` (no max cap) | Medium | CWE-400 | `routes/workItems.ts`, `routes/dashboard.ts` |
| SAST-004 | No HTTP security headers (no Helmet) | Medium | CWE-693 | `app.ts` |
| SAST-005 | Raw `err.message` returned to clients in 500 responses | Medium | CWE-209 | `routes/workflow.ts` |
| SAST-006 | `/metrics` endpoint publicly accessible | Medium | CWE-200 | `app.ts` |
| SAST-007 | No rate limiting on any endpoint | Medium | CWE-770 | `app.ts` |
| SAST-008 | Weak PRNG (`$RANDOM`) for CI branch name | Low | CWE-338 | `.github/workflows/run-guardians.yml` |
| SAST-009 | iframe defaults to HTTP URL, no sandbox | Low | CWE-319 | `pages/DebugPortalPage.tsx` |

**Totals:** 1 High · 6 Medium · 2 Low · 0 Critical · **9 findings total**

**Grade indication (per `security.config.yml` grading scale):** 0 Critical, 1 High → **Grade A** threshold is achievable once the High is remediated; current state is **Grade B** (0 critical, 1 high ≤ 6).

---

### Scan Coverage Notes

- **No hardcoded secrets found** in `Source/Backend/`, `Source/Frontend/`, or `Source/Shared/` — API keys and credentials correctly use `process.env` / `import.meta.env`
- **No dangerous API patterns found** — no `eval()`, `Function()`, `child_process.exec`, `dangerouslySetInnerHTML`, unsafe XML parsing, or unsafe deserialization
- **No weak crypto found** in first-party code — `uuid` v4 is used for IDs (cryptographically strong), no MD5/SHA1/DES in source
- **No unvalidated redirects found** — all `navigate()` calls in frontend use static path strings or server-returned IDs within the same SPA routing tree
- **No shell command injection surface** — no `exec`/`spawn` with request-controlled input anywhere in source
- `[TOOL UNAVAILABLE: gitleaks]` — secret scanning relied on LLM pattern matching
- `[TOOL UNAVAILABLE: semgrep]` — all SAST patterns matched via LLM analysis
