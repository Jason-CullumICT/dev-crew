---

## Quality Oracle Findings

### Spec Coverage: ~15% (enforcer-tracked) / ~90+ total requirements

The traceability enforcer checks **13 requirements** (FR-WF-001–FR-WF-013) and reports **PASSED**. However, the repo has 3 spec documents with ~90+ requirements — the enforcer has a blind spot on two entire specs.

---

### QO-001 — `/api/search` route not implemented
- **Severity:** P1
- **Category:** spec-drift / untested
- **File:** `Source/Backend/src/app.ts`
- **Detail:** `FR-dependency-search` requires `GET /api/search?q=` for cross-entity typeahead. The test file `Source/Backend/tests/routes/search.test.ts` explicitly states in its header comment: *"these tests document the expected contract and will FAIL until the route is implemented."* The route is never mounted in `app.ts`. Downstream impact: `DependencyPicker.tsx` calls `searchItems()` → `GET /api/search` for its typeahead — all dependency picking in the UI is non-functional.
- **Recommendation:** Create `Source/Backend/src/routes/search.ts` with a handler that filters the in-memory store by title/description (case-insensitive, excludes deleted items), mount it in `app.ts` as `app.use('/api', searchRouter)`.
- **Cross-ref:** `FR-dependency-search`, `FR-dependency-picker`, `Source/Frontend/src/components/DependencyPicker.tsx`

---

### QO-002 — `dependencyCheckDuration` Histogram missing from metrics
- **Severity:** P1
- **Category:** spec-drift / architecture-violation
- **File:** `Source/Backend/src/metrics.ts`
- **Detail:** `FR-dependency-metrics` specifies **4** Prometheus metrics: `dependencyOperations` (counter), `dispatchGatingEvents` (counter), `dependencyCheckDuration` (histogram), `cycleDetectionEvents` (counter). Only 3 are implemented — the `dependency_check_duration_seconds` histogram is absent entirely. The architecture rule states *"New routes must have observability."* BFS cycle detection (which runs on every `addDependency` call) has no latency visibility.
- **Recommendation:** Add a Histogram to `metrics.ts`: `new Histogram({ name: 'dependency_check_duration_seconds', help: '...', labelNames: ['detected'], registers: [registry] })`. Instrument `detectCycle()` in `dependency.ts` to record the duration. Add `// Verifies: FR-dependency-metrics` comment.

---

### QO-003 — `pending_dependencies` status absent from `WorkItemStatus` enum
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Source/Shared/types/workflow.ts:213`
- **Detail:** `FR-dependency-types` requires `pending_dependencies` be added to the item status type. The comment on line 213 says *"Support for pending_dependencies blocking"* but the enum value is never defined. `FR-dependency-dispatch-gating` specifies: *"unresolved blockers → set to `pending_dependencies` instead [of approved]."* The actual implementation returns HTTP 400 on dispatch when blockers exist — a different contract. The auto-advance path (*"resolving a blocker → dependent auto-advances to `approved`"*) also assumes a `pending_dependencies` state to look for, which cannot work without the enum value.
- **Failure scenario:** Client approves item A that is blocked by item B. Spec says A should become `pending_dependencies`. Implementation returns 400 instead, leaving A stuck in `approved` with no machine-readable signal about the blockage. When B completes, the cascade logic has no `pending_dependencies` items to advance.
- **Recommendation:** Add `PendingDependencies = 'pending-dependencies'` to `WorkItemStatus`; add it to `VALID_STATUS_TRANSITIONS`; update dispatch-gating route to set this status instead of returning 400; update cascade logic to look for items in this state.
- **Cross-ref:** `[ESCALATE → TheFixer]`

---

### QO-004 — Traceability enforcer blind to 2 of 3 spec documents
- **Severity:** P2
- **Category:** spec-drift / doc-stale
- **File:** `tools/traceability-enforcer.py`
- **Detail:** The enforcer reads from `Plans/self-judging-workflow/requirements.md` (13 requirements, FR-WF-*). Two other specification documents exist with **no enforcer coverage**:
  - `Specifications/dev-workflow-platform.md` — FR-001–FR-069 (the SQLite-backed full platform, not implemented in Source/)
  - `Specifications/tiered-merge-pipeline.md` — FR-TMP-001–FR-TMP-010 (tiered merge pipeline, not implemented in Source/)
  The enforcer reports "PASSED" giving a false green signal. It is unclear whether the unimplemented specs are intentionally deferred or represent orphaned documents.
- **Recommendation:** Either (a) add a `# STATUS: DEFERRED` header to specs not targeted by the current implementation so the enforcer knows to skip them, or (b) configure the enforcer to scan all spec documents and report unimplemented FRs explicitly as `UNIMPLEMENTED` rather than silently skipping them.

