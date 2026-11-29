---

## Quality Oracle Findings

### Spec Coverage Summary

| Spec File | Requirements | Traced in Source | Coverage |
|-----------|-------------|------------------|----------|
| `Plans/self-judging-workflow/requirements.md` | 13 (FR-WF-001…013) | 13 | **100%** |
| `Plans/dependency-linking/` (FR-dependency-\*) | ~12 | ~12 | **~100%** |
| `Specifications/dev-workflow-platform.md` | 69 (FR-001…069) | 0 | **0%** ¹ |
| `Specifications/tiered-merge-pipeline.md` | 10 (FR-TMP-001…010) | 0 | **0%** ² |

> ¹ This spec describes the **orchestrator platform** (feature requests, dev cycles, pipeline). The `Source/` app does not implement it — these are different domains. Needs explicit documentation to avoid confusion.  
> ² Tiered merge pipeline spec exists but has no implementation in `Source/`. E2E config scaffolding exists but carries FR-WF-\* traceability, not FR-TMP-\*.

---

### QO-001: Traceability Enforcer Blindspot — Specifications/ Not Covered
- **Severity:** P1
- **Category:** spec-drift / architecture-violation
- **File:** `tools/traceability-enforcer.py`
- **Detail:** The enforcer uses a "most recently modified `requirements.md` in `Plans/`" heuristic. It currently targets `Plans/self-judging-workflow/requirements.md` (13 FRs). `Specifications/dev-workflow-platform.md` (69 FRs) and `Specifications/tiered-merge-pipeline.md` (10 FRs) are entirely outside the enforcer's scope. CLAUDE.md states "Every decision and line of code must trace back to a **specification**" — but `Specifications/` is never validated. The two domains need to be clearly separated: which specs are in-scope for `Source/` vs. `platform/`.
- **Recommendation:** Either (a) add a `# Scope: Source/` annotation to specs and configure the enforcer to scan them, or (b) add a comment at the top of `dev-workflow-platform.md` and `tiered-merge-pipeline.md` explicitly stating they are orchestrator-platform specs (not Source/). Remove ambiguity that makes FR-001..069 appear unimplemented.
- **Cross-ref:** TheFixer for config update; requirements-reviewer to annotate spec scope

---

### QO-002: Missing `dependency_check_duration` Histogram (FR-dependency-metrics Drift)
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Source/Backend/src/metrics.ts:40`
- **Detail:** `FR-dependency-metrics` specifies **4** Prometheus metrics: `dependencyOperations` counter, `dispatchGatingEvents` counter, `dependencyCheckDuration` histogram, `cycleDetectionEvents` counter. Only 3 are implemented (`dependency_operations_total`, `dispatch_gating_events_total`, `cycle_detection_events_total`). The `dependency_check_duration` histogram is completely absent from both the implementation and tests. The spec acceptance criterion states "All 4 metrics visible at `GET /metrics`; labels correct per operation."
- **Failure scenario:** A Prometheus alert or SLA rule that expects `dependency_check_duration_bucket` will find no data. Any latency monitoring for the dependency service is blind.
- **Recommendation:** Add `Histogram` for `dependency_check_duration_seconds` in `metrics.ts` with label `operation` (values: `add`, `remove`, `check`, `bfs`). Instrument `dependency.ts`. Add test to `metrics.test.ts`.
- **Cross-ref:** TheFixer for implementation

---

### QO-003: Route Handlers Bypass Service Layer (Architecture Violation)
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `Source/Backend/src/routes/workItems.ts:12`, `Source/Backend/src/routes/workflow.ts:15`, `Source/Backend/src/routes/intake.ts:4`
- **Detail:** CLAUDE.md architecture rule: **"No direct DB calls from route handlers — use the service layer."** All three route files import and call `workItemStore` directly:
  - `workItems.ts` calls `store.createWorkItem()`, `store.findAll()`, `store.findById()`, `store.updateWorkItem()`, `store.softDelete()` — 5 direct store operations in route handlers
  - `workflow.ts` calls `store.findById()`, `store.updateWorkItem()` — 2 direct store operations across 8 route handlers  
  - `intake.ts` calls `store.createWorkItem()` — 1 direct store operation
  
  Services exist (`assessment.ts`, `router.ts`, `changeHistory.ts`, `dependency.ts`, `dashboard.ts`) but business logic for CRUD lives directly in routes.
- **Failure scenario:** Adding a new persistence backend (SQLite, Postgres) or adding cross-cutting concerns (audit trail, caching) requires touching every route file rather than one service.
- **Recommendation:** Extract a `workItemService.ts` that wraps the store. Route handlers should call `workItemService.create()`, `workItemService.list()`, etc. Align with CLAUDE.md rule.
- **Cross-ref:** TheFixer for refactor; architecture review recommended before touching

---

### QO-004: FR-TMP-001..010 (Tiered Merge Pipeline) — Spec Exists, No Implementation
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Specifications/tiered-merge-pipeline.md`
- **Detail:** 10 requirements for risk classification, Playwright E2E generation, auto-PR, AI PR review, and auto-merge exist in the canonical specs directory. Zero source files contain `// Verifies: FR-TMP-` comments. `Source/E2E/playwright.config.ts` exists (E2E scaffolding) but traces only to FR-WF-* (not FR-TMP-*). Either this feature is unstarted or it's implemented outside `Source/` and the traceability is missing.
- **Failure scenario:** A developer reading `Specifications/tiered-merge-pipeline.md` would assume these features need to be built. No tracking of whether this is planned, in-progress, or implemented elsewhere.
- **Recommendation:** If implemented in `platform/`, add a note to the spec header: "Implemented in platform/ — not Source/." If not yet implemented, create a plan under `Plans/tiered-merge-pipeline/requirements.md` and track it. Add `// Verifies: FR-TMP-XXX` to `playwright.config.ts` and `playwright.pipeline.config.ts` which are part of this spec.

