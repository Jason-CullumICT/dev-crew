---

## Static Analyzer Results

### Tools Run
- **gitleaks:** [TOOL UNAVAILABLE] — fell back to LLM pattern scan; **0 hardcoded secrets found**
- **semgrep:** [TOOL UNAVAILABLE] — fell back to LLM pattern scan; **8 findings**
- **npm postinstall scripts:** Clean — no suspicious lifecycle hooks in backend `package.json`

---

### SAST-001: No Authentication on Any API Endpoint
- **Severity:** High
- **CWE:** CWE-306 (Missing Authentication for Critical Function)
- **File:** `Source/Backend/src/app.ts:1-54`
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
- **Description:** The Express application mounts all routes with zero authentication or authorization middleware. Any client can create, update, delete, approve, reject, dispatch work items, trigger status transitions, and drain the full work-item list — all without providing any credential. There is no JWT verification, session check, API key validation, or any other gate anywhere in `Source/`.
- **Remediation:** Add an authentication middleware (JWT `Bearer` token or API key validation) before all `/api/*` routers. Apply an authorization layer to enforce role-based access on mutation endpoints (approve, reject, dispatch). Consider `express-jwt` or a custom middleware that validates `Authorization: Bearer <token>` headers.
- **Handoff:** [HANDOFF → pen-tester] — pen-tester should attempt all state-machine bypass objectives without any credential and confirm full access.

---

### SAST-002: Internal Error Messages Returned to HTTP Clients (500 Responses)
- **Severity:** High
- **CWE:** CWE-209 (Information Exposure Through an Error Message)
- **File:** `Source/Backend/src/routes/workflow.ts:62, 89, 140, 207, 294, 350, 370`
- **Code Snippet:**
  ```typescript
  } catch (err: unknown) {
    const message = err instanceof Error ? err.message : 'Internal server error';
    logger.error({ msg: 'Route action failed', error: message, workItemId: req.params.id });
    res.status(500).json({ error: message });  // ← raw err.message to client
  }
  ```
- **Description:** Every `catch` block in `workflow.ts` (7 occurrences: route, assess, approve, reject, dispatch, dependencies, readiness) returns the raw `err.message` string directly to the HTTP client in a JSON `500` body. If a downstream service, store, or library throws an error containing file paths, internal state descriptions, stack fragments, or database schema details, those are exposed verbatim. This violates the `always_check: "Error messages leaking stack traces to clients"` policy in `security.config.yml`.
- **Remediation:** Follow the pattern already used in the global `errorHandler.ts` — log the full error internally, but return only a sanitised, generic message to the client:
  ```typescript
  res.status(500).json({ error: 'Internal server error' });
  ```
  Preserve the full `err.message` and `err.stack` in the structured log entry only.

---

### SAST-003: Prometheus `/metrics` Endpoint Unauthenticated and Publicly Accessible
- **Severity:** Medium
- **CWE:** CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor)
- **File:** `Source/Backend/src/app.ts:34-37`
- **Code Snippet:**
  ```typescript
  app.get('/metrics', async (_req, res) => {
    res.set('Content-Type', registry.contentType);
    res.end(await registry.metrics());
  });
  ```
- **Description:** The Prometheus scrape endpoint is exposed without any authentication. It leaks internal counter names, label values (team names, item types, sources, dispatch counts), and queue depth metrics. An attacker can fingerprint application behaviour and infer operational details through repeated polling.
- **Remediation:** Restrict `/metrics` to an internal network (via reverse proxy ACL) or add a shared-secret bearer token check. At minimum, add a network-level control so only the Prometheus scraper IP can reach it.

---

### SAST-004: Unbounded Pagination `limit` Parameter — Potential Data Dump
- **Severity:** Medium
- **CWE:** CWE-770 (Allocation of Resources Without Limits or Throttling)
- **File:** `Source/Backend/src/routes/workItems.ts:69-70`, `Source/Backend/src/routes/dashboard.ts:17-18`
- **Code Snippet:**
  ```typescript
  // workItems.ts
  page: req.query.page ? parseInt(req.query.page as string, 10) : 1,
  limit: req.query.limit ? parseInt(req.query.limit as string, 10) : 20,
  ```
- **Description:** Neither route caps the `limit` query parameter. An unauthenticated caller can send `GET /api/work-items?limit=999999` to retrieve all in-memory work items in a single response, bypassing pagination intent and enabling bulk data extraction. `parseInt` also silently accepts negative or NaN values (`limit=-1`, `limit=abc`) which the store handles inconsistently.
- **Remediation:**
  ```typescript
  const rawLimit = parseInt(req.query.limit as string, 10);
  const limit = Number.isFinite(rawLimit) && rawLimit > 0 ? Math.min(rawLimit, 100) : 20;
  ```
  Apply the same cap and sanity check to `page`.

---

### SAST-005: Intake Webhooks Accept Any Caller Without Signature Validation
- **Severity:** Medium
- **CWE:** CWE-345 (Insufficient Verification of Data Authenticity)
- **File:** `Source/Backend/src/routes/intake.ts:11-31, 34-54`
- **Code Snippet:**
  ```typescript
  router.post('/zendesk', (req: Request, res: Response) => {
    const body = req.body;
    // No HMAC/signature verification at all
    if (!body.title || !body.description) { ... }
    const item = store.createWorkItem({ ... });
  ```
