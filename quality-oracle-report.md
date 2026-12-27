---

## Quality Oracle Findings

**Audit date:** 2026-12-27  
**Config:** `Teams/TheInspector/inspector.config.yml`  
**Mode:** Full static audit

---

### Spec Coverage Summary

| Spec | FRs Defined | FRs Traced | Coverage |
|------|-------------|-----------|----------|
| `Specifications/dev-workflow-platform.md` | 69 (FR-001 – FR-069) | **0** | **0 %** |
| `Plans/self-judging-workflow/requirements.md` | 13 (FR-WF-001 – FR-WF-013) | 13 | **100 %** |
| `Plans/dependency-linking/requirements.md` | 16 (FR-dependency-*) | ~14 | **~88 %** |

---

### QO-001 — Primary domain spec has 0 % implementation
- **Severity:** P1
- **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md` (FR-001 – FR-069)
- **Detail:** `Specifications/` is declared the "domain truth / most critical documents" in CLAUDE.md. `dev-workflow-platform.md` defines 69 functional requirements covering feature-request APIs, bug reports, development cycles, pipeline orchestration, and a full React frontend. **Zero source files in `Source/` reference any of these FR-IDs.** The source codebase instead implements a "self-judging work item workflow engine" backed by an entirely different data model (WorkItem, in-memory store, router service, assessment pod). This isn't a gap in a few requirements — it is a full-domain divergence: different entities, different APIs, different persistence, different frontend pages.
- **Why enforcer doesn't catch it:** The traceability enforcer auto-discovers `Plans/self-judging-workflow/requirements.md` (most recently modified). It never reads `Specifications/`. The CI gate therefore shows green while 69 spec requirements have no implementation at all.
- **Recommendation:** Either (a) update `Specifications/dev-workflow-platform.md` to reflect the actual implemented domain (self-judging workflow engine), or (b) update the enforcer config to also scan Specifications/ and add `Verifies:` traces for every FR. Without this, Specifications/ is living documentation that describes a system that does not exist.
- **Cross-ref:** TheFixer for implementation; requirements-reviewer for spec reconciliation

---

### QO-002 — `GET /api/search` specified and tested but not wired into the app
- **Severity:** P2
- **Category:** spec-drift / untested
- **File:** `Source/Backend/tests/routes/search.test.ts:1`
- **Detail:** `FR-dependency-search` requires `GET /api/search?q=` for cross-entity typeahead. Five test cases exist and are well-written. The test file itself documents the gap in its header: *"As of this review cycle the GET /api/search endpoint is NOT wired into Source/Backend/src/app.ts. These tests document the expected contract and will FAIL until the route is implemented."* Confirmed: `app.ts` registers only `workItemsRouter`, `workflowRouter`, `dashboardRouter`, and `intakeRouter` — no search route.
- **Recommendation:** Create `Source/Backend/src/routes/search.ts` and add `app.use('/api/search', searchRouter)` to `Source/Backend/src/app.ts`. The service logic can filter `workItemStore.listWorkItems()` by title/description substring, excluding soft-deleted items.
- **Cross-ref:** TheFixer → backend-coder

---

### QO-003 — Traceability enforcer blind to all `FR-dependency-*` requirement IDs
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `tools/traceability-enforcer.py` (regex `FR-\d+`)
- **Detail:** The dependency-linking plan defines 16 requirements using non-numeric suffixes: `FR-dependency-types`, `FR-dependency-service`, `FR-dependency-dispatch-gating`, `FR-dependency-search`, `FR-dependency-seed`, `FR-dependency-backend-tests`, etc. These are referenced in 15+ source and test files. The enforcer's extraction regex `FR-\d+` matches only digit suffixes, so **all 16 dependency-linking FRs are invisible to the traceability gate**. Running `python3 tools/traceability-enforcer.py --file Plans/dependency-linking/requirements.md` extracts the wrong IDs (pulls numeric IDs from prose in the spec-reference sentence) and reports 7 missing requirements that don't exist.
- **Recommendation:** Extend the enforcer regex to `FR-[\w-]+` (or `FR-[A-Za-z0-9_-]+`) to capture both `FR-WF-001` and `FR-dependency-search` style IDs. Alternatively, normalise all future requirement IDs to `FR-\d+` form and migrate existing `FR-dependency-*` IDs.
- **Cross-ref:** solo-session owns `tools/`

---

### QO-004 — E2E test suite is empty (exits 1 by default)
- **Severity:** P2
- **Category:** test-coverage
- **File:** `Source/E2E/package.json`
- **Detail:** `Source/E2E/` has two Playwright config files (`playwright.config.ts`, `playwright.pipeline.config.ts`) referencing a `testDir: './tests'` that does not exist. The `package.json` test script is `echo "Error: no test specified" && exit 1`. FR-WF-006, FR-WF-009, FR-WF-010 are referenced in the playwright config's traceability comment but have zero E2E coverage. The tiered-merge-pipeline spec (`Specifications/tiered-merge-pipeline.md`) defines NFR-1–NFR-3 for an E2E phase — none of these can pass with no tests.
- **Recommendation:** Create at minimum a smoke-test suite in `Source/E2E/tests/` covering the happy paths for dashboard render, work-item creation, and workflow routing actions. Update `package.json` test script to run Playwright.
- **Cross-ref:** TheFixer → frontend-coder + backend-coder

---

### QO-005 — `eslint-disable` suppressions without documented justification
- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/components/DependencyPicker.tsx:82`
  - `Source/Frontend/src/hooks/useWorkItems.ts:63`
