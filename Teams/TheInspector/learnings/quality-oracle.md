# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Run: 2026-12-19 — Full Audit

### Spec Coverage Trend
- **FR-WF-\*** (workflow-engine.md, 13 requirements): **100%** — all traced, traceability enforcer PASSED
- **FR-TMP-\*** (tiered-merge-pipeline.md, 10 requirements): **100% implemented, 90% traced** — FR-TMP-008 implemented in `Dockerfile.worker` but no `Verifies:` comment
- **dev-workflow-platform.md**: No FR-IDs defined — un-traceable by design (domain narrative spec)

### Architecture Pattern: Store Direct Access
Routes bypass the stated service layer and call `store.*` directly:
- `Source/Backend/src/routes/workItems.ts` → `store.createWorkItem`, `store.findAll`, `store.findById`, `store.updateWorkItem`, `store.softDelete`
- `Source/Backend/src/routes/workflow.ts` → `store.findById`, `store.updateWorkItem`
- `Source/Backend/src/routes/intake.ts` → `store.createWorkItem`

This is a **systemic pattern** — routes were written as the service layer for CRUD ops. No dedicated service layer exists for basic work item operations. Only `router.ts`, `assessment.ts`, and `dependency.ts` qualify as proper services. Flag this for TheFixer.

### Key File Paths for Fast Future Audits
- Traceability enforcer: `python3 tools/traceability-enforcer.py` — targets `Plans/self-judging-workflow/requirements.md`
- FR-WF-* requirements: `Plans/self-judging-workflow/requirements.md`
- FR-TMP-* requirements: `Specifications/tiered-merge-pipeline.md`
- Platform traceability (FR-TMP): in `platform/orchestrator/lib/` (workflow-engine.js, dispatch.js, config.js, workflow-engine.test.js)
- E2E config has stale artifact path: `Source/E2E/playwright.pipeline.config.ts` — testDir points to non-existent `cycle-run-1774659927912-8dd3ac77`

### Common Violations
1. Routes calling store directly (architecture rule breach)
2. `eslint-disable-next-line react-hooks/exhaustive-deps` suppressions in `DependencyPicker.tsx:82` and `useWorkItems.ts:63`
3. Pipeline config carries stale cycle-run artifact path and wrong port (5105 vs 5173)
