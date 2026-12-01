# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## 2026-12-01 — First Full Audit

### Spec Coverage Trend
- Baseline: **96.6%** for Source/ app scope (29 FRs from Plans, 28 effectively implemented)
- Portal app (77 FRs from Specifications/dev-workflow-platform.md): **unvalidated** — enforcer never scans portal/

### Project Structure (Critical for future audits)

| App | Source Dir | Spec File | Plan FRs |
|-----|-----------|-----------|----------|
| Self-Judging Workflow Engine | `Source/` | `Specifications/workflow-engine.md` | `Plans/self-judging-workflow/requirements.md` (FR-WF-001…013) |
| Dev Workflow Platform | `portal/` | `Specifications/dev-workflow-platform.md` | `Plans/dev-workflow-platform/` etc. (FR-001…069) |
| Dependency Linking | `Source/` + `portal/` | `Specifications/dev-workflow-platform.md` (FR-dependency-*) | `Plans/dependency-linking/requirements.md` |

### Traceability Enforcer Gotchas
- Enforcer target: picks the **most-recently-modified** `Plans/**/requirements.md`. This is whichever plan was last touched.
- Scan dirs are hardcoded: `["Source", "E2E"]` — `portal/` is never scanned.
- Run `python3 tools/traceability-enforcer.py` to get the active plan's status. Always check which plan was selected in the first output line.
- To target a specific plan: `python3 tools/traceability-enforcer.py --plan dependency-linking`

### Common Pattern Violations Found
1. `eslint-disable-next-line react-hooks/exhaustive-deps` without rationale (2 occurrences in Source/Frontend)
2. Silent `.catch(() => ({}))` in api client — intentional but undocumented
3. Duplicate test files — both root-level and `pages/` subdirectory tests exist for WorkItemDetailPage and WorkItemListPage

### Confirmed Bugs
- `GET /api/search` is NOT wired into `Source/Backend/src/app.ts` — the test file explicitly notes this. DependencyPicker typeahead is broken. See QO-001.

### Architectural Gaps
- `Specifications/workflow-engine.md` has no FR IDs (prose only). FR-WF-* IDs exist only in Plans. This inverts "specs are source of truth."
- `WorkItemStatus` enum has no `PendingDependencies` = `'pending_dependencies'` value despite FR-dependency-dispatch-gating requiring it.

### Fast File Paths for Future Audits
- Requirements enforcer config: `tools/traceability-enforcer.py`
- Active plan: `Plans/self-judging-workflow/requirements.md`
- Workflow engine spec: `Specifications/workflow-engine.md`
- Portal spec: `Specifications/dev-workflow-platform.md`
- Backend routes: `Source/Backend/src/routes/` (4 files: dashboard, intake, workItems, workflow)
- Backend app wiring: `Source/Backend/src/app.ts`
- Frontend API client: `Source/Frontend/src/api/client.ts`
- Shared types: `Source/Shared/types/workflow.ts`
- Dependency service: `Source/Backend/src/services/dependency.ts`
- Search test (documents known gap): `Source/Backend/tests/routes/search.test.ts`

### Findings Archive
- `Teams/TheInspector/findings/audit-2026-12-01-C.md` — Grade C, 7 findings (1 P1, 3 P2, 3 P3)