- **Description:** Both `/api/intake/zendesk` and `/api/intake/automated` accept and process any POST request with no verification that it originates from a trusted source. Zendesk signs webhook payloads with an HMAC-SHA256 `X-Zendesk-Webhook-Signature` header. Without validating this signature, an attacker can flood the work item queue with arbitrary entries, trigger state machine events, or probe internal behaviour. The `automated` endpoint is especially dangerous as it has no source identity check at all.
- **Remediation:** Validate the Zendesk HMAC signature before processing. For the automated endpoint, require an API key or shared secret in the `Authorization` header. Example for Zendesk:
  ```typescript
  const sig = req.headers['x-zendesk-webhook-signature'];
  const expected = crypto.createHmac('sha256', process.env.ZENDESK_WEBHOOK_SECRET!)
    .update(JSON.stringify(req.body)).digest('base64');
  if (sig !== expected) { res.status(401).json({ error: 'Invalid signature' }); return; }
  ```

---

### SAST-006: No HTTP Security Headers (Missing helmet / CSP / HSTS)
- **Severity:** Medium
- **CWE:** CWE-693 (Protection Mechanism Failure)
- **File:** `Source/Backend/src/app.ts:11-13`
- **Code Snippet:**
  ```typescript
  const app = express();
  app.use(express.json());
  // No helmet(), no CORS policy, no CSP, no X-Frame-Options
  ```
- **Description:** The Express application sets no security-relevant HTTP response headers. Missing headers:
  - `Content-Security-Policy` — allows XSS escalation if the app ever renders HTML
  - `X-Frame-Options` / `frame-ancestors` — allows clickjacking
  - `Strict-Transport-Security` — no HSTS enforcement
  - `X-Content-Type-Options: nosniff` — MIME sniffing attacks
  - No CORS policy at all — any origin can make credentialed requests in a browser context
- **Remediation:** Add `helmet` middleware as the first `app.use()` call, and configure a CORS policy:
  ```typescript
  import helmet from 'helmet';
  import cors from 'cors';
  app.use(helmet());
  app.use(cors({ origin: process.env.CORS_ORIGIN || 'http://localhost:5173' }));
  ```

---

### SAST-007: `DebugPortalPage` iframe Lacks `sandbox` Attribute
- **Severity:** Low
- **CWE:** CWE-1021 (Improper Restriction of Rendered UI Layers)
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx:9-15`
- **Code Snippet:**
  ```tsx
  <iframe
    src={portalUrl}
    style={{ width: '100%', height: '100%', border: 'none' }}
    title="Debug Portal"
  />
  ```
- **Description:** The iframe embeds a URL controlled by the `VITE_PORTAL_URL` environment variable (defaulting to `http://localhost:4200`). Without a `sandbox` attribute the embedded page has full script execution, same-origin access, and form submission capabilities. If the portal URL is ever misconfigured to point to an untrusted origin, the embedded content can break out or perform actions in the host application's context.
- **Remediation:** Add `sandbox="allow-scripts allow-same-origin allow-forms"` and restrict to the minimum permissions required. For a pure debug viewer, `sandbox="allow-scripts"` may be sufficient.

---

### SAST-008: Express `express.json()` Has No Body Size Limit Configured
- **Severity:** Low
- **CWE:** CWE-770 (Allocation of Resources Without Limits)
- **File:** `Source/Backend/src/app.ts:13`
- **Code Snippet:**
  ```typescript
  app.use(express.json());
  ```
- **Description:** `express.json()` defaults to a 100 kB body limit. While this is not unlimited, it is not explicitly documented or enforced by application code. For a CI/CD webhook pipeline, 100 kB is generous enough to allow requests with large payloads that can consume memory disproportionate to the work performed. For webhook endpoints in particular (Zendesk, automated), explicit tight limits are preferable.
- **Remediation:**
  ```typescript
  app.use(express.json({ limit: '10kb' }));
  ```
  Set to the smallest value that accommodates the largest expected legitimate payload.

---

### Summary

| ID | Severity | CWE | Title |
|----|----------|-----|-------|
| SAST-001 | **High** | CWE-306 | No authentication on any API endpoint |
| SAST-002 | **High** | CWE-209 | Internal error messages returned in HTTP 500 responses |
| SAST-003 | Medium | CWE-200 | `/metrics` endpoint publicly accessible |
| SAST-004 | Medium | CWE-770 | Unbounded pagination `limit` enables full data dump |
| SAST-005 | Medium | CWE-345 | Intake webhooks lack signature verification |
| SAST-006 | Medium | CWE-693 | No HTTP security headers (no helmet/CSP/CORS/HSTS) |
| SAST-007 | Low | CWE-1021 | Debug portal iframe has no `sandbox` attribute |
| SAST-008 | Low | CWE-770 | No explicit request body size limit |

**Total:** 8 findings — 2 High, 4 Medium, 2 Low. No hardcoded secrets found. No dangerous code execution patterns (eval/exec/spawn/dangerouslySetInnerHTML). UUID v4 used for ID generation (safe). The global error handler correctly returns a generic message — the issue is limited to `workflow.ts` catch blocks that bypass it.