- **Detail:** Both suppress `react-hooks/exhaustive-deps` with no explanation of *why* the dependency is intentionally omitted. This rule exists to prevent stale-closure bugs. Undocumented suppressions are technical debt and may hide real bugs (e.g., `useWorkItems` stale pagination state, `DependencyPicker` stale search callback).
- **Recommendation:** Add a one-line comment immediately before each suppression explaining the reasoning, e.g.: `// deps intentionally omitted: fetchItems identity is stable (defined outside render)`. If the omission is not safe, remove the suppress and fix the dependency array.
- **Cross-ref:** TheFixer → frontend-coder

---

### QO-006 — Dependency-linking plan delta is stale
- **Severity:** P3
- **Category:** doc-stale
- **File:** `Plans/dependency-linking/requirements.md` (implementation delta table)
- **Detail:** The delta table marks `FR-dependency-frontend-tests` as ❌ Missing with note "DependencySection.test.tsx and BlockedBadge.test.tsx do not exist." Both files now exist at `Source/Frontend/tests/components/DependencySection.test.tsx` (17 test cases) and `Source/Frontend/tests/components/BlockedBadge.test.tsx` (3 test cases). The stale delta creates false urgency and wastes triage time for new agents reading the plan.
- **Recommendation:** Update the delta table: mark `FR-dependency-frontend-tests` as ✅ Done. While reviewing, confirm whether `FR-dependency-api-types` and `FR-dependency-seed` delta rows are also stale.
- **Cross-ref:** requirements-reviewer

---

### Architecture Rule Compliance

| Rule | Status |
|------|--------|
| No `console.log` in source (use logger) | ✅ PASS — only hit in logger.ts is a traceability comment |
| No hardcoded secrets | ✅ PASS — no credentials or secrets found |
| Empty `catch` blocks | ✅ PASS — none found |
| `{data: T[]}` wrappers on list endpoints | ✅ PASS — all list endpoints return `{data: [...]}` |
| Every FR needs `// Verifies: FR-XXX` | ⚠️ PARTIAL — FR-WF-* 100%, FR-dependency-* invisible to enforcer, Specifications/ FRs 0% |
| Business logic has no framework imports | ✅ PASS — services are framework-free |
| Shared types are single source of truth | ✅ PASS — `Source/Shared/types/workflow.ts` imported correctly |
| `eslint-disable` / `@ts-ignore` | ⚠️ 2 suppressions, no documented justification |

---

### JSON Summary

```json
{
  "audit_date": "2026-12-27",
  "grade": "C",
  "spec_coverage": {
    "specifications_dev_workflow_platform": "0%",
    "plans_self_judging_workflow": "100%",
    "plans_dependency_linking": "~88%"
  },
  "findings": [
    { "id": "QO-001", "severity": "P1", "category": "spec-drift",           "title": "Specifications/dev-workflow-platform.md 0% implemented — 69 FRs untraced" },
    { "id": "QO-002", "severity": "P2", "category": "spec-drift",           "title": "GET /api/search route not registered in app.ts; 5 tests fail" },
    { "id": "QO-003", "severity": "P2", "category": "architecture-violation","title": "Enforcer regex FR-\\d+ misses all FR-dependency-* IDs" },
    { "id": "QO-004", "severity": "P2", "category": "test-coverage",        "title": "E2E tests/ directory missing; suite exits 1" },
    { "id": "QO-005", "severity": "P3", "category": "pattern-violation",    "title": "eslint-disable suppressions undocumented in DependencyPicker.tsx and useWorkItems.ts" },
    { "id": "QO-006", "severity": "P3", "category": "doc-stale",            "title": "dependency-linking plan delta marks items missing that now exist" }
  ],
  "escalations": []
}
```

---

**Learnings updated:** `Teams/TheInspector/learnings/quality-oracle.md`
