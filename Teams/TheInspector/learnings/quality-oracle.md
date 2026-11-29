# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-11-29

### Spec Coverage Trend
- **FR-WF-001 to FR-WF-013** (Plans/self-judging-workflow/requirements.md): **100% covered** — traceability enforcer passes
- **FR-dependency-*** (dependency-linking plan): **~100% covered** in source
- **FR-001 to FR-069** (Specifications/dev-workflow-platform.md): **0% covered** — different domain (orchestrator platform, not Source/)
- **FR-TMP-001 to FR-TMP-010** (Specifications/tiered-merge-pipeline.md): **0% covered** — unimplemented spec

### Key Architecture Finding
The traceability enforcer (`python3 tools/traceability-enforcer.py`) targets the **most recently modified `requirements.md`** in `Plans/`, NOT the `Specifications/` directory. This is intentional design but means the canonical spec files (`Specifications/*.md`) are outside the enforcer's scope.

### Domain Scope Clarity
- `Specifications/dev-workflow-platform.md` = spec for the **orchestrator platform** (feature requests, bug reports, dev cycles) — implemented elsewhere (portal/platform), NOT in Source/
- `Specifications/workflow-engine.md` = domain narrative for the Self-Judging Workflow Engine (Work Items) — Source/ implements this
- `Plans/self-judging-workflow/requirements.md` = FR-WF-001..013 — the actual plan-level requirements for Source/

### Common Pattern Violations Found
1. **Route handlers call store directly** — `workItems.ts`, `workflow.ts`, `intake.ts` all import from `store/workItemStore` and call it directly in route handlers. CLAUDE.md says "No direct DB calls from route handlers — use the service layer." Workaround: the in-memory store is designed as a thin layer, but the architecture rule still applies.
2. **Missing `dependency_check_duration` histogram** — FR-dependency-metrics requires 4 metrics but only 3 are implemented (missing histogram for dependency check latency)
3. **Duplicate test files** — WorkItemDetailPage and WorkItemListPage each have two test files at different paths

### Useful File Paths for Future Audits
- **Traceability enforcer target**: `Plans/self-judging-workflow/requirements.md` (13 FRs, all covered)
- **Metrics definitions**: `Source/Backend/src/metrics.ts`
- **Spec directory**: `Specifications/` (3 files; dev-workflow-platform.md is for orchestrator not Source/)
- **Route handlers**: `Source/Backend/src/routes/` (4 files)
- **Store layer**: `Source/Backend/src/store/workItemStore.ts`
- **Service layer**: `Source/Backend/src/services/` (5 files)
- **Test coverage gaps**: Layout.tsx, PriorityBadge.tsx, StatusBadge.tsx, TypeBadge.tsx, useDashboard.ts, useWorkItems.ts, DebugPortalPage.tsx (no test files)
