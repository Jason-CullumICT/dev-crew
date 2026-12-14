## Static Analyzer Results

### Tools Run
- **gitleaks**: `[TOOL UNAVAILABLE: gitleaks]` — fell back to LLM pattern scan. **0 hardcoded secrets found.**
- **semgrep**: `[TOOL UNAVAILABLE: semgrep]` — fell back to LLM pattern scan for all SAST patterns.

---

### SAST-001: No Authentication or Authorization on Any API Endpoint
- **Severity:** High
- **CWE:** CWE-306 (Missing Authentication for Critical Function)
- **File:** `Source/Backend/src/app.ts:1-54`
- **Code Snippet:**
  ```typescript
  const app = express();
  app.use(express.json());
  app.use('/api/work-items', workItemsRouter);
  app.use('/api/work-items', workflowRouter);
  app.use('/api/dashboard', dashboardRouter);
  app.use('/api/intake', intakeRouter);
  // No auth middleware anywhere
  ```
- **Description:** Zero authentication or authorization middleware is registered on the Express app. Every API endpoint — including state-transition actions (`/route`, `/assess`, `/approve`, `/dispatch`), bulk-replace operations, and the dashboard — is publicly accessible to any caller without credentials. This violates OWASP ASVS Level 2 controls CC6.1/CC6.2.
- **Remediation:** Add an authentication middleware (e.g., JWT `Bearer` token verification or session-based auth) before all `/api` route registrations. Add role-based access checks (`req.user.role`) on privileged state-transition endpoints.
- **Handoff:** `[HANDOFF → pen-tester]` — confirm unauthenticated state-machine bypass and data-exfiltration chains.

---

### SAST-002: Intake Webhooks Lack HMAC Signature Verification
- **Severity:** High
- **CWE:** CWE-345 (Insufficient Verification of Data Authenticity)
- **File:** `Source/Backend/src/routes/intake.ts:11,34`
- **Code Snippet:**
  ```typescript
  router.post('/zendesk', (req: Request, res: Response) => {
    const body = req.body;
    if (!body.title || !body.description) { ... }
    const item = store.createWorkItem({ ... source: WorkItemSource.Zendesk });
  ```
- **Description:** The `/api/intake/zendesk` and `/api/intake/automated` endpoints accept any HTTP POST with a JSON body and immediately create work items. There is no `X-Hub-Signature`, HMAC-SHA256 timestamp check, or shared-secret validation. An attacker can forge work items as if they originated from Zendesk or the automated system, polluting the workflow queue.
- **Remediation:** Validate the Zendesk webhook signature using the shared secret (`X-Zendesk-Webhook-Signature` header) before processing. Reject requests with invalid or missing signatures with HTTP 401. Store the secret in an env var, not in code.

---

### SAST-003: Internal Error Messages Returned to HTTP Clients
- **Severity:** Medium
- **CWE:** CWE-209 (Generation of Error Message Containing Sensitive Information)
- **File:** `Source/Backend/src/routes/workflow.ts:60-62, 87-89, 138-140, 205-207, 292-294`
- **Code Snippet:**
  ```typescript
  } catch (err: unknown) {
    const message = err instanceof Error ? err.message : 'Internal server error';
    logger.error({ msg: 'Route action failed', error: message, ... });
    res.status(500).json({ error: message });  // ← raw err.message to client
  }
  ```
- **Description:** Every catch block in `workflow.ts` returns `err.message` directly in the HTTP response body. Internal exceptions (thrown by services, store operations, or the dependency graph logic) may expose implementation details — stack traces embedded in messages, internal identifiers, service names, or business-logic paths — to any client making these requests.
- **Remediation:** Return a generic `"Internal server error"` string to clients (as the global `errorHandler` already does correctly). Log the full `err.message` server-side only. Only surface sanitized, pre-defined error strings where appropriate.

---

### SAST-004: Missing HTTP Security Headers (No Helmet)
- **Severity:** Medium
- **CWE:** CWE-693 (Protection Mechanism Failure)
- **File:** `Source/Backend/src/app.ts`
- **Description:** The Express application configures no security-related HTTP response headers. Missing headers include:
  - `Content-Security-Policy` — no XSS mitigation for any HTML responses
  - `X-Frame-Options` / `frame-ancestors` CSP directive — clickjacking risk
  - `Strict-Transport-Security` — no HSTS enforcement
  - `X-Content-Type-Options: nosniff` — MIME-sniffing attacks possible
