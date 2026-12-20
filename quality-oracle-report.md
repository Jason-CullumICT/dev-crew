Now let me write the findings report:

---

## Quality Oracle Findings — 2026-12-20

### Spec Coverage: ~14% (broad) / 100% (enforcer scope)

| Scope | FRs in Spec | FRs Traced | Coverage |
|-------|-------------|------------|----------|
| `Plans/self-judging-workflow/requirements.md` (enforcer target) | 13 | 13 | **100%** |
| `Specifications/dev-workflow-platform.md` | 69 | 0 | **0%** ⚠️ |
| `Specifications/tiered-merge-pipeline.md` | 10 | 0 | **0%** ⚠️ |
| **Total across all spec documents** | **92** | **13** | **~14%** |

> The traceability enforcer passes (100%) because it only inspects the most recently modified `Plans/**/requirements.md` file. The two formal `Specifications/` documents — 79 FRs — are **never checked**.

---

### QO-001: `GET /api/search` Endpoint Not Implemented
- **Severity:** P1
- **Category:** spec-drift / untested
- **File:** `Source/Backend/tests/routes/search.test.ts:1`
- **Detail:** The test file explicitly documents (line 3–6) that `GET /api/search` is **not wired into `app.ts`**. All tests in this file are expected to fail at runtime. The endpoint serves `FR-dependency-search` (typeahead search for the dependency picker). No corresponding route or handler exists in the backend.
- **Recommendation:** Implement `GET /api/search?q=<query>` in a new route file and register it in `app.ts`. Move the failing test file to passing status.
- **Cross-ref:** TheFixer for implementation; check `Source/Backend/src/routes/workItems.ts` for filter logic to reuse.

---

### QO-002: Traceability Enforcer Blindspot — 79 Specification FRs Never Checked
- **Severity:** P1
- **Category:** spec-drift / architecture-violation
- **File:** `tools/traceability-enforcer.py:49`
- **Detail:** The enforcer uses `max(req_files, key=os.path.getmtime)` — it picks only the **most recently modified** `Plans/**/requirements.md`. The two formal specification files in `Specifications/` are never scanned:
  - `Specifications/dev-workflow-platform.md` — 69 FRs (FR-001 to FR-069)
  - `Specifications/tiered-merge-pipeline.md` — 10 FRs (FR-TMP-001 to FR-TMP-010)
  
  These 79 FRs have **zero implementation references** anywhere in `Source/`. The gate passes silently, giving false assurance.
- **Recommendation (Option A — Archive stale spec):** If `dev-workflow-platform.md` describes a superseded system, move it to `docs/archive/` and document the reason. For `tiered-merge-pipeline.md`, if it targets `platform/`, extend the enforcer to scan `platform/` as well.
- **Recommendation (Option B — Extend enforcer):** Add a `--specs-dir Specifications/` scan mode to the traceability enforcer so all Specification FRs are checked against Source/.
- **Cross-ref:** TheInspector config lists `specs.dir: Specifications/` — but the enforcer doesn't use this.

---

### QO-003: Architecture Rule Violated — Direct Store Calls in Route Handlers
- **Severity:** P2
- **Category:** architecture-violation
- **Files:**
  - `Source/Backend/src/routes/workItems.ts:44,73,79,89,134,142`
  - `Source/Backend/src/routes/workflow.ts:44,71,99,119,155,175,217,269,317,359`
  - `Source/Backend/src/routes/intake.ts:19,42`
- **Detail:** All three route files `import * as store from '../store/workItemStore'` and call `store.*` functions directly. CLAUDE.md architecture rule: **"No direct DB calls from route handlers — use the service layer."** The store is the data layer. Route handlers should call service functions (e.g., `assessmentService`, `routerService`) which orchestrate store access. Currently only the assessment and router workflows go through a proper service layer; CRUD operations bypass it entirely.
- **Recommendation:** Create a `workItemService.ts` module that wraps `store.*` operations. Route handlers import the service, not the store.
- **Cross-ref:** TheFixer for refactor; must be coordinated — service layer already exists for assessment, router, dashboard, dependency.

---

