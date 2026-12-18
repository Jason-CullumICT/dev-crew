---

## Quality Oracle Findings

### Spec Coverage: ~10% (Source-targeted plans)

| Plan | Scope | Coverage |
|------|-------|----------|
| self-judging-workflow | Source/ | **13/13 (100%)** ✅ |
| dependency-linking | portal/ | ~88% (but enforcer blind to portal/) |
| dev-workflow-platform | Source/ (future) | 0/32 (0%) |
| orchestrated-dev-cycles | Source/ (future) | 0/17 (0%) |
| dev-cycle-traceability | Source/ (future) | 0/20 (0%) |
| image-upload | Source/ (future) | 0/20 (0%) |
| duplicate-deprecated-status | Source/ (future) | 0/15 (0%) |
| orchestrator-cycle-dashboard | Source/ (future) | 0/7 (0%) |

**13 requirements traced to source** (self-judging-workflow plan, which is the full active implementation). **111 requirements in other plans are unstarted** (most are planned future work, not abandoned).

---

### QO-001: Traceability Enforcer Single-Plan Blindspot
- **Severity:** P2
- **Category:** spec-drift
- **File:** `tools/traceability-enforcer.py`
- **Detail:** `python3 tools/traceability-enforcer.py` auto-selects only the **most recently modified** `requirements.md` to enforce against. At present it always targets `Plans/self-judging-workflow/requirements.md` (13 FRs). The other 7 plans with requirements files (totalling 111+ FRs) are **completely invisible to the CI gate**. A team can ship code with zero coverage of `dev-workflow-platform`, `orchestrated-dev-cycles`, or `dev-cycle-traceability` requirements and the gate will PASS.
- **Recommendation:** Either run the enforcer against each plan in sequence (`--file Plans/*/requirements.md` in a loop), or add a `--all-plans` flag that aggregates all requirements files and reports per-plan coverage.

---

### QO-002: FR Number Namespace Collision
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Plans/image-upload/requirements.md:9`, `Plans/orchestrator-cycle-dashboard/requirements.md:19`
- **Detail:** `FR-070` is defined **twice** for entirely different requirements — once as "Add ImageAttachment shared type" (image-upload plan) and again as "Create OrchestratorCyclesPage" (orchestrator-cycle-dashboard plan). The same collision likely extends to FR-071–FR-076. Any `grep -rn "Verifies: FR-070" Source/` will return false positives, making spec drift analysis unreliable.
- **Recommendation:** Adopt plan-scoped FR prefixes. Rename image-upload IDs to `FR-IMG-070…` and orchestrator-cycle-dashboard to `FR-OCD-070…`. Update the traceability enforcer to validate unique IDs across plans at registration time.

---

### QO-003: Architecture Violation — Direct Store Access from Route Handlers
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `Source/Backend/src/routes/workItems.ts:12`, `Source/Backend/src/routes/workflow.ts:15`, `Source/Backend/src/routes/intake.ts:4`
- **Detail:** Three route files import `* as store from '../store/workItemStore'` and call store functions (`createWorkItem`, `findById`, `findAll`, `updateWorkItem`, `softDelete`) directly in request handlers. CLAUDE.md architecture rule: *"No direct DB calls from route handlers — use the service layer."* The store is the data-persistence layer for this app. There is no `WorkItemService`; only domain-specific services exist (router, assessment, dependency, dashboard).
- **Recommendation:** Create `Source/Backend/src/services/workItemService.ts` exposing CRUD operations; route handlers call the service, not the store directly. This keeps business invariants (e.g., always tracking changes) in one place.
- **Cross-ref:** TheFixer for implementation

---

### QO-004: Intentionally Failing Test — GET /api/search Not Wired
- **Severity:** P2
- **Category:** untested / spec-drift
- **File:** `Source/Backend/tests/routes/search.test.ts:3-6`
- **Detail:** The file explicitly documents: *"the GET /api/search endpoint is NOT wired into Source/Backend/src/app.ts. These tests document the expected contract and will FAIL until the route is implemented."* `FR-dependency-search` requires a cross-entity typeahead search endpoint. The portal app has it (`portal/Backend/src/routes/search.ts`) but `Source/` does not. The DependencyPicker component in `Source/Frontend` calls this endpoint and will return empty results at runtime.
- **Recommendation:** Implement `GET /api/search?q=` in `Source/Backend/src/routes/` and wire it into `app.ts`. This unblocks the DependencyPicker typeahead.
- **Cross-ref:** TheFixer

---

### QO-005: Dashboard Route Missing Prometheus Metrics
- **Severity:** P3
- **Category:** architecture-violation
- **File:** `Source/Backend/src/routes/dashboard.ts`
- **Detail:** The dashboard route handler logs at `debug` level for all three endpoints but records **zero Prometheus metrics**. CLAUDE.md requires: *"Prometheus-compatible metrics at GET /metrics … When to add a new metric: Domain-significant operations … state transitions."* Dashboard queries aggregate workflow state and are accessed by monitoring tools — they represent domain-significant reads.
- **Recommendation:** Add `dashboardRequestsCounter` or histogram to `metrics.ts`, increment in each dashboard route handler with a `route` label.

---

### QO-006: Frontend Source Files With No Test Coverage (7 files)
- **Severity:** P3
- **Category:** untested
- **File:** `Source/Frontend/src/components/Layout.tsx`, `PriorityBadge.tsx`, `StatusBadge.tsx`, `TypeBadge.tsx`, `Source/Frontend/src/pages/DebugPortalPage.tsx`, `Source/Frontend/src/hooks/useDashboard.ts`, `Source/Frontend/src/hooks/useWorkItems.ts`
- **Detail:** All 7 files were modified in the last 14 days (all files are recently added). None have a corresponding test file in `Source/Frontend/tests/`. The hooks (`useDashboard`, `useWorkItems`) contain non-trivial state management (pagination, filters, API calls, error handling) that is entirely unverified.
- **Recommendation:** Highest priority: add tests for `useWorkItems.ts` and `useDashboard.ts` (data-fetching hooks with filtering/pagination logic). Badge components can be covered with simple snapshot or behavioral tests.

---

### QO-007: Missing portal Seed File (FR-dependency-seed)
- **Severity:** P3
- **Category:** spec-drift
- **File:** `portal/Backend/src/database/` (seed.ts absent)
- **Detail:** `Plans/dependency-linking/requirements.md` status table explicitly marks `FR-dependency-seed` as ❌ Missing: *"No seed.ts file exists in portal/Backend/src/database/."* The seed creates known dependency relationships used for local development and demos. Without it, fresh installs have no dependency data. Confirmed: `portal/Backend/src/database/` contains only `connection.ts` and `schema.ts`.
- **Recommendation:** Create `portal/Backend/src/database/seed.ts` per the spec: idempotent, inserts the 4 dependency relationships on startup if seed items exist.

---

### QO-008: eslint-disable Comments in Production Source
- **Severity:** P4
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/components/DependencyPicker.tsx:82`, `Source/Frontend/src/hooks/useWorkItems.ts:63`
- **Detail:** Two `// eslint-disable-next-line react-hooks/exhaustive-deps` suppressions exist. This lint rule exists to prevent stale closures in hooks. Suppression without documented justification is technical debt.
- **Recommendation:** Audit each suppression — either fix the dependency array or add an inline comment explaining the intentional omission (e.g., `// stale closure intentional: effect must only fire on mount`).