---

### QO-005 — Duplicate test files for `WorkItemDetailPage` and `WorkItemListPage`
- **Severity:** P2
- **Category:** test-coverage
- **Files:**
  - `Source/Frontend/tests/WorkItemDetailPage.test.tsx` (368 lines)
  - `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx` (393 lines)
  - `Source/Frontend/tests/WorkItemListPage.test.tsx` (286 lines)
  - `Source/Frontend/tests/pages/WorkItemListPage.test.tsx` (262 lines)
- **Detail:** Both versions carry the same `// Verifies: FR-WF-011` / `FR-WF-010` traceability tag but differ in line count, meaning they test overlapping but non-identical scenarios. The test runner will execute both, producing double-counting of coverage and risk of contradictory expectations silently masking regression.
- **Recommendation:** Consolidate into the `pages/` versions (which are more complete for Detail), remove the root-level duplicates, and ensure no test cases are lost.

---

### QO-006 — `FR-dependency-seed` seed data not found in codebase
- **Severity:** P3
- **Category:** spec-drift
- **File:** `Source/Backend/` (no seed file found)
- **Detail:** `FR-dependency-seed` requires idempotent seed data: BUG-0010 blocked_by BUG-0003/0004/0005/0006/0007; FR-0004 blocked_by FR-0003; FR-0005 blocked_by FR-0002; FR-0007 blocked_by FR-0003. No seed file or seed invocation was found anywhere in `Source/Backend/src/`. Note: the in-memory store resets on each restart, so seed data would be needed on every startup.
- **Recommendation:** Create `Source/Backend/src/seed.ts` with idempotent seed logic called after store initialization in `app.ts`. Add `// Verifies: FR-dependency-seed` comment.

---

### QO-007 — `eslint-disable` suppressions in recently-modified production files
- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/hooks/useWorkItems.ts:63`
  - `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Both suppress `react-hooks/exhaustive-deps` without explaining why. The architecture rule is *"Never swallow errors silently"* — the same principle applies to suppressed warnings. Missing dependencies in `useEffect`/`useCallback` can cause stale closure bugs.
- **Recommendation:** Either fix the missing dependencies in the effect/callback, or add an inline comment explaining the intentional suppression (e.g., *"// intentionally omit X — this effect must only run once on mount"*).

---

### JSON Summary

```json
{
  "audit_date": "2026-12-05",
  "spec_coverage_enforced": "100% (13/13 tracked requirements)",
  "spec_coverage_actual": "~30% (13/90+ total requirements in spec docs)",
  "grade": "C",
  "findings": [
    {"id": "QO-001", "severity": "P1", "category": "spec-drift", "title": "/api/search route not implemented (FR-dependency-search)", "escalate": "TheFixer"},
    {"id": "QO-002", "severity": "P1", "category": "architecture-violation", "title": "dependencyCheckDuration histogram missing (FR-dependency-metrics)", "escalate": "TheFixer"},
    {"id": "QO-003", "severity": "P2", "category": "spec-drift", "title": "pending_dependencies status absent from WorkItemStatus enum", "escalate": "TheFixer"},
    {"id": "QO-004", "severity": "P2", "category": "spec-drift", "title": "Traceability enforcer blind to 2 of 3 spec documents", "escalate": null},
    {"id": "QO-005", "severity": "P2", "category": "test-coverage", "title": "Duplicate test files for WorkItemDetailPage and WorkItemListPage", "escalate": "TheFixer"},
    {"id": "QO-006", "severity": "P3", "category": "spec-drift", "title": "FR-dependency-seed seed data not found", "escalate": "TheFixer"},
    {"id": "QO-007", "severity": "P3", "category": "pattern-violation", "title": "eslint-disable suppressions without explanation in 2 production files", "escalate": "TheFixer"}
  ],
  "passed_checks": [
    "No console.log in production source (logger abstraction used correctly)",
    "No hardcoded secrets detected",
    "No empty catch blocks found",
    "All backend service/route files have Verifies: traceability comments",
    "All frontend component/hook/api files have Verifies: traceability comments",
    "No skipped tests found",
    "No files >500 lines in production source (largest: 426 lines)",
    "Traceability enforcer passes on its 13-requirement target set"
  ]
}
```
