---

## Quality Oracle Report — 2026-12-29

**Overall Grade: C** | P1: 1 · P2: 3 · P3: 3 | Source/ spec coverage: ~95%

---

### Spec Coverage: 95% (Source/ scope) / 12% (tool-enforced across all 3 codebases)

**Critical context first:** This project has three codebases implementing three specs:

| Codebase | Spec | Requirement IDs | Covered by enforcer? |
|----------|------|----------------|----------------------|
| `Source/` | `workflow-engine.md` | FR-WF-001..013 | ✅ Yes |
| `portal/` | `dev-workflow-platform.md` | FR-001..069, FR-dependency-*, FR-DUP-* | ❌ No |
| `platform/docker/` | `tiered-merge-pipeline.md` | FR-TMP-001..010 | ❌ No |

The enforcer reports "PASSED" for 13 FRs — it never sees the other ~95 requirements.

---

### QO-001 — `GET /api/search` unimplemented; 5 tests will fail — **P1**
- **File:** `Source/Backend/src/app.ts` (route never registered) · `Source/Backend/tests/routes/search.test.ts`
- **Detail:** The test file documents at line 2: *"these tests will FAIL until the route is implemented — this is intentional."* Deliberately failing tests corrupt the CI pass-rate signal and block integration of this component with the `DependencyPicker` frontend typeahead (FR-dependency-picker).
- **Fix:** Implement `GET /api/search?q=` in `workItems.ts` with title+description fuzzy match, exclude soft-deleted, return `{data: [...]}`. Mount in `app.ts`. Or `.skip` the tests with a tracking reference.

### QO-002 — Traceability enforcer never validates `portal/` (~85 requirements invisible) — **P2**
- **File:** `tools/traceability-enforcer.py` · `Teams/TheInspector/inspector.config.yml`
- **Detail:** `portal/` has 33+ service files with 165 Verifies comments in source and 480 in tests — none are enforced. The tool reports 100% when overall spec enforcement is ~12%.
- **Fix:** Add `portal/` to `source.dirs` in `inspector.config.yml`. Create `Plans/dev-workflow-platform/requirements.md` listing FR-001..069 so the enforcer can validate portal/ coverage on demand.

### QO-003 — Route handlers call `store.*` directly — 18 violations — **P2**
- **Files:** `Source/Backend/src/routes/workItems.ts:44,73,79,89,134,142` · `workflow.ts:44,71,99,119,155,175,217,269` · `intake.ts:19,42`
- **Detail:** CLAUDE.md rule: *"No direct DB calls from route handlers — use the service layer."* `workItems.ts` is entirely store-direct with zero service layer. `intake.ts` creates work items directly. Only the router/assessment services follow the layered pattern.
- **Fix:** Extract `workItemService.ts` with CRUD functions. Route handlers call service; service calls store.

### QO-004 — Duplicate test files for the same requirements running in parallel — **P2**
- **Files:** `tests/WorkItemDetailPage.test.tsx` (55 tests) + `tests/pages/WorkItemDetailPage.test.tsx` (58 tests) for FR-WF-011; `tests/WorkItemListPage.test.tsx` (50) + `tests/pages/WorkItemListPage.test.tsx` (41) for FR-WF-010
- **Detail:** Both pairs run on every `npm test`. The different test counts (50 vs 41 for FR-WF-010) indicate the files have drifted apart — a regression could pass in one file and fail in the other, masking the problem.
- **Fix:** Consolidate to `tests/pages/` (more complete set), delete root-level duplicates.

### QO-005 — `eslint-disable` suppresses `react-hooks/exhaustive-deps` in 2 production files — **P3**
- **Files:** `Source/Frontend/src/components/DependencyPicker.tsx:82` · `Source/Frontend/src/hooks/useWorkItems.ts:63`
- **Fix:** Audit both; either declare all deps or refactor with `useCallback`/`useRef`.

### QO-006 — FR-TMP-002 (QA E2E Prompt Injection) has no dedicated test — **P3**
- **File:** Documented PARTIAL in `Plans/tiered-merge-pipeline/traceability-report.md:25`
- **Fix:** Add a unit test verifying the QA agent prompt includes E2E instructions when a runId is present.

### QO-007 — `portal/` service files exceed 500-line threshold — **P3**
- **Files:** `portal/Backend/src/services/cycleService.ts` (526 lines) · `portal/Backend/src/services/featureRequestService.ts` (506 lines)
- **Fix:** Split `featureRequestService.ts` into CRUD + voting sub-services.

---

### Architecture Rules Checklist (Source/)

| Rule | Status |
|------|--------|
| No `console.log` in production source | ✅ PASS |
| No hardcoded secrets | ✅ PASS (env fallbacks used correctly) |
| No empty catch blocks | ✅ PASS |
| Structured logging abstraction | ✅ PASS |
| List endpoints return `{data: T[]}` | ✅ PASS |
| No direct store/DB from route handlers | ❌ FAIL — QO-003 (18 violations) |
| `eslint-disable` suppression | ⚠️ PARTIAL — 2 occurrences |
| No files > 500 lines (Source/) | ✅ PASS |
| No skipped/todo tests (Source/) | ✅ PASS |

Learnings saved to `Teams/TheInspector/learnings/quality-oracle.md`.