---

### QO-005: 7 Frontend Source Files Without Tests (All Recently Modified)
- **Severity:** P3
- **Category:** untested
- **Files:**
  - `Source/Frontend/src/components/Layout.tsx` — no test
  - `Source/Frontend/src/components/PriorityBadge.tsx` — no test
  - `Source/Frontend/src/components/StatusBadge.tsx` — no test
  - `Source/Frontend/src/components/TypeBadge.tsx` — no test
  - `Source/Frontend/src/hooks/useDashboard.ts` — no test
  - `Source/Frontend/src/hooks/useWorkItems.ts` — no test
  - `Source/Frontend/src/pages/DebugPortalPage.tsx` — no test
- **Detail:** All 7 files were modified within the last 14 days (confirmed via `git log --since="14 days ago"`). CLAUDE.md testing rules require tests alongside implementation. These components have traceability comments (FR-WF-*) but no test coverage.
- **Recommendation:** Add unit tests for badge components (snapshot + prop rendering), hook tests with mocked API client (useWorkItems, useDashboard), and a basic smoke test for DebugPortalPage.

---

### QO-006: Duplicate Test Files for WorkItemDetailPage and WorkItemListPage
- **Severity:** P3
- **Category:** test-coverage
- **Files:**
  - `Source/Frontend/tests/WorkItemDetailPage.test.tsx` (368 lines) — FR-WF-011
  - `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx` (393 lines) — FR-WF-011 (different content)
  - `Source/Frontend/tests/WorkItemListPage.test.tsx` (286 lines) — FR-WF-010
  - `Source/Frontend/tests/pages/WorkItemListPage.test.tsx` (262 lines) — FR-WF-010 (different content)
- **Detail:** Two different test files exist for each of these pages, located in different directories, with different content (not mere copies). Both have FR-WF traceability comments. This creates maintenance burden: a change to `WorkItemDetailPage.tsx` requires updating two test files. It's unclear which is authoritative.
- **Recommendation:** Merge each pair into one file (keep the more comprehensive one at `tests/pages/`). Remove the duplicates at the top-level `tests/` directory, or add an explicit comment explaining why both exist and what each covers.

---

### QO-007: `eslint-disable-next-line` in Frontend Production Code
- **Severity:** P4 (nit)
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/hooks/useWorkItems.ts:63` — `// eslint-disable-next-line react-hooks/exhaustive-deps`
  - `Source/Frontend/src/components/DependencyPicker.tsx:82` — `// eslint-disable-next-line react-hooks/exhaustive-deps`
- **Detail:** Two `eslint-disable` suppressions in production source code. These are for `react-hooks/exhaustive-deps` — often valid when memoizing a callback that intentionally should not re-run. If intentional, they should have an inline comment explaining why the suppression is safe. If not intentional, they may cause stale closure bugs.
- **Recommendation:** Add a one-line comment explaining the suppression rationale (e.g., `// intentionally omit X — including it causes infinite re-fetch loop`). If the hook can be restructured to satisfy the rule cleanly, prefer that.

---

### JSON Summary

```json
{
  "audit_date": "2026-11-29",
  "spec_coverage": {
    "plan_requirements": { "total": 25, "traced": 25, "coverage_pct": 100 },
    "specifications_in_scope": {
      "note": "dev-workflow-platform.md and tiered-merge-pipeline.md appear to be out-of-scope for Source/ — domain mismatch with orchestrator platform"
    }
  },
  "findings": [
    { "id": "QO-001", "severity": "P1", "category": "spec-drift", "title": "Traceability enforcer blindspot — Specifications/ not validated" },
    { "id": "QO-002", "severity": "P2", "category": "spec-drift", "title": "Missing dependency_check_duration histogram (FR-dependency-metrics)" },
    { "id": "QO-003", "severity": "P2", "category": "architecture-violation", "title": "Route handlers make direct store calls — bypasses service layer" },
    { "id": "QO-004", "severity": "P2", "category": "spec-drift", "title": "FR-TMP-001..010 tiered-merge-pipeline spec unimplemented" },
    { "id": "QO-005", "severity": "P3", "category": "untested", "title": "7 recently-modified frontend files lack tests" },
    { "id": "QO-006", "severity": "P3", "category": "test-coverage", "title": "Duplicate test files for WorkItemDetailPage and WorkItemListPage" },
    { "id": "QO-007", "severity": "P4", "category": "pattern-violation", "title": "eslint-disable-next-line suppressions without rationale comments" }
  ],
  "grade": "C",
  "grade_rationale": "1 P1 finding (spec blindspot), 3 P2 findings (missing metric, architecture violation, unimplemented spec). Grade C per inspector config: max_p1=2, max_p2=15.",
  "positive_observations": [
    "All 13 FR-WF-001..013 plan requirements traced — traceability enforcer passes clean",
    "All FR-dependency-* requirements traced",
    "Zero console.log in production source (backend or frontend)",
    "No hardcoded secrets found",
    "All catch blocks properly log errors with context (no silent swallowing)",
    "No files over 500 lines",
    "All backend route files have corresponding test files",
    "Frontend production source files all have Verifies comments"
  ]
}
```

---

**Overall Grade: C**  
1 P1 · 3 P2 · 2 P3 · 1 P4  

The plan-level traceability (FR-WF-\* and FR-dependency-\*) is clean and the enforcer passes. The P1 and P2 issues center on the gap between what `Specifications/` declares and what `Source/` implements, one missing metric, and an architecture rule violation where routes bypass the service layer. Recommend routing QO-002 and QO-003 to **TheFixer**, and QO-001/QO-004 to requirements-reviewer for spec scope annotation.