---

### QO-009: Silenced Search Errors Without Logging
- **Severity:** P4
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/components/DependencyPicker.tsx:56-58`
- **Detail:** The `catch` block for search errors explicitly suppresses the error with no log call: `// Search errors are intentionally suppressed: UI falls back to empty results`. CLAUDE.md rule: *"Never swallow errors silently — every catch block must either re-throw, log with full context, or explicitly document why the error is intentionally suppressed."* The comment documents the intent, but no logging means failed search calls are invisible in production observability.
- **Recommendation:** Add a `logger.warn()` call before setting empty results so search failures are observable without breaking the UX.

---

```json
{
  "audit_date": "2026-12-18",
  "grade": "C",
  "spec_coverage_active_plan": "100%",
  "spec_coverage_all_plans": "10%",
  "findings": {
    "P1": 0,
    "P2": 4,
    "P3": 3,
    "P4": 2
  },
  "findings_summary": [
    {"id": "QO-001", "severity": "P2", "category": "spec-drift", "title": "Traceability enforcer single-plan blindspot"},
    {"id": "QO-002", "severity": "P2", "category": "spec-drift", "title": "FR number namespace collision (FR-070 in two plans)"},
    {"id": "QO-003", "severity": "P2", "category": "architecture-violation", "title": "Direct store access from route handlers — no WorkItemService"},
    {"id": "QO-004", "severity": "P2", "category": "untested", "title": "GET /api/search endpoint missing, search test intentionally failing"},
    {"id": "QO-005", "severity": "P3", "category": "architecture-violation", "title": "Dashboard route missing Prometheus metrics"},
    {"id": "QO-006", "severity": "P3", "category": "untested", "title": "7 frontend source files with zero test coverage"},
    {"id": "QO-007", "severity": "P3", "category": "spec-drift", "title": "portal/Backend/src/database/seed.ts missing (FR-dependency-seed ❌)"},
    {"id": "QO-008", "severity": "P4", "category": "pattern-violation", "title": "eslint-disable in DependencyPicker.tsx and useWorkItems.ts"},
    {"id": "QO-009", "severity": "P4", "category": "pattern-violation", "title": "Silenced search errors without logging in DependencyPicker"}
  ],
  "traceability_enforcer_result": "PASSED (self-judging-workflow only)",
  "architecture_rules_violated": ["no-direct-store-from-routes", "metrics-for-domain-ops"],
  "escalation": null
}
```
