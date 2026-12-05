# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Run: 2026-12-05 (Full Audit)

### Spec Coverage Summary
- Traceability enforcer targets: **13 requirements** in `Plans/self-judging-workflow/requirements.md` → **PASSED**
- **Actual spec footprint**: 3 spec docs with ~90+ requirements total
  - `Specifications/workflow-engine.md` → FR-WF-001–FR-WF-013 — **implemented** (the actual app)
  - `Specifications/dev-workflow-platform.md` → FR-001–FR-069 — **not implemented** in Source/ (different product, not the in-memory workflow engine)
  - `Specifications/tiered-merge-pipeline.md` → FR-TMP-001–FR-TMP-010 — **not implemented** in Source/
  - `FR-dependency-*` requirements (16) — **implemented** in Source/, tracked by enforcer partially

### Open P1 Issues Found

1. **`/api/search` route missing** — `FR-dependency-search` requires `GET /api/search?q=`.
   Test file `Source/Backend/tests/routes/search.test.ts` exists and explicitly notes it is NOT wired in `app.ts`.
   The DependencyPicker typeahead calls this endpoint — dependency picking is broken in production.

2. **`dependencyCheckDuration` histogram missing** — `FR-dependency-metrics` requires 4 Prometheus metrics.
   Only 3 are in `Source/Backend/src/metrics.ts` (missing: `dependency_check_duration_seconds` histogram).

### Open P2 Issues Found

3. **`pending_dependencies` status not in WorkItemStatus enum** — `FR-dependency-types` requires this status value.
   Comment at `Source/Shared/types/workflow.ts:213` references it but the enum value is absent.
   Dispatch gating returns 400 instead of transitioning to `pending_dependencies` as the spec requires.

4. **Traceability enforcer blind to 2 of 3 spec documents** — Only checks `Plans/self-judging-workflow/requirements.md`.
   False-green: enforcer reports PASSED while FR-TMP-* and dev-workflow-platform FR-* are untracked.

5. **Duplicate test files** — Both `Source/Frontend/tests/WorkItemDetailPage.test.tsx` (368 lines) and
   `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx` (393 lines) exist. Same for WorkItemListPage.
   Different line counts = diverging test coverage sets; risk of conflicting assertions.

### File Map (useful for future runs)

| Concern | File |
|---------|------|
| FR-WF-* requirements | `Plans/self-judging-workflow/requirements.md` |
| Traceability enforcer | `tools/traceability-enforcer.py` |
| Shared types | `Source/Shared/types/workflow.ts` |
| Metrics | `Source/Backend/src/metrics.ts` |
| App router | `Source/Backend/src/app.ts` |
| Dependency service | `Source/Backend/src/services/dependency.ts` |
| Workflow routes | `Source/Backend/src/routes/workflow.ts` |
| Search test (not wired) | `Source/Backend/tests/routes/search.test.ts` |

### Pattern Violations

- `eslint-disable-next-line react-hooks/exhaustive-deps` in 2 recently-modified files
- No `console.log` violations in production source (logger abstraction used correctly)
- No hardcoded secrets found
- All backend source and test files have `// Verifies:` traceability comments
- Frontend src files generally have `// Verifies:` comments; components/hooks all traced

### Spec Coverage Trend

- First audit. Baseline: 13/13 enforced requirements covered (100% on enforced set).
- Actual coverage unknown for untracked specs (dev-workflow-platform, tiered-merge-pipeline).
