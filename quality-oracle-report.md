---

## Quality Oracle Findings

### Spec Coverage

**Traceability Enforcer result:** ✅ **PASSED** — 13/13 `FR-WF-*` requirements traced to source.

**Broader spec coverage:**

| Spec | Requirements | Covered in Source/ | Coverage |
|------|-------------|-------------------|---------|
| `Plans/self-judging-workflow/requirements.md` | 13 (FR-WF-*) | 13 | **100%** |
| `Specifications/dev-workflow-platform.md` | ~72 (FR-001–FR-069) | 0 | 0% — intentional, different product phase |
| `Specifications/tiered-merge-pipeline.md` | 10 (FR-TMP-*) | 0 | 0% — not started |
| `FR-dependency-*` add-on | ~18 | ~15 | **~83%** — 3 gaps |

---

### QO-001: Direct Store Calls from Route Handlers
- **Severity:** P1
- **Category:** architecture-violation
- **Files:**
  - `Source/Backend/src/routes/workItems.ts` — 6 `store.*` calls (create, findAll, findById ×2, updateWorkItem, softDelete)
  - `Source/Backend/src/routes/workflow.ts` — 10 `store.*` calls across route/assess/approve/reject/dispatch handlers
  - `Source/Backend/src/routes/intake.ts` — 2 `store.createWorkItem` calls
- **Detail:** `CLAUDE.md` architecture rule is explicit and non-negotiable: *"No direct DB calls from route handlers — use the service layer."* All three route files import `'../store/workItemStore'` directly and call store functions in-handler. Only `dashboard.ts` follows the rule correctly by delegating to `dashboardService`. The violation creates untestable handler logic, tight coupling, and bypasses any future cross-cutting concerns (caching, audit, validation) that the service layer would own.
- **Recommendation:** Create service functions for work-item and intake CRUD (e.g., `workItemService.create()`, `workItemService.list()`) and move all store calls there. Route handlers should only parse requests, call services, and serialize responses.
- **Cross-ref:** TheFixer for remediation

---

### QO-002: `GET /api/search` Not Registered in App (FR-dependency-search)
- **Severity:** P2
- **Category:** spec-drift / untested
- **File:** `Source/Backend/src/app.ts` (missing route mount)
- **Detail:** `FR-dependency-search` requires a cross-entity search endpoint `GET /api/search?q=` for the `DependencyPicker` typeahead. The test file `Source/Backend/tests/routes/search.test.ts` exists and explicitly documents: *"As of this review cycle the GET /api/search endpoint is NOT wired into Source/Backend/src/app.ts. These tests document the expected contract and will FAIL until the route is implemented."* The `DependencyPicker` frontend component calls `workItemsApi.searchItems()` which hits `/api/search`, so the dependency picker modal is broken at runtime.
- **Recommendation:** Implement the search handler (filter `findAll` by title/description substring) and mount it: `app.use('/api/search', searchRouter)` in `app.ts`.
- **Cross-ref:** TheFixer

---

