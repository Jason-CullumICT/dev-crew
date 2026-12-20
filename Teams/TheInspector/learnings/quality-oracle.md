# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Run: 2026-12-20 — Full Audit

### Spec Coverage Trend
- **Plans/self-judging-workflow/requirements.md**: 13/13 FRs traced → **100%**
- **Specifications/dev-workflow-platform.md**: 0/69 FRs traced → **0%** (stale spec for a different system)
- **Specifications/tiered-merge-pipeline.md**: 0/10 FRs traced → **0%** (platform-layer spec, not Source/)
- **Overall (enforcer scope)**: 13/13 → 100%; **broader scope**: 13/92 → 14%

### Key Discoveries

1. **Two parallel specification systems exist and conflict:**
   - `Specifications/dev-workflow-platform.md` describes a full dev-workflow app (feature requests, bug reports, dev cycles, SQLite DB, 69 FRs) — **not what's built**
   - `Specifications/workflow-engine.md` describes the actual Self-Judging Workflow Engine — **what IS built** but it has no FR IDs
   - The Plan-level requirements (`Plans/self-judging-workflow/requirements.md`) is the ACTUAL traceability target (FR-WF-001 to FR-WF-013)

2. **Traceability enforcer is narrowly scoped:** It only checks the most-recently-modified `Plans/**/requirements.md`. It never checks `Specifications/`. This means 79 stale Specification FRs pass silently.

3. **FR-dependency-* IDs are informal phantom requirements:** Source code uses `FR-dependency-search`, `FR-dependency-service`, `FR-dependency-dispatch-gating`, `FR-dependency-backend-tests`, `FR-dependency-endpoints`, `FR-dependency-section`, `FR-dependency-picker`, `FR-dependency-blocked-badge`, `FR-dependency-schema`, `FR-dependency-api-types`, `FR-dependency-api-client`, `FR-dependency-integration`, `FR-dependency-frontend-tests`. These are not in any spec or plan document.

4. **Search endpoint gap is known but unfixed:** `Source/Backend/tests/routes/search.test.ts` explicitly documents that `GET /api/search` is NOT wired into `app.ts`. Tests intentionally fail.

5. **Route handlers bypass the service layer:** `workItems.ts`, `workflow.ts`, and `intake.ts` all call `store.*` directly — violating the architecture rule against direct data-layer calls from route handlers.

6. **OpenTelemetry is fully absent:** No OTel spans, no W3C traceparent propagation, despite CLAUDE.md requiring it.

### Useful File Paths

- Main spec (active): `Plans/self-judging-workflow/requirements.md`
- Domain spec (narrative): `Specifications/workflow-engine.md`
- Stale spec (archived?): `Specifications/dev-workflow-platform.md`
- Traceability enforcer: `tools/traceability-enforcer.py`
- Backend app entry: `Source/Backend/src/app.ts`
- Known failing test: `Source/Backend/tests/routes/search.test.ts`
- Architecture violators: `Source/Backend/src/routes/workItems.ts`, `workflow.ts`, `intake.ts`
- eslint-suppressed files: `Source/Frontend/src/components/DependencyPicker.tsx:82`, `Source/Frontend/src/hooks/useWorkItems.ts:63`

### Common Pattern Violations (for faster future audits)

- Route handlers using `import * as store from '../store/workItemStore'` → architecture violation
- FR IDs with prefix `FR-dependency-` → informal, not in formal spec
- `eslint-disable-next-line react-hooks/exhaustive-deps` → 2 occurrences