### QO-004: FR-dependency-* IDs Are Phantom Requirements (No Formal Spec)
- **Severity:** P2
- **Category:** spec-drift
- **Files:** Widespread across `Source/Backend/` and `Source/Frontend/`
- **Detail:** The codebase uses 13 informal `FR-dependency-*` requirement IDs in `// Verifies:` comments:
  `FR-dependency-service`, `FR-dependency-dispatch-gating`, `FR-dependency-backend-tests`, `FR-dependency-endpoints`, `FR-dependency-search`, `FR-dependency-section`, `FR-dependency-picker`, `FR-dependency-blocked-badge`, `FR-dependency-schema`, `FR-dependency-api-types`, `FR-dependency-api-client`, `FR-dependency-integration`, `FR-dependency-frontend-tests`
  
  None of these appear in any spec file or requirements document. This violates the core principle: **"Every decision and line of code must trace back to a specification."**
- **Recommendation:** Create `Plans/dependency-management/requirements.md` formalising these requirements, or add them as a formal section to `Specifications/workflow-engine.md`. The dependency feature is substantive enough to warrant a spec.
- **Cross-ref:** requirements-reviewer to draft the spec.

---

### QO-005: OpenTelemetry Tracing Not Implemented
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `Source/Backend/src/app.ts` (entire file)
- **Detail:** CLAUDE.md specifies: *"Use OpenTelemetry for distributed tracing; Auto-instrument HTTP, database, and framework calls; Add custom spans for critical paths; Propagate W3C `traceparent` header across service boundaries."* Zero OTel code exists in the backend — no `@opentelemetry/sdk-node` import, no tracer creation, no custom spans, no traceparent header handling. Structured logging and Prometheus metrics (FR-WF-013) are properly implemented, but tracing is entirely absent.
- **Recommendation:** Add `@opentelemetry/sdk-node` and `@opentelemetry/auto-instrumentations-node`. Initialize in `app.ts` before other imports. Add custom spans for route/assess/dispatch transitions.
- **Cross-ref:** backend-coder; also update FR-WF-013 in requirements to explicitly call out OTel spans.

---

### QO-006: `Specifications/dev-workflow-platform.md` — Stale Spec for a Different System
- **Severity:** P2
- **Category:** doc-stale / spec-drift
- **File:** `Specifications/dev-workflow-platform.md`
- **Detail:** This spec describes a **completely different application** from what is built:
  - Spec describes: SQLite database, FeatureRequests, BugReports, DevelopmentCycles, pipeline orchestration, 69 FRs
  - Codebase implements: In-memory store, WorkItems, Assessment Pods, Workflow Engine (from `Specifications/workflow-engine.md` + `Plans/self-judging-workflow/requirements.md`)
  
  None of the entities (FeatureRequest, BugReport, DevelopmentCycle), endpoints (`/api/feature-requests`, `/api/bug-reports`, `/api/cycles`), or patterns from this spec exist in `Source/`. The spec is either for a system that was replaced or never started.
- **Recommendation:** Audit whether this spec is superseded. If so, move to `docs/archive/stale/dev-workflow-platform.md` with an archival note. If this represents planned Phase 2 work, label it clearly and add it to a backlog plan.
- **Cross-ref:** Escalate to requirements-reviewer for disposition decision.

---

### QO-007: `Specifications/tiered-merge-pipeline.md` FR-TMP-001 to FR-TMP-010 — Zero Source Traceability
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Specifications/tiered-merge-pipeline.md`
- **Detail:** 10 FRs for the Tiered Merge Pipeline (risk classification, E2E generation, auto-PR, AI review, auto-merge) have no `// Verifies:` references anywhere in `Source/`. The features are platform-level (live in `platform/` and the orchestrator), but:
  - The `Source/E2E/playwright.config.ts` references `FR-WF-006`, `FR-WF-009`, `FR-WF-010` — not any `FR-TMP-*`
  - `platform/` contains no traceability comments whatsoever
  - The traceability enforcer does not scan `platform/`
