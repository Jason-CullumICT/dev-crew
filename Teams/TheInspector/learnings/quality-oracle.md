# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit Run: 2026-12-24

### Spec Coverage Trend
- **Traceability enforcer scope**: Only covers `Plans/self-judging-workflow/requirements.md` (13 FRs: FR-WF-001..013). These all pass (100%).
- **Extended scope (FR-dependency-* series from Specifications/)**: 14/16 implemented = 87.5%. Two gaps:
  - `FR-dependency-search`: `GET /api/search` not wired in `app.ts`
  - `FR-dependency-seed`: No implementation in `Source/` (may be intentional — seed data for a different app layer)
- **Tiered-merge-pipeline spec (FR-TMP-*)**: Implemented in `platform/` not `Source/` — outside traceability enforcer scan scope but covered by platform tests.

### Key File Paths for Future Audits
- Spec files: `Specifications/dev-workflow-platform.md`, `Specifications/workflow-engine.md`, `Specifications/tiered-merge-pipeline.md`
- FR-dependency-* spec: in `Specifications/dev-workflow-platform.md` lines 466-483
- Traceability enforcer targets: `Plans/self-judging-workflow/requirements.md`
- Metrics definitions: `Source/Backend/src/metrics.ts`
- App route registration: `Source/Backend/src/app.ts`
- Known missing route: `GET /api/search` (documented in `Source/Backend/tests/routes/search.test.ts`)

### Common Pattern Violations Found
1. `eslint-disable-next-line react-hooks/exhaustive-deps` in production source (2 locations)
2. Silent `.catch(() => ({}))` for JSON parse errors — technically intentional (error path re-throws) but undocumented
3. Duplicate test files: `Source/Frontend/tests/WorkItem*Page.test.tsx` duplicated in `Source/Frontend/tests/pages/`
4. `DebugPortalPage.tsx` uses non-spec traceability ID (`dev-crew debug portal`) instead of `FR-XXX` format

### Open Issues (carry forward)
- **P1**: `FR-dependency-search` — `GET /api/search` not implemented in `Source/Backend/src/app.ts`
- **P2**: `FR-dependency-metrics` — `dependencyCheckDuration` Histogram missing from `Source/Backend/src/metrics.ts`