- **Remediation:** Add `helmet` as the first middleware: `app.use(helmet())`. Configure CSP to match the app's actual asset origins. This is a one-line fix that eliminates an entire class of header-related vulnerabilities.

---

### SAST-005: Unbounded Pagination Limit — Potential DoS / Memory Exhaustion
- **Severity:** Medium
- **CWE:** CWE-400 (Uncontrolled Resource Consumption)
- **File:** `Source/Backend/src/routes/workItems.ts:70`, `Source/Backend/src/routes/dashboard.ts:18`
- **Code Snippet:**
  ```typescript
  limit: req.query.limit ? parseInt(req.query.limit as string, 10) : 20,
  ```
- **Description:** The `limit` query parameter is passed directly to the store's `findAll` with no upper-bound validation. A caller can send `GET /api/work-items?limit=999999` to force the server to allocate and serialize the entire in-memory item store in a single response. With sufficient data this causes memory exhaustion. `parseInt` also returns `NaN` for non-numeric input (e.g., `limit=abc`), which is passed to downstream code without a guard.
- **Remediation:** Clamp the limit: `const limit = Math.min(Math.max(1, parseInt(...) || 20), 100)`. Validate that the result is a positive integer before use. Apply the same fix to `dashboard.ts`.

---

### SAST-006: Prometheus `/metrics` Endpoint Is Unauthenticated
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
- **Description:** The Prometheus scrape endpoint is exposed without any access control. It reveals internal operational counters (`workflow_items_created_total`, `workflow_items_dispatched_total`, queue depths, team assignments) and default Node.js process metrics (heap size, GC activity, event loop lag). This information aids an attacker in profiling the system's workload, teams in use, and usage patterns.
- **Remediation:** Restrict this endpoint to scraper IPs via network policy, or add token-based access: check a `Bearer` token against a `METRICS_TOKEN` env var. As an interim, bind the metrics server to `127.0.0.1` only.

---

### SAST-007: `<iframe>` in DebugPortalPage Missing `sandbox` Attribute
- **Severity:** Low
- **CWE:** CWE-1021 (Improper Restriction of Rendered UI Layers or Frames)
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx:9`
- **Code Snippet:**
  ```tsx
  <iframe
    src={portalUrl}
    style={{ width: '100%', height: '100%', border: 'none' }}
    title="Debug Portal"
  />
  ```
- **Description:** The `<iframe>` embedding the debug portal (`VITE_PORTAL_URL`) renders without a `sandbox` attribute, granting the framed content the same origin-level privileges as the parent frame (form submission, script execution, top-level navigation). If `VITE_PORTAL_URL` is set to a third-party or attacker-controlled URL, this enables XSS escalation into the parent application.
- **Remediation:** Add `sandbox="allow-scripts allow-same-origin allow-forms"` (adjust flags to the minimum required). Consider restricting via CSP `frame-src` to the expected portal origin only.

---

### Summary Table

| ID | Title | Severity | CWE |
|----|-------|----------|-----|
| SAST-001 | No authentication on any API endpoint | **High** | CWE-306 |
| SAST-002 | Intake webhooks lack HMAC signature verification | **High** | CWE-345 |
| SAST-003 | Internal error messages returned to clients | **Medium** | CWE-209 |
| SAST-004 | Missing HTTP security headers (no Helmet) | **Medium** | CWE-693 |
| SAST-005 | Unbounded pagination limit (potential DoS) | **Medium** | CWE-400 |
| SAST-006 | Prometheus `/metrics` unauthenticated | **Medium** | CWE-200 |
| SAST-007 | `<iframe>` missing `sandbox` attribute | **Low** | CWE-1021 |

**Totals: 2 High · 4 Medium · 1 Low · 0 hardcoded secrets found**

> **Grade impact (per `security.config.yml`):** 2 High findings puts this at the boundary of Grade A (max 2 High). Remediating SAST-001 and SAST-002 is required to hold an A.