- **Recommendation:** Either extend the enforcer to scan `platform/` for `FR-TMP-*` coverage, or explicitly document that these FRs are intentionally platform-only (outside the enforcer's scope).

---

### QO-008: Duplicate Frontend Test Files
- **Severity:** P3
- **Category:** test-coverage
- **Files:**
  - `Source/Frontend/tests/WorkItemDetailPage.test.tsx` AND `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx`
  - `Source/Frontend/tests/WorkItemListPage.test.tsx` AND `Source/Frontend/tests/pages/WorkItemListPage.test.tsx`
- **Detail:** Four test files exist in duplicate locations. The root-level files have 23 and 18 `Verifies:` comments respectively; the `pages/` subdirectory files have 21 and 13. These may cover overlapping cases, creating maintenance burden and potential confusion about which is authoritative.
- **Recommendation:** Audit for overlap. Keep the `pages/` versions (matches source file convention `src/pages/`), merge any unique cases from root files, and delete the root duplicates.

---

### QO-009: ESLint Suppressions in Production Frontend Code
- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/components/DependencyPicker.tsx:82` — `// eslint-disable-next-line react-hooks/exhaustive-deps`
  - `Source/Frontend/src/hooks/useWorkItems.ts:63` — `// eslint-disable-next-line react-hooks/exhaustive-deps`
- **Detail:** Two `react-hooks/exhaustive-deps` suppressions exist in production code. This rule guards against stale closure bugs. Suppression without an inline explanation of why the dependency is intentionally omitted is a code-smell that may hide subtle bugs (e.g., callbacks not updating when dependencies change).
- **Recommendation:** Add an inline comment explaining the intentional omission. If the suppression is not intentional, fix the hook dependencies instead.

---

### JSON Summary

```json
{
  "audit_date": "2026-12-20",
  "grade": "C",
  "spec_coverage": {
    "enforcer_scope": "100%",
    "broad_scope": "14%",
    "total_frs_in_specs": 92,
    "total_frs_traced": 13
  },
  "findings": [
    { "id": "QO-001", "severity": "P1", "category": "spec-drift/untested", "title": "GET /api/search not implemented; tests fail by design" },
    { "id": "QO-002", "severity": "P1", "category": "spec-drift/architecture-violation", "title": "Traceability enforcer blindspot — 79 Specification FRs unchecked" },
    { "id": "QO-003", "severity": "P2", "category": "architecture-violation", "title": "Direct store calls in route handlers bypass service layer" },
    { "id": "QO-004", "severity": "P2", "category": "spec-drift", "title": "FR-dependency-* IDs are phantom requirements with no formal spec" },
    { "id": "QO-005", "severity": "P2", "category": "architecture-violation", "title": "OpenTelemetry tracing not implemented" },
    { "id": "QO-006", "severity": "P2", "category": "doc-stale/spec-drift", "title": "dev-workflow-platform.md is a stale spec for a different unbuilt system" },
    { "id": "QO-007", "severity": "P2", "category": "spec-drift", "title": "tiered-merge-pipeline.md FR-TMP-001 to FR-TMP-010 have zero Source/ traceability" },
    { "id": "QO-008", "severity": "P3", "category": "test-coverage", "title": "Duplicate frontend test files in root tests/ and tests/pages/" },
    { "id": "QO-009", "severity": "P3", "category": "pattern-violation", "title": "eslint-disable-next-line react-hooks/exhaustive-deps in 2 production files" }
  ],
  "p1_count": 2,
  "p2_count": 5,
  "p3_count": 2,
  "escalations": [],
  "architecture_rules_violated": [
    "No direct DB calls from route handlers — use the service layer (QO-003)",
    "New routes must have observability — OTel tracing absent (QO-005)",
    "Specs are source of truth — phantom FR-dependency-* IDs (QO-004)"
  ]
}
```

---

**Grade: C** — 2 P1 findings (search endpoint missing + enforcer blindspot), 5 P2 findings. Per grading config, C requires max 2 P1 and max 15 P2 — this falls at the low end of C.

**Highest-priority actions:**
1. **QO-001** → Implement `GET /api/search` and wire it into `app.ts` (TheFixer)
2. **QO-002** → Extend the traceability enforcer to scan `Specifications/` or archive `dev-workflow-platform.md` as stale (requirements-reviewer + tools solo-session)
3. **QO-004** → Write a formal `Plans/dependency-management/requirements.md` to give the dependency FRs a home (requirements-reviewer)