### QO-003: OpenTelemetry Tracing Not Implemented (FR-WF-013)
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Source/Backend/src/` (no OTel imports anywhere)
- **Detail:** `FR-WF-013` acceptance criteria: *"Trace/span IDs appear in logs; traceparent header forwarded."* The workflow-engine spec also requires OTel for HTTP routes and database calls with W3C `traceparent` propagation. Zero `@opentelemetry/*` imports exist in `Source/Backend/src/`. Only Prometheus metrics are implemented. While `@opentelemetry/api` appears as a transitive package-lock dependency, it is not actively used. The existing logger does not inject trace/span IDs.
- **Recommendation:** Add `@opentelemetry/sdk-node` and instrument via `app.ts` initialization. At minimum, add an OTel middleware that extracts/propagates `traceparent` and injects `traceId`/`spanId` into the logger context.
- **Cross-ref:** TheFixer

---

### QO-004: `dependencyCheckDuration` Histogram Missing (FR-dependency-metrics)
- **Severity:** P3
- **Category:** spec-drift
- **File:** `Source/Backend/src/metrics.ts`
- **Detail:** `FR-dependency-metrics` requires 4 metrics: `dependencyOperations` counter ✅, `dispatchGatingEvents` counter ✅, `dependencyCheckDuration` histogram ❌ (absent), `cycleDetectionEvents` counter ✅. The histogram to measure dependency check latency is not defined anywhere in `metrics.ts`. The spec acceptance criteria state *"All 4 metrics visible at GET /metrics; labels correct per operation."*
- **Recommendation:** Add `const dependencyCheckDurationHistogram = new Histogram({ name: 'dependency_check_duration_seconds', help: '...', buckets: [0.001, 0.005, 0.01, 0.05, 0.1], registers: [registry] })` to `metrics.ts` and instrument `hasUnresolvedBlockers` / `isReady` calls with `.startTimer()`.
- **Cross-ref:** TheFixer

---

### QO-005: Seed Data Not Implemented (FR-dependency-seed)
- **Severity:** P3
- **Category:** spec-drift
- **File:** `Source/Backend/src/` (no seed file exists)
- **Detail:** `FR-dependency-seed` requires idempotent seed data: BUG-0010 blocked_by BUG-0003/0004/0005/0006/0007; FR-0004 blocked_by FR-0003; FR-0005 blocked_by FR-0002; FR-0007 blocked_by FR-0003. No seed initialization exists anywhere in Source/. The spec acceptance criteria require *"known dependencies present after fresh setup"* and *"seeding is idempotent."*
- **Recommendation:** Create `Source/Backend/src/store/seed.ts` that creates the required items and dependency links if the store is empty, called from `app.ts` startup.
- **Cross-ref:** TheFixer

---

### QO-006: `eslint-disable` Suppressions in Recently Modified Files
- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/hooks/useWorkItems.ts:63` — `// eslint-disable-next-line react-hooks/exhaustive-deps`
  - `Source/Frontend/src/components/DependencyPicker.tsx:82` — `// eslint-disable-next-line react-hooks/exhaustive-deps`
- **Detail:** Both files were modified in the last 14 days. CLAUDE.md does not explicitly prohibit lint suppressions but the pattern-enforcement guidance flags them as technical debt. In both cases the suppression is for `react-hooks/exhaustive-deps` — a common sign of incorrect dependency arrays. These can cause stale-closure bugs.
- **Recommendation:** Audit the effect callbacks at those lines. Consider using `useCallback` to stabilize the dependency or restructure the effect to include all needed deps. If the suppression is genuinely intentional, add a comment explaining why.
- **Cross-ref:** TheFixer

---

### JSON Summary

```json
{
  "audit_date": "2026-12-13",
  "agent": "quality-oracle",
  "spec_coverage": {
    "enforcer_target": "Plans/self-judging-workflow/requirements.md",
    "enforcer_result": "PASSED",
    "fr_wf_coverage_pct": 100,
    "fr_dependency_coverage_pct": 83,
    "platform_spec_coverage_pct": 0,
    "pipeline_spec_coverage_pct": 0,
    "note": "Platform and pipeline specs are future phases, not in current Source/ scope"
  },
  "findings": [
    {
      "id": "QO-001",
      "severity": "P1",
      "category": "architecture-violation",
      "title": "Direct store calls from route handlers",
      "files": ["routes/workItems.ts", "routes/workflow.ts", "routes/intake.ts"],
      "direct_calls_count": 18
    },
    {
      "id": "QO-002",
      "severity": "P2",
      "category": "spec-drift",
      "title": "GET /api/search not wired in app.ts (FR-dependency-search)",
      "files": ["app.ts"],
      "acknowledged_in_test": true
    },
    {
      "id": "QO-003",
      "severity": "P2",
      "category": "spec-drift",
      "title": "OpenTelemetry tracing absent (FR-WF-013)",
      "files": ["Source/Backend/src/"]
    },
    {
      "id": "QO-004",
      "severity": "P3",
      "category": "spec-drift",
      "title": "dependencyCheckDuration histogram missing (FR-dependency-metrics)",
      "files": ["metrics.ts"]
    },
    {
      "id": "QO-005",
      "severity": "P3",
      "category": "spec-drift",
      "title": "Seed data not implemented (FR-dependency-seed)",
      "files": []
    },
    {
      "id": "QO-006",
      "severity": "P3",
      "category": "pattern-violation",
      "title": "eslint-disable suppressions in recently modified files",
      "files": ["hooks/useWorkItems.ts", "components/DependencyPicker.tsx"]
    }
  ],
  "grade": "C",
  "grade_rationale": "0 P1 bugs but 1 P1 architecture violation; 2 P2 spec gaps; spec coverage 83% for in-scope requirements"
}
```

---

**Grade: C** — The `FR-WF-*` requirements are 100% traced and passing. However, the P1 architecture violation (direct store access from all non-dashboard routes) is a non-negotiable CLAUDE.md rule broken in 18 call-sites across 3 files. Two P2 spec gaps (search endpoint unwired, OTel tracing absent) leave the dependency-picker broken at runtime and an acceptance criterion unmet. Three P3 issues round out the backlog. Route to **TheFixer** for QO-001 through QO-005; the architecture violation (QO-001) should be prioritized first.
