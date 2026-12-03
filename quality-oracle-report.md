---

## Quality Oracle Findings

### Spec Coverage Summary

| Spec | Total FRs | Traced in Source | Coverage |
|------|-----------|-----------------|----------|
| `workflow-engine.md` (via plan) | 13 (FR-WF-*) | 13 | **100%** ✅ |
| `dev-workflow-platform.md` — dependency section | 16 (FR-dependency-*) | ~13 | **~81%** ⚠️ |
| `dev-workflow-platform.md` — core app | 69 (FR-001–FR-069) | 0 | **0%** (different system) |
| `tiered-merge-pipeline.md` | 10 (FR-TMP-*) | 0 | **0%** (platform level) |

> Note: FR-001–FR-069 and FR-TMP-* target a different implementation layer (SQLite-backed portal / orchestrator platform). `Source/` implements `workflow-engine.md` (in-memory). Zero coverage is by design, not drift — but it means those specs are **completely unguarded** by the enforcer.

---

### QO-001 — `GET /api/search` Not Wired
- **Severity:** P1
- **Category:** spec-drift / correctness
- **File:** `Source/Backend/src/app.ts`
- **Detail:** `FR-dependency-search` requires `GET /api/search?q=` for the DependencyPicker typeahead. The route is entirely absent from `app.ts`. Six test cases exist in `Source/Backend/tests/routes/search.test.ts` and the test file itself documents: *"NOTE: As of this review cycle the GET /api/search endpoint is NOT wired into app.ts. These tests … will FAIL until the route is implemented."* Any call from the DependencyPicker frontend component returns 404 in production.
- **Failure scenario:** User opens the DependencyPicker to add a blocker → types a query → `GET /api/search?q=auth` → Express returns 404 (falls through to error handler) → picker shows no results, dependency cannot be set.
- **Recommendation:** Implement a `searchRouter` in `Source/Backend/src/routes/search.ts` that filters the in-memory store by title/description, then register it in `app.ts` as `app.use('/api', searchRouter)`. Add `// Verifies: FR-dependency-search` traceability.
- **Cross-ref:** TheFixer for implementation; run `traceability-enforcer.py` after.

---

### QO-002 — OpenTelemetry Tracing Not Implemented
- **Severity:** P2
- **Category:** architecture-violation / spec-drift
- **File:** `Source/Backend/src/` (entire backend)
- **Detail:** Architecture rule (CLAUDE.md) and `FR-WF-013` both require OTel: "Use OpenTelemetry for distributed tracing; auto-instrument HTTP, database, and framework calls; propagate W3C `traceparent` header; trace/span IDs appear in logs." No `@opentelemetry/*` packages are installed, no spans are created, and the `traceparent` header is never read or propagated. Logging claims traceability but injects no span context.
- **Failure scenario:** A request traverses route → service → store; logs contain no `trace_id` or `span_id`; a downstream system sending `traceparent` has the header silently ignored; FR-021 acceptance criterion ("Trace/span IDs appear in logs") cannot pass.
- **Recommendation:** Install `@opentelemetry/sdk-node`, `@opentelemetry/auto-instrumentations-node`; initialise before `app.ts` imports; inject span context into pino log bindings via a `tracingMiddleware`. Minimum viable: auto-instrument HTTP + add `trace_id` to logger context.
- **Cross-ref:** TheFixer for backend work; TheGuardians if security context is needed for header validation.

---

### QO-003 — `dependency_check_duration` Histogram Missing
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Source/Backend/src/metrics.ts`
- **Detail:** `FR-dependency-metrics` explicitly names four metrics: `dependencyOperations` counter ✅, `dispatchGatingEvents` counter ✅, `dependencyCheckDuration` **histogram** ❌, `cycleDetectionEvents` counter ✅. The histogram is absent from `metrics.ts`. The metrics test file (`tests/routes/metrics.test.ts`) tests only the three implemented counters — the histogram gap is also untested.
- **Failure scenario:** A Prometheus alert rule or SLO targeting `dependency_check_duration_bucket` will find no metric; the histogram bucket is never registered so no data is scraped.
- **Recommendation:** Add a `Histogram` export to `metrics.ts` named `dependencyCheckDuration` with label `operation`; instrument `hasUnresolvedBlockers` / `isReady` calls in `dependency.ts`; add a test case to `metrics.test.ts`. Add `// Verifies: FR-dependency-metrics`.

---

### QO-004 — FR-dependency-seed Not Implemented
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Source/Backend/src/` (no seed file exists)
- **Detail:** `FR-dependency-seed` requires idempotent seed data: *"BUG-0010 blocked_by BUG-0003/0004/0005/0006/0007; FR-0004 blocked_by FR-0003; FR-0005 blocked_by FR-0002; FR-0007 blocked_by FR-0003; seeded after base items exist."* No seed script or startup hook populates this data. The in-memory store starts empty on every restart; the dependency relationships described in the spec are never demonstrable out-of-the-box.
- **Failure scenario:** A QA engineer starts the backend fresh and navigates to the DependencySection expecting pre-seeded items to demonstrate the feature; the store is empty; acceptance criterion "GET on seeded items returns correct blocked_by arrays" cannot be validated.
- **Recommendation:** Create `Source/Backend/src/seed.ts` called after store init (or in a `--seed` flag); verify idempotency by checking for existing docIds before inserting. Add `// Verifies: FR-dependency-seed`.

---

### QO-005 — Traceability Enforcer Blind to `Specifications/*.md`
- **Severity:** P2
- **Category:** architecture-violation / test-coverage
- **File:** `tools/traceability-enforcer.py` / `Teams/TheInspector/inspector.config.yml`
- **Detail:** The enforcer auto-selects `Plans/*/requirements.md` (most recently modified plan file — currently `Plans/self-judging-workflow/requirements.md`, 13 FRs). The `inspector.config.yml` sets `specs.dir: "Specifications/"`, but the enforcer never reads that directory. The result: 69 FRs in `dev-workflow-platform.md` and 10 FRs in `tiered-merge-pipeline.md` are **never validated** by the gate. The verification gate (`python3 tools/traceability-enforcer.py`) passes green even when entire spec sections are unimplemented.
- **Failure scenario:** A coder implements FR-010 (FR from dev-workflow-platform.md) without a `// Verifies: FR-010` comment; the gate still passes; the spec drift is invisible until a manual audit.
- **Recommendation:** Extend the enforcer to also accept a `--specs-dir` flag scanning all `Specifications/*.md` FR patterns, or add a second enforcer invocation targeting each spec file. Update CLAUDE.md's verification gates accordingly. For the interim, document the enforcer's scope limitation in its usage comment.
- **Cross-ref:** solo-session owns `tools/`; not a pipeline change.

---

### QO-006 — DebugPortalPage Non-Standard Traceability ID *(P3)*
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx:4`
- **Detail:** The file traces as `// Verifies: dev-crew debug portal` — a free-text label, not an `FR-XXX` or `FR-WF-XXX` format. Architecture rule: *"Every FR needs a test with `// Verifies: FR-XXX`."* The enforcer regex `FR-\d+` or `FR-WF-\d+` will never match this comment.
- **Recommendation:** Assign a proper FR ID to the debug portal (e.g., define `FR-WF-014: Embedded debug portal iframe`) in the requirements plan, then update the comment.

---

### QO-007 — `eslint-disable` in Production Hook *(P3)*
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/hooks/useWorkItems.ts:63`
- **Detail:** `// eslint-disable-next-line react-hooks/exhaustive-deps` suppresses a React hook dependency warning. This risks a stale closure: if `fetchList` is re-created on every render and `filters.refreshKey` is used but omitted from deps, the effect may not re-fire correctly on certain filter changes.
- **Recommendation:** Audit the `useEffect` dependency array; either add all stable refs or memoize the fetch function with `useCallback` and include it in deps rather than suppressing the lint rule.

---

### JSON Summary

```json
{
  "audit_date": "2026-12-03",
  "spec_coverage": {
    "FR-WF": { "total": 13, "traced": 13, "pct": 100 },
    "FR-dependency": { "total": 16, "traced": 13, "pct": 81 },
    "FR-001-to-069": { "total": 69, "traced": 0, "note": "different system (portal/SQLite)" },
    "FR-TMP": { "total": 10, "traced": 0, "note": "platform/orchestrator layer" }
  },
  "findings": [
    { "id": "QO-001", "severity": "P1", "category": "spec-drift", "file": "Source/Backend/src/app.ts", "summary": "GET /api/search not wired — DependencyPicker returns 404" },
    { "id": "QO-002", "severity": "P2", "category": "architecture-violation", "file": "Source/Backend/src/", "summary": "OpenTelemetry tracing not implemented" },
    { "id": "QO-003", "severity": "P2", "category": "spec-drift", "file": "Source/Backend/src/metrics.ts", "summary": "dependency_check_duration histogram missing" },
    { "id": "QO-004", "severity": "P2", "category": "spec-drift", "file": "Source/Backend/src/", "summary": "FR-dependency-seed not implemented — no seed data" },
    { "id": "QO-005", "severity": "P2", "category": "architecture-violation", "file": "tools/traceability-enforcer.py", "summary": "Enforcer only checks plan file — 79 Specifications/ FRs unvalidated" },
    { "id": "QO-006", "severity": "P3", "category": "pattern-violation", "file": "Source/Frontend/src/pages/DebugPortalPage.tsx", "summary": "Non-standard traceability ID (free-text, not FR-XXX)" },
    { "id": "QO-007", "severity": "P3", "category": "pattern-violation", "file": "Source/Frontend/src/hooks/useWorkItems.ts:63", "summary": "eslint-disable suppresses react-hooks/exhaustive-deps in production" }
  ],
  "gate_result": "PASS (enforcer green) — but enforcer scope is narrow; 2 known failing tests in search.test.ts",
  "grade_assessment": "B (0 P1 exploitable, 4 P2 open — but QO-001 is a broken feature with existing failing tests; re-classify as P1 for grading → grade C)"
}
```

---

**Routing:**
- QO-001, QO-003, QO-004 → **TheFixer** (backend implementation gaps)
- QO-002 → **TheFixer** (OTel instrumentation)
- QO-005 → **solo-session** (`tools/` ownership)
- QO-006, QO-007 → **TheFixer** (minor cleanup)
